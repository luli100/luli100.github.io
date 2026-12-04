---
layout: post
title: RTS.Viz 多路相机回放：从逐帧创建位图到复用显示缓冲
enable: true
description: 跟着一张相机图像走过 OpenCV 和 WPF，对照双路回放的单帧耗时与四路回放半小时的内存采样，解释每个回放步少分配约 79% 托管内存的原因。
toc:
  - title: 一张图为什么要走这么远
    anchor: old-path
  - title: 每路相机只保留一张显示位图
    anchor: reuse
  - title: 双路回放，单张图省下多少 UI 时间
    anchor: two-cameras
  - title: 四路回放半小时，实际少占多少内存
    anchor: four-cameras
  - title: 怎样确认画面和录像都正确
    anchor: correctness
---

在 RTS.Viz 里同时打开雷达场景和前、后、左、右四路相机，以正常速度回放一段每 50 毫秒推进一步的录制。如果每一步都更新四张图，WPF 的 UI 线程一秒就要接手 80 张。解码器交过来的已经是像素，为了把它们显示在窗口里，程序还要做多少事？

原来，每张图都要在内存里写成一次 BMP，再交给 WPF 创建一张位图。改成每路相机复用自己的显示缓冲后，双路回放中，单张图的 UI 回调 P95（第 95 百分位耗时，约 95% 的回调能在这个时间内完成）从 **6.85 ms 降到 1.23 ms**。另一次四路回放持续半小时，整个进程每推进一步的托管分配从 **12.20 MiB 降到 2.54 MiB**。下面沿着一张图的去向，看看这两笔开销分别省在哪里。

## 一张图为什么要走这么远 {#old-path}

实时相机和按帧回放共用下面的回调。先看旧版 `aeae7986c` 的 `ImageGatherViewModel`。留意 `Dispatcher.Invoke` 的大括号：从复制像素到给 `cam.Image` 赋值，整段都在 UI 线程上同步执行。

```csharp
private void CameraImage_DataComed(CameraImage ci)
{
    var cam = this.Cameras[ci.InstallLocation];
    cam.IsOpened = true;
    App.Current.Dispatcher.Invoke(() =>
    {
        var mat = ci.Mat.Clone();
        if (cam.IsFlip)
        {
            Cv2.Flip(ci.Mat, mat, FlipMode.Y);
        }
        var image = BitmapConverter.ToBitmap(mat);
        if (image != null)
        {
            cam.Image = ToBitmapImage(image);
        }
        mat.Dispose();
        ci.isUsed = true;
        if (!App.GetService<CameraRecordService>().IsRecording)
        {
            ci.isWrited = true;
        }
        if (ci.isWrited && ci.isUsed)
        {
            ci.Mat.Dispose();
        }
    });
}
```

后视相机打开水平镜像时，`ci.Mat.Clone()` 先分配一块目标内存，把原图完整复制进去。紧接着，`Cv2.Flip(ci.Mat, mat, FlipMode.Y)` 又从原图读取像素，用翻转结果覆盖刚复制的内容。这块独立内存让录制端能继续读取原图，但翻转并不需要目标里预先放着一份原图。普通相机跳过了翻转，仍然要克隆，再调用 `BitmapConverter.ToBitmap(mat)` 创建另一种位图。

更大的托管分配藏在看起来像一次赋值的 `cam.Image = ToBitmapImage(image)` 里。展开同一版本的辅助函数：

```csharp
private BitmapImage ToBitmapImage(Bitmap bitmap)
{
    BitmapImage bi = new BitmapImage();
    bi.BeginInit();
    MemoryStream ms = new MemoryStream();
    bitmap.Save(ms, ImageFormat.Bmp);
    ms.Seek(0, SeekOrigin.Begin);
    bi.StreamSource = ms;
    bi.EndInit();
    bi.Freeze();
    return bi;
}
```

`bitmap.Save(ms, ImageFormat.Bmp)` 把整张图按 BMP 格式写入新建的托管内存流。随后把流移回开头，交给新建的 WPF 位图初始化。代码没有写磁盘，像素却走了一遍“写成文件格式，再按流载入”的路径。`Freeze()` 冻结的是这一张位图，下一帧调用这个函数时，仍会重新创建流和位图。

拿一张 1280 × 720 的三通道图来算，仅像素就有 `1280 × 720 × 3 = 2,764,800` 字节，约 **2.64 MiB**。从 `Bitmap` 到内存流这一段，又要写出一份接近整帧大小的数据。多路解码可以分别进行，这几次转换却都挤在同一个 UI 线程上。它处理相机图像时，雷达视图的更新和鼠标交互也在等它。

先把旧路径单独拿出来测。用合成的三通道图像，每种尺寸预热 12 帧、测量 80 帧，只计复制和转换，排除视频解码、Dispatcher 排队、镜像和最终绘制。

| 输入尺寸 | 单帧中位耗时 | 单帧 P95 | 单帧托管分配 |
| --- | ---: | ---: | ---: |
| 1280 × 720 | 3.07 ms | 3.90 ms | 2.64 MiB |
| 1920 × 1080 | 6.21 ms | 6.97 ms | 5.94 MiB |

从 720p 到 1080p，像素数变为 2.25 倍，测到的托管分配也几乎按同样比例增长。这让优化有了一个明确的切入点：既然 WPF 最终需要的是像素，能不能把这一帧直接写进它下次还会使用的地方？

## 每路相机只保留一张显示位图 {#reuse}

改动落在 `ImageGatherViewModel` 和 `ImageViewModel`。回调仍在 UI 线程同步执行。每个安装位置各有一个 `ImageViewModel`，由它持有自己的 `WriteableBitmap`。

<figure class="camera-flow" id="camera-data-flow" aria-labelledby="camera-flow-title">
  <figcaption id="camera-flow-title">一张相机图像，从源帧到 WPF 显示缓冲</figcaption>
  <div class="cf-source"><strong>共同输入 · 已解码的源 Mat</strong><span>显示端读取源像素。开启录制时，写入器也读取这张原方向的图。</span></div>
  <div class="cf-entry">↓ Dispatcher.Invoke 同步进入</div>
  <div class="cf-thread">
    <strong class="cf-thread-title">WPF UI 线程</strong>
    <div class="cf-lanes">
      <div class="cf-lane">
        <strong class="cf-lane-title">优化前 · 每帧重建</strong>
        <ol>
          <li class="cf-write"><strong>Clone · 整帧复制</strong><span>源 Mat → 新 Mat。每帧分配独立像素缓冲。</span></li>
          <li class="cf-write"><strong>Flip · 仅镜像时整帧覆盖</strong><span>再读源 Mat → 上一步的 Mat。普通画面跳过此步。</span></li>
          <li class="cf-write"><strong>ToBitmap · 整帧转换写入</strong><span>上一步的 Mat → 新 GDI Bitmap 的像素缓冲。</span></li>
          <li class="cf-write"><strong>Save(Bmp) · 整帧序列化</strong><span>GDI Bitmap → 新 MemoryStream，写入 BMP 头和像素数据。</span></li>
          <li><strong>BitmapImage · 每帧新建</strong><span>从流初始化，冻结，再赋给 cam.Image。</span></li>
        </ol>
      </div>
      <div class="cf-lane">
        <strong class="cf-lane-title">优化后 · 每路相机复用</strong>
        <ol>
          <li class="cf-reuse"><strong>取得本路 WriteableBitmap</strong><span>宽、高、格式相同就复用；首帧或规格变化时才新建。</span></li>
          <li><strong>Lock → FromPixelData</strong><span>临时 Mat 直接指向位图的 BackBuffer。这一步只建视图，无整帧复制。</span></li>
          <li class="cf-write"><strong>从源 Mat 整帧写入一次</strong><span>按显示方向二选一，目标都是本路复用的 BackBuffer。</span><div class="cf-branch"><b>普通</b> CopyTo → 直接复制<br><b>镜像</b> Flip → 翻转写入</div></li>
          <li><strong>AddDirtyRect → Unlock</strong><span>标记整幅画面已更新，解锁，交给 WPF 显示。</span></li>
        </ol>
      </div>
    </div>
  </div>
</figure>

沿左栏数，普通画面有三处明确的整帧写入：克隆、转 GDI 位图、写 BMP 流；镜像画面再加一次翻转覆盖。右栏在相同规格的连续帧之间复用显示位图，每张图仍需写一次像素。这里统计的是显示代码中可辨认的整帧操作，WPF 内部解码、合成及最终上屏可能发生的额外搬运未计入。

| 环节 | 旧实现 | 新实现及原因 |
| --- | --- | --- |
| 显示对象的寿命 | 每帧构造、冻结并绑定新的 `BitmapImage` | 首帧创建 `WriteableBitmap`。宽、高、像素格式都相同时更新同一对象，任一项改变才重建。 |
| 普通画面 | 克隆 `Mat`，转 GDI 位图，写入 BMP 流，再从流创建 WPF 图像 | `CopyTo` 将源像素复制到 WPF 后备缓冲。每帧仍需写像素，省掉的是中间图像、BMP 中转及其分配。 |
| 水平镜像 | 先克隆整帧，再把翻转结果覆盖到克隆上，然后继续转换 | `Cv2.Flip` 直接将结果写进显示缓冲，一次操作完成镜像和目标写入。录制端仍能读取原方向的源帧。 |
| 通知 WPF 更新 | 通过替换图像对象让控件拿到新画面 | 锁住缓冲，写完后用 `AddDirtyRect` 标记整幅画面已更新，再解锁。同一个图像对象也能显示下一帧。 |

对照新版 `3aae01f85` 的 `ImageViewModel.UpdateImage`。回调在同一个 Dispatcher 中调用 `camera.UpdateImage(ci.Mat)`。普通画面可以沿着 `this.Image → bitmap.BackBuffer → frame.CopyTo(target)` 读下去；打开镜像时，最后一步换成 `Cv2.Flip(frame, target, FlipMode.Y)`。两条路径都从原帧读，直接向显示缓冲写。

```csharp
internal void UpdateImage(Mat frame)
{
    var type = frame.Type();
    PixelFormat format = (type.Depth, type.Channels) switch
    {
        (MatType.CV_8U, 1) => PixelFormats.Gray8,
        (MatType.CV_8U, 3) => PixelFormats.Bgr24,
        (MatType.CV_8U, 4) => PixelFormats.Bgr32,
        _ => throw new ArgumentException($"不支持的相机图像格式：{type}", nameof(frame)),
    };
    var bitmap = this.Image as WriteableBitmap;
    if (bitmap == null || bitmap.PixelWidth != frame.Cols || bitmap.PixelHeight != frame.Rows || bitmap.Format != format)
    {
        bitmap = new WriteableBitmap(frame.Cols, frame.Rows, 96, 96, format, null);
    }

    bitmap.Lock();
    try
    {
        // BackBuffer 的行步长可能含对齐填充，Mat 只在本次锁定期间引用这块内存。
        using var target = Mat.FromPixelData(frame.Rows, frame.Cols, type, bitmap.BackBuffer, bitmap.BackBufferStride);
        if (this.IsFlip)
        {
            Cv2.Flip(frame, target, FlipMode.Y);
        }
        else
        {
            frame.CopyTo(target);
        }
        bitmap.AddDirtyRect(new Int32Rect(0, 0, frame.Cols, frame.Rows));
    }
    finally
    {
        bitmap.Unlock();
    }
    this.Image = bitmap;
}
```

对照旧函数里的两个 `new`，这里的 `new WriteableBitmap` 放在了尺寸和格式检查的分支里。同一路相机的下一张图只要规格相同，就会拿回上次的位图。`Mat.FromPixelData` 为已有的 WPF 像素内存创建临时视图，因此 `CopyTo` 和 `Flip` 都有现成的写入位置。

有两个容易写错的细节。其一，`Mat` 只在位图锁定期间引用这块内存，下一行从哪里开始由 WPF 提供的 `BackBufferStride` 决定。行尾可能有对齐填充，直接用“宽 × 通道数”推算地址，奇数宽的图就可能从第二行开始错位。其二，输入支持 8 位单通道、三通道和四通道，分别对应 `Gray8`、`Bgr24` 和 `Bgr32`。即使宽高相同，从灰度切换到彩色时也必须换位图，否则会按错误的布局解释像素。

## 双路回放，单张图省下多少 UI 时间 {#two-cameras}

用同一份带前后相机和雷达数据的真实录制，在同一台机器上分别启动 Release x64 WPF 测试进程。窗口同时加载雷达场景和两路相机视图。从第 0、100、200 帧各以 1× 播放约 5 秒，比较旧版 `aeae7986c` 与新版 `3aae01f85`。下表取三个起点各项指标的中位数。

| 指标 | 优化前 | 优化后 |
| --- | ---: | ---: |
| 单张图 UI 回调 P95 | 6.85 ms | **1.23 ms** |
| 双路显示回调合计托管分配 | 83.97 MiB/s | **0.02 MiB/s** |
| 整个进程的托管分配 | 138.80 MiB/s | **60.29 MiB/s** |
| 时间轴实际推进速度 | 15.89 步/秒 | **18.09 步/秒** |

第一行把前后两路的单图回调合在一起，在每轮内取第 95 百分位，再取三轮中位数。计时从进入 UI 回调开始，排除了等待 UI 线程和视频解码的时间。P95 缩短约 **82%**，说明耗时靠后的那部分回调也明显变短。逐张看分配更直观：旧版每张约 277 万字节，新版三轮平均值分别为 570、522 和 566 字节。显示端去掉了整帧大小的临时分配，进程里的解码、雷达显示和其他工作仍会分配内存，所以整进程的降幅约为 **57%**。

这里的“步”是录制时间轴上的一格。本段录制每格 50 ms，1× 的目标是每秒 20 步。18.09 步/秒意味着现实中过去 5 秒，时间轴约走过 4.52 秒。播放器每步做完工作还会等待计划时刻，这段等待也计入实际速度。要判断实时采集是否积帧，需要另外测同一条采集队列的深度或采集到显示的延迟。

## 四路回放半小时，实际少占多少内存 {#four-cameras}

每秒少分配 78.51 MiB，并不能据此算出任务管理器会少显示多少内存。分配速率统计一段时间里一共申请了多少，临时对象回收后，运行时还可能保留空间供下次使用。要回答“开半小时后实际少占多少”，得直接测进程。

这次换成前、后、左、右四路 1280 × 720、每路 20 帧/秒的录制，循环播放约 178 秒的片段。两组共用 `3aae01f85` 的回放、解码和雷达视图，只切换相机显示实现。每组各启动一个新进程，在屏幕外的 WPF 窗口加载四个相机控件和雷达场景，1× 播放 30 分钟，停播后保留窗口和已加载的录制再观察 5 分钟，全程不强制 GC。

![同一段四路录制播放 30 分钟后停播 5 分钟。旧实现的专用工作集峰值约 1630 MiB，新实现约 836 MiB。](/images/rts-viz-camera-private-working-set.png)

| 整个测试进程的指标 | 优化前 | 优化后 |
| --- | ---: | ---: |
| 加载录制前，专用工作集中位数 | 579 MiB | 579 MiB |
| 回放最后 5 分钟，专用工作集中位数 | 1,333 MiB | **779 MiB** |
| 回放期间，专用工作集采样峰值 | 1,630 MiB | **836 MiB** |
| 回放最后 5 分钟，专用字节中位数 | 2,038 MiB | **949 MiB** |
| 停播 5 分钟后，专用工作集 | 1,028 MiB | **680 MiB** |
| 每个回放步的托管分配 | 12.20 MiB/步 | **2.54 MiB/步** |
| 实际回放速度 | 10.82 步/秒 | **19.57 步/秒** |

**看物理内存，读专用工作集。** 它统计当前驻留在物理内存中、归该进程独占的页。两组加载前都是 579 MiB，播放最后 5 分钟的中位数相差 **554 MiB，约 42%**。停播 5 分钟后仍相差 348 MiB。表中的“专用字节”统计进程私有的已提交内存，其中一部分可以不驻留在物理内存中，因此两个指标要分别读。

**看每一步少做了多少分配，用累计托管分配增量除以实际推进步数。** 两组都运行半小时，但旧组推进了 19,482 步，新组推进了 35,219 步。按步归一化后，新组每步少分配约 **79%**。新组播放期间四路各收到 35,219 次图像更新，与推进步数一致。这个计数验证了显示回调确实处理了这些图像，屏幕最终呈现多少帧则需要呈现端计数。

速度这项结果要连同机器负载一起读。旧组、新组按此顺序各测一次，两段播放期间系统可用物理内存的中位数分别为 **801 MiB 和 4,916 MiB**。内存压力和文件缓存都可能影响速度及驻留内存。这次新组确实达到了 20 步/秒目标的约 98%，但单次顺序测试无法把两组速度与工作集差值中的环境影响单独扣除。

## 怎样确认画面和录像都正确 {#correctness}

缓冲复用带来了两个具体的回归风险：跳到另一个回放位置，控件可能仍显示上一帧；后视相机打开镜像，写入录像的原图也可能被翻转。验收时分别检查了屏幕要显示的像素和写入器实际保存的像素。

| 场景 | 检查方法与结果 |
| --- | --- |
| 连播、前跳、后跳、暂停、单步 | 在相同回放位置取两路图像，统一为 BGRA32 后比较 SHA-256 摘要，前后版本一致。暂停时位置和画面保持，单步后按预期前进。 |
| 缓冲复用及重建 | 用合成帧覆盖同尺寸连续更新、水平镜像开关、灰度及三/四通道切换、奇数宽、行不连续的子图和尺寸变化。检查像素、WPF 更新和错误帧清理，均通过。 |
| 镜像预览与录制并行 | 将同一后视录像的 36 帧送入正式 MJPG 写入器，分别覆盖预览先完成、录制先完成和并行处理。输出录像解码后，与未翻转的对照写入器输出逐帧像素一致。 |

这次能确认的收益有两个尺度：**对一张图**，复用位图让 UI 回调免去了 BMP 中转，双路短测直接量到了耗时和分配的下降；**对一段回放**，四路连续更新时，每步托管分配下降约 79%，半小时对照也观察到了更低的驻留内存。实体摄像头的长时间采集、实时队列积压和最终上屏帧率，需要各自的测量才能下结论。
