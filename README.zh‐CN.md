_Only the original [README] is guaranteed to be up-to-date._

只有英文原版的 [README] 是保证最新的。其他语言的翻译可能会滞后。

**注意：此 GitHub 仓库 (<https://github.com/Genymobile/scrcpy>) 是scrcpy的唯一官方下载渠道，为了安全等因素考虑，强烈不建议从其他网站下载scrcpy。**


# scrcpy (v5.1)

<img src="https://github.com/Genymobile/scrcpy/raw/master/app/data/scrcpy.svg" width="128" height="128" alt="scrcpy" align="right" />

（发音为“**scr**een **c**o**py**”）

scrcpy是一个可以通过 USB 或 [TCP/IP](doc/connection.md#tcpip-wireless) 将 Android 设备投屏至电脑的软件，且可直接使用电脑的键盘和鼠标进行操作，无需 root 权限，也无需在设备端安装任何应用。支持 _Linux_、_Windows_ 和 _macOS_ 系统。

[![Linux](https://img.shields.io/badge/Linux-download-orange?style=for-the-badge&logo=linux)](doc/linux.md)&nbsp;
[![Windows](https://img.shields.io/badge/Windows-download-blue?style=for-the-badge&logo=windows)](doc/windows.md)&nbsp;
[![macOS](https://img.shields.io/badge/macOS-download-brightgreen?style=for-the-badge&logo=apple)](doc/macos.md)&nbsp;

![screenshot](https://github.com/Genymobile/scrcpy/raw/master/assets/screenshot-debian-600.jpg)

特点：

- **简单轻量**：原生，仅显示设备屏幕
- **高效性能**：30~120fps，因设备而异
- **高清画质**：1920×1080 或更高
- **低延迟**：[35~70ms 低延迟](https://github.com/Genymobile/scrcpy/pull/646)
- **启动迅速**：仅需约1秒即可启动
- **非侵入性**：无需在设备端安装任何应用
- **隐私安全**：无需账号、无需联网、无广告
- **自由**：免费且开源

功能：
- [音频转发](https://github.com/Genymobile/scrcpy/blob/master/doc/audio.md) (Android 11+)
- [屏幕录制](https://github.com/Genymobile/scrcpy/blob/master/doc/recording.md)
- [虚拟显示器](https://github.com/Genymobile/scrcpy/blob/master/doc/virtual_display.md) (独立于设备自带的屏幕显示，相当于插上一个外接屏幕)
- 镜像时[设备可息屏](https://github.com/Genymobile/scrcpy/blob/master/doc/device.md#turn-screen-off)
- [跨设备剪切板共享](https://github.com/Genymobile/scrcpy/blob/master/doc/control.md#copy-paste)
- [可自定义投屏画质](https://github.com/Genymobile/scrcpy/blob/master/doc/video.md)
- [可投屏设备摄像头](https://github.com/Genymobile/scrcpy/blob/master/doc/camera.md) (Android 12+)
- [投屏为网络摄像头 (V4L2)](doc/v4l2.md) (仅Linux)
- 模拟物理 [键盘](https://github.com/Genymobile/scrcpy/blob/master/doc/keyboard.md#physical-keyboard-simulation) 和 [鼠标](https://github.com/Genymobile/scrcpy/blob/master/doc/keyboard.md#physical-keyboard-simulation) (HID)
- 支持[游戏手柄](https://github.com/Genymobile/scrcpy/blob/master/doc/gamepad.md)
- [OTG模式](https://github.com/Genymobile/scrcpy/blob/master/doc/otg.md)
- 等等…

## 运行要求

Android 设备至少需要 API 21（Android 5.0）。

API >= 30（Android 11+）可支持 [音频转发](https://github.com/Genymobile/scrcpy/blob/master/doc/audio.md)。

设备端需打开 [ USB 调试][enable-adb]。

[enable-adb]: https://developer.android.com/studio/debug/dev-options#enable

对于小米设备，还需要打开`USB调试（安全设置）`，否则还可能会遇到以下错误：

```
java.lang.SecurityException: Injecting input events requires the caller (or the source of the instrumentation, if any) to have the INJECT_EVENTS permission.
```

详见[此处](https://github.com/Genymobile/scrcpy/issues/70#issuecomment-373286323)。可能还需要重启才能生效。

另外，[OTG模式](https://github.com/Genymobile/scrcpy/blob/master/doc/otg.md)不需要USB调试，但设备必须是有线连接，且无法投屏。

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
- [其他快捷方式](https://github.com/Genymobile/scrcpy/blob/master/doc/shortcuts.md)

## 示例

scrcpy还有诸多参数，可以点[这里](https://github.com/Genymobile/scrcpy/tree/master?tab=readme-ov-file#user-documentation)查看详情。以下列出了一些常见示例。

- H.265（更高质量）格式，尺寸限制为 1920 像素，帧率限制为 60fps，禁用音频，键盘为UHID模式（模拟一个直接插在设备USB口上的键盘）：

```bash
scrcpy --video-codec=h265 --max-size=1920 --max-fps=60 --no-audio --keyboard=uhid
scrcpy --video-codec=h265 -m1920 --max-fps=60 --no-audio -K #简写
```

- 新建一个虚拟显示器投屏并启动 VLC（独立于设备自带的屏幕，相当于插上一个外接屏幕）：

```bash
scrcpy --new-display=1920x1080 --start-app=org.videolan.vlc
```

- 将设备摄像头和麦克风以 1920x1080 分辨率的 H.265 格式录制为 MP4 文件：

```bash
scrcpy --video-source=camera --video-codec=h265 --camera-size=1920x1080 --record=file.mp4
```

- 捕获设备的前置摄像头并将其作为网络摄像头 (仅 Linux)：

```bash
scrcpy --video-source=camera --camera-size=1920x1080 --camera-facing=front --v4l2-sink=/dev/video2 --no-playback
```

- OTG模式，可模拟直接插在设备USB口的键盘鼠标来控制设备，无需打开 USB 调试，但也无法投屏：

```bash
scrcpy --otg
```

- 使用接在电脑上的游戏手柄控制器控制设备：

```bash
scrcpy --gamepad=uhid
scrcpy -G #简写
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
 - [验证文件签名](https://github.com/Genymobile/scrcpy/blob/master/doc/verify-release.md)

## 其他文章

- [Introducing scrcpy](https://blog.rom1v.com/2018/03/introducing-scrcpy/)
- [Scrcpy now works wirelessly!](https://www.genymotion.com/blog/open-source-project-scrcpy-now-works-wirelessly/)
- [Scrcpy 2.0, with audio](https://blog.rom1v.com/2023/03/scrcpy-2-0-with-audio/)

## 联系我们

如果你遇到什么bug、想要新功能或只是想问问题，都可以开一个[issue]。

对于bug，请先阅读[FAQ](https://github.com/Genymobile/scrcpy/wiki/FAQ)，里面可能已经有你的问题了。

[issue]: https://github.com/Genymobile/scrcpy/issues

其他联系方式：

 - Reddit: [`r/scrcpy`](https://www.reddit.com/r/scrcpy)
 - BlueSky: [`@scrcpy.bsky.social`](https://bsky.app/profile/scrcpy.bsky.social)
 - Twitter: [`@scrcpy_app`](https://twitter.com/scrcpy_app)

## 捐赠

[@rom1v](https://github.com/rom1v)是scrcpy的作者和维护者。

如果你喜欢scrcpy，可以去[支持一下作者][donate]:
 - [GitHub Sponsors](https://github.com/sponsors/rom1v)
 - [Liberapay](https://liberapay.com/rom1v/)
 - [PayPal](https://paypal.me/rom2v)

[donate]: https://blog.rom1v.com/about/#support-my-open-source-work

## License

    Copyright (C) 2018 Genymobile
    Copyright (C) 2018-2026 Romain Vimont

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.