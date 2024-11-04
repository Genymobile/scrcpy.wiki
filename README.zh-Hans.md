_Only the original [README] is guaranteed to be up-to-date._

_只有原版的 [README] 是保证最新的。_

[README]: https://github.com/Genymobile/scrcpy/blob/master/README.md

Translation based on version [2.7]

本文根据 [2.7] 版本进行翻译。

[2.7]: https://github.com/Genymobile/scrcpy/blob/v2.7/README.md?plain=1

**这个GitHub仓库 (<https://github.com/Genymobile/scrcpy>) 是该项目唯一的官方来源。不要从随机网站下载发布版本，即使它们的名称包含 `scrcpy`。**

# scrcpy (v2.7)

<img src="https://github.com/Genymobile/scrcpy/raw/v2.7/app/data/icon.svg" width="128" height="128" alt="scrcpy" align="right" />

_发音 "**scr**een **c**o**py**"_

这个应用程序可以镜像通过USB或[通过TCP/IP](doc/connection.md#tcpip-wireless)连接的安卓设备（视频和音频），并允许使用电脑的键盘和鼠标控制设备。它不需要任何_root_权限。它可以在_Linux_、_Windows_和_macOS_上运行。

![screenshot](https://github.com/Genymobile/scrcpy/raw/v2.7/assets/screenshot-debian-600.jpg)

它的重点是：

 - **轻量**: 原生，仅显示设备屏幕
 - **性能**: 30~120fps，取决于设备
 - **质量**: 1920×1080或更高
 - **低延迟**: [35~70ms][lowlatency]
 - **启动时间短**: ~1秒显示第一张图片
 - **无侵入性**: 不会在安卓设备上留下任何安装痕迹
 - **用户受益**: 无需账户，无广告，无需网络
 - **免费**: 免费和开源软件

[lowlatency]: https://github.com/Genymobile/scrcpy/pull/646

其功能包括：
 - [音频转发](doc/audio.md) (Android 11+)
 - [录制](doc/recording.md)
 - 在[安卓设备屏幕关闭](doc/device.md#turn-screen-off)情况下镜像
 - [双向复制粘贴](doc/control.md#copy-paste)
 - [可配置质量](doc/video.md)
 - [摄像头镜像](doc/camera.md) (Android 12+)
 - 作为网络摄像头镜像 (V4L2) (仅限Linux)
 - 物理[键盘][hid-keyboard]和[鼠标][hid-mouse]模拟 (HID)
 - [游戏手柄](doc/gamepad.md)支持
 - [OTG模式](doc/otg.md)
 - 以及更多…

[hid-keyboard]: doc/keyboard.md#physical-keyboard-simulation
[hid-mouse]: doc/mouse.md#physical-mouse-simulation

## 前提条件

安卓设备至少需要API 21 (Android 5.0)。

[音频转发](doc/audio.md) 支持API >= 30 (Android 11+)。

确保你在设备上[启用了USB调试][enable-adb]。

[enable-adb]: https://developer.android.com/studio/debug/dev-options#enable

在一些设备上（尤其是小米），你可能会遇到以下错误：

```
java.lang.SecurityException: Injecting input events requires the caller (or the source of the instrumentation, if any) to have the INJECT_EVENTS permission.
```

在这种情况下，你需要启用[一个额外的选项][control] `USB调试 (安全设置)`（这是一个不同于`USB调试`的项目）以使用键盘和鼠标控制设备。设置此选项后需要重启设备。

[control]: https://github.com/Genymobile/scrcpy/issues/70#issuecomment-373286323

请注意，在[OTG模式](doc/otg.md)下运行scrcpy不需要USB调试。

## 获取应用

 - [Linux](doc/linux.md)
 - [Windows](doc/windows.md)
 - [macOS](doc/macos.md)

## 使用示例

有很多选项，在单独的页面中有[文档](#user-documentation)。以下是一些常见示例。

 - 以H.265格式捕获屏幕（更高质量），限制大小为1920，限制帧率为60fps，禁用音频，并通过模拟物理键盘控制设备：

    ```bash
    scrcpy --video-codec=h265 --max-size=1920 --max-fps=60 --no-audio --keyboard=uhid
    scrcpy --video-codec=h265 -m1920 --max-fps=60 --no-audio -K  # 简短版本
    ```

 - 使用设备摄像头录制1920x1080的H.265格式到MP4文件1920x1080（和麦克风）：

    ```bash
    scrcpy --video-source=camera --video-codec=h265 --camera-size=1920x1080 --record=file.mp4
    ```

 - 捕获设备前置摄像头并将其作为网络摄像头在电脑上展示（在Linux上）：

    ```bash
    scrcpy --video-source=camera --camera-size=1920x1080 --camera-facing=front --v4l2-sink=/dev/video2 --no-playback
    ```

 - 通过模拟物理键盘和鼠标控制设备（不使用镜像）（不需要USB调试）：

    ```bash
    scrcpy --otg
    ```

 - 使用插入电脑的游戏手柄控制设备：

    ```bash
    scrcpy --gamepad=uhid
    scrcpy -G  # 简短版本
    ```

## 用户文档

该应用程序提供了很多功能和配置选项。它们记录在以下页面中：

 - [连接](doc/connection.md)
 - [视频](doc/video.md)
 - [音频](doc/audio.md)
 - [控制](doc/control.md)
 - [键盘](doc/keyboard.md)
 - [鼠标](doc/mouse.md)
 - [游戏手柄](doc/gamepad.md)
 - [设备](doc/device.md)
 - [窗口](doc/window.md)
 - [录制](doc/recording.md)
 - [隧道](doc/tunnels.md)
 - [OTG](doc/otg.md)
 - [摄像头](doc/camera.md)
 - [Video4Linux](doc/v4l2.md)
 - [快捷键](doc/shortcuts.md)

## 资源

 - [FAQ](FAQ.md)
 - [翻译][wiki]（不一定是最新的）
 - [编译说明](doc/build.md)
 - [开发者](doc/develop.md)

[wiki]: https://github.com/Genymobile/scrcpy/wiki

## 文章

- [介绍scrcpy][article-intro]
- [Scrcpy现在可以无线工作][article-tcpip]
- [Scrcpy 2.0，带音频][article-scrcpy2]

[article-intro]: https://blog.rom1v.com/2018/03/introducing-scrcpy/
[article-tcpip]: https://www.genymotion.com/blog/open-source-project-scrcpy-now-works-wirelessly/
[article-scrcpy2]: https://blog.rom1v.com/2023/03/scrcpy-2-0-with-audio/

## 联系我们

你可以为bug报告、功能请求或一般问题打开一个[issue]。

对于bug报告，请先阅读[FAQ](FAQ.md)，你可能会立即找到问题的解决方案。

[issue]: https://github.com/Genymobile/scrcpy/issues

你也可以使用以下方式联系我们：

 - Reddit: [`r/scrcpy`](https://www.reddit.com/r/scrcpy)
 - Twitter: [`@scrcpy_app`](https://twitter.com/scrcpy_app)

## 捐赠

我是[@rom1v](https://github.com/rom1v)，scrcpy的作者和维护者。

如果你喜欢这个应用程序，你可以[支持我的开源工作][donate]：
 - [GitHub Sponsors](https://github.com/sponsors/rom1v)
 - [Liberapay](https://liberapay.com/rom1v/)
 - [PayPal](https://paypal.me/rom2v)

[donate]: https://blog.rom1v.com/about/#support-my-open-source-work

## 许可证

    版权所有 (C) 2018 Genymobile
    版权所有 (C) 2018-2024 Romain Vimont

    根据Apache许可证2.0版（“许可证”）授权；
    除非符合许可证，否则你不能使用这个文件。
    你可以在以下网址获取许可证副本：

        http://www.apache.org/licenses/LICENSE-2.0

    除非适用法律要求或书面同意，按许可证分发的软件
    是按“原样”分发的，没有任何明示或暗示的担保。
    参见许可证了解管理权限和限制的具体语言。