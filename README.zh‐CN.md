_Only the original [README] is guaranteed to be up-to-date._

只有原版的 [README] 是保证最新的。其他语言的翻译可能会有滞后。

**此 GitHub 仓库 (<https://github.com/Genymobile/scrcpy>) 是scrcpy的唯一官方下载渠道，为了安全等因素考虑，强烈不建议从其他网站下载scrcpy。**

# scrcpy (v3.2)

<img src="https://github.com/Genymobile/scrcpy/raw/master/app/data/icon.svg" width="128" height="128" alt="scrcpy" align="right" />

_发音为“**scr**een **c**o**py**”_

此程序可将通过 USB 或 [TCP/IP](doc/connection.md#tcpip-wireless) 连接的 Android 设备镜像至电脑（视频和音频皆可），且可直接使用计算机的键盘和鼠标进行操作，无需 root 权限，也无需在设备端安装任何应用。支持 _Linux_、_Windows_ 和 _macOS_ 系统。

![screenshot](https://github.com/Genymobile/scrcpy/raw/master/assets/screenshot-debian-600.jpg)

特色：

- **简单轻量**：原生，仅显示设备屏幕
- **性能高效**：30~120fps，取决于设备
- **画质高清**：1920×1080 或更高
- **延迟低**：[35~70ms 低延迟](https://github.com/Genymobile/scrcpy/pull/646)
- **启动迅速**：仅需约1秒即可启动
- **非侵入性**：无需在 Android 设备上安装应用
- **隐私安全**：无需账号、无需联网、无广告
- **自由**：scrcpy免费且开源

功能：
- [音频转发](https://github.com/Genymobile/scrcpy/blob/master/doc/audio.md)
- [屏幕录制](https://github.com/Genymobile/scrcpy/blob/master/doc/recording.md)
- 支持[虚拟显示](https://github.com/Genymobile/scrcpy/blob/master/doc/virtual_display.md)
- 镜像时[设备可息屏](https://github.com/Genymobile/scrcpy/blob/master/doc/device.md#turn-screen-off)
- [跨设备剪切板共享](https://github.com/Genymobile/scrcpy/blob/master/doc/control.md#copy-paste)
- [可自定义镜像质量](https://github.com/Genymobile/scrcpy/blob/master/doc/video.md)
- [镜像设备摄像头](https://github.com/Genymobile/scrcpy/blob/master/doc/camera.md) (Android 12+)
- [镜像为网络摄像头 (V4L2)](doc/v4l2.md) (仅Linux)
- 物理 [键盘](https://github.com/Genymobile/scrcpy/blob/master/doc/keyboard.md#physical-keyboard-simulation) 和 [鼠标](https://github.com/Genymobile/scrcpy/blob/master/doc/keyboard.md#physical-keyboard-simulation) 模拟 (HID)
- [游戏手柄](https://github.com/Genymobile/scrcpy/blob/master/doc/gamepad.md) 支持
- [OTG 模式](https://github.com/Genymobile/scrcpy/blob/master/doc/otg.md)
- 等等…

## 运行要求

Android 设备需至少为 API 21（Android 5.0）。

API >= 30（Android 11+）可支持 [音频转发](https://github.com/Genymobile/scrcpy/blob/master/doc/audio.md)。

设备端需 [启用 `USB 调试`][enable-adb]。

[enable-adb]: https://developer.android.com/studio/debug/dev-options#enable

在某些设备上（尤其是小米），可能会遇到以下错误：

```
java.lang.SecurityException: Injecting input events requires the caller (or the source of the instrumentation, if any) to have the INJECT_EVENTS permission.
```

对于小米，还需打开`USB调试（安全设置）`（就在`USB调试`的下方），以允许电脑端使用键盘和鼠标控制设备。详见[此处](https://github.com/Genymobile/scrcpy/issues/70#issuecomment-373286323)。可能需要重启设备才能生效。

也可以使用[OTG模式](https://github.com/Genymobile/scrcpy/blob/master/doc/otg.md)运行scrcpy。此模式无需USB调试，但设备需通过USB连接，无法镜像屏幕和音频，游戏手柄也默认禁用。

## 下载

- [Linux](https://github.com/Genymobile/scrcpy/blob/master/doc/linux.md)
- [Windows](https://github.com/Genymobile/scrcpy/blob/master/doc/windows.md)（如有需要，可阅读[运行教程](https://github.com/Genymobile/scrcpy/blob/master/doc/windows.md#run))
- [macOS](https://github.com/Genymobile/scrcpy/blob/master/doc/macos.md)

## 食用方法

- [降低分辨率](https://github.com/Genymobile/scrcpy/blob/master/doc/video.md#size) 可以提高性能
(`scrcpy -m1024`)
- [右键单击](https://github.com/Genymobile/scrcpy/blob/master/doc/mouse.md#mouse-bindings) 为返回键
- [中键单击](https://github.com/Genymobile/scrcpy/blob/master/doc/mouse.md#mouse-bindings) 为HOME键
- <kbd>Alt</kbd>+<kbd>f</kbd> 切换 [全屏](https://github.com/Genymobile/scrcpy/blob/master/doc/window.md#fullscreen)
- 其他[快捷方式](https://github.com/Genymobile/scrcpy/blob/master/doc/shortcuts.md)

## 示例

scrcpy还有诸多参数，可以在[这里](https://github.com/Genymobile/scrcpy/tree/master?tab=readme-ov-file#user-documentation)查看。以下列出了一些常见示例。

- H.265（更高质量）格式，尺寸限制为 1920 像素，帧率限制为 60fps，禁用音频，键盘为UHID模式（模拟一个直接插在设备USB口上的键盘）：

```bash
scrcpy --video-codec=h265 --max-size=1920 --max-fps=60 --no-audio --keyboard=uhid
scrcpy --video-codec=h265 -m1920 --max-fps=60 --no-audio -K # 简写
```

- 在新的虚拟显示器中启动 VLC（独立于设备自带的屏幕，相当于插上一个外接屏幕）：

```bash
scrcpy --new-display=1920x1080 --start-app=org.videolan.vlc
```

- 将设备摄像头和麦克风以 1920x1080 的 H.265 格式录制为 MP4 文件：

```bash
scrcpy --video-source=camera --video-codec=h265 --camera-size=1920x1080 --record=file.mp4
```

- 捕获设备的前置摄像头并将其作为网络摄像头公开（在 Linux 上）：

```bash
scrcpy --video-source=camera --camera-size=1920x1080 --camera-facing=front --v4l2-sink=/dev/video2 --no-playback
```

- OTG模式，可模拟直接插在设备USB口的键盘鼠标来控制设备，无需 USB 调试，但无法镜像设备屏幕：

```bash
scrcpy --otg
```

- 使用接在电脑上的游戏手柄控制器控制设备：

```bash
scrcpy --gamepad=uhid
scrcpy -G # 简写
```
## 使用手册

scrcpy还有诸多功能和配置选项，可以前往以下页面查阅。

 - [连接](https://github.com/Genymobile/scrcpy/blob/master/doc/connection.md)
 - [视频](https://github.com/Genymobile/scrcpy/blob/master/doc/video.md)
 - [音频](https://github.com/Genymobile/scrcpy/blob/master/doc/audio.md)
 - [控制](https://github.com/Genymobile/scrcpy/blob/master/doc/control.md)
 - [键盘](https://github.com/Genymobile/scrcpy/blob/master/doc/keyboard.md)
 - [鼠标](https://github.com/Genymobile/scrcpy/blob/master/doc/mouse.md)
 - [手柄](https://github.com/Genymobile/scrcpy/blob/master/doc/gamepad.md)
 - [设备](https://github.com/Genymobile/scrcpy/blob/master/doc/device.md)
 - [窗口](https://github.com/Genymobile/scrcpy/blob/master/doc/window.md)
 - [录制](https://github.com/Genymobile/scrcpy/blob/master/doc/recording.md)
 - [隧道连接](https://github.com/Genymobile/scrcpy/blob/master/doc/tunnels.md)
 - [OTG](https://github.com/Genymobile/scrcpy/blob/master/doc/otg.md)
 - [摄像头](https://github.com/Genymobile/scrcpy/blob/master/doc/camera.md)
 - [Video4Linux](https://github.com/Genymobile/scrcpy/blob/master/doc/v4l2.md)
 - [快捷键](https://github.com/Genymobile/scrcpy/blob/master/doc/shortcuts.md)

## 其他资源

 - [FAQ](https://github.com/Genymobile/scrcpy/wiki/FAQ.zh‐CN)
 - [翻译](https://github.com/Genymobile/scrcpy/wiki)（不一定最新）
 - [编译说明](https://github.com/Genymobile/scrcpy/blob/master/doc/build.md)
 - [开发者文档](https://github.com/Genymobile/scrcpy/blob/master/doc/develop.md)

## 其他文章

- [Introducing scrcpy](https://blog.rom1v.com/2018/03/introducing-scrcpy/)
- [Scrcpy now works wirelessly!](https://www.genymotion.com/blog/open-source-project-scrcpy-now-works-wirelessly/)
- [Scrcpy 2.0, with audio](https://blog.rom1v.com/2023/03/scrcpy-2-0-with-audio/)

## 联系我们

如果你遇到什么bug、想要新功能或只是想问问题，都可以开一个[issue]。

对于bug，请先阅读[FAQ](https://github.com/Genymobile/scrcpy/wiki/FAQ.zh-Hans)，里面可能已经有你的问题了。

[issue]: https://github.com/Genymobile/scrcpy/issues

其他联系方式：

 - Reddit: [`r/scrcpy`](https://www.reddit.com/r/scrcpy)
 - BlueSky: [`@scrcpy.bsky.social`](https://bsky.app/profile/scrcpy.bsky.social)
 - Twitter: [`@scrcpy_app`](https://twitter.com/scrcpy_app)

## 捐赠

[@rom1v](https://github.com/rom1v)是scrcpy的作者和维护者。

如果你喜欢scrcpy，你可以去[支持一下`rom1v`的开源工作][donate]:
 - [GitHub Sponsors](https://github.com/sponsors/rom1v)
 - [Liberapay](https://liberapay.com/rom1v/)
 - [PayPal](https://paypal.me/rom2v)

[donate]: https://blog.rom1v.com/about/#support-my-open-source-work

## 许可证

    版权所有 (C) 2018 Genymobile
    版权所有 (C) 2018-2025 Romain Vimont

    根据Apache许可证2.0版（“许可证”）授权；
    除非符合许可证，否则你不能使用这个文件。
    你可以在以下网址获取许可证副本：

        http://www.apache.org/licenses/LICENSE-2.0

    除非适用法律要求或书面同意，按许可证分发的软件
    是按“原样”分发的，没有任何明示或暗示的担保。
    参见许可证了解管理权限和限制的具体语言。