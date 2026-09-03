valid for scrcpy 4.1  
combined from readme, faq, and scrcpy.exe -help text  

# tips

0. keep adding tips
0. scrcpy command line flags are case sensitive !
1. useful flags for beginners. ( the flags list is too long )  
    
    `-S --max-fps=30 --no-audio --no-video --keep-active --mouse=uhid` --start-app=com.android.vending  
description of above flags in order : 
    - turn phone's screen off ONLY
    - limit fps ( save battery and prevent heating ) 
    - who needs audio and video anyways ? [who needs it anyways ](https://youtu.be/Ud3psboXIoo?t=5) ? 
    - prevent scrcpy blanking out ( due to sleep )  
    - make scrcpy capture your mouse ( like a fps game ) and then show a mouse cursor on android.
    - start app google play store ( you can then search any app and start it from play store )

2. using scrcpy over wifi/hotspot ( very useful for android tv as well )  

    1. activate adb over tcp/ip  
    connect phone via usb and accept prompts.  

    2. Embrace the Freedom Spirit and liberate yourself from the tyranny of unreliable USB cables!  
    `$ adb tcpip 5555`  
    skip this step for for android 7/8 tvs (enabled by default).  

    2. get your ip address  
    `$ adb shell ip route`  
    example output: "blah blah blah ... src 10.144.13.148". the ip is 10.144.13.148. note it and unplug phone.  
    (if using hotspot, on windows run `ipconfig`. your phone ip is the default gateway ipv4. on linux its `ifconifg` )
    
    3. connect adb wirelessly  
    `$ adb connect <your_android_ip>:5555`  
    

    4. run scrcpy  
    `$ scrcpy`  
    technologia : you can run various apps on android tv , use `adb --install -g c:\users\myewaste\downloads\anyapp.apk` , and mouse click works in it.   

    5. shortcut (skip steps 1-4)  
    if you know your ip and adb over tcp/ip is active, run in one command:  
    `$ scrcpy --tcpip=<your_android_ip>:5555`  
# Command Line Flags

### Display & Window Management

| Flag | Description |
|---|---|
| `--always-on-top` | Make scrcpy window always on top (above other windows). |
| `--background-color=<hexcolor>` | Set the background color, encoded as hexadecimal color code (e.g., #222 or 234567). Default is dark gray. |
| `--crop=<width:height:x:y>` | Crop the device screen on the server based on the device's natural orientation. |
| `--disable-screensaver` | Disable the computer's screensaver while scrcpy is running. |
| `--display-id=<id>` | Specify the device display ID to mirror. Default is 0. |
| `--display-ime-policy=<value>` | Set the policy for the IME (Input Method Editor). Options: local, fallback, hide. |
| `--display-orientation=<value>` | Set the initial display orientation. Options: 0, 90, 180, 270, flip0, flip90, flip180, flip270. Default is 0. |
| `-f`, `--fullscreen` | Start in fullscreen. |
| `-x`, `--flex-display` | Continuously resize the virtual display to match the client window. |
| `--new-display[=<width>x<height>[/<dpi>]]` | Create a new virtual display with the specified resolution and density. If omitted, defaults to main display dimensions. |
| `--no-vd-destroy-content` | Prevent running apps from closing when a virtual display is removed; apps are migrated back to the main display. |
| `--no-vd-system-decorations` | Disable virtual display system decorations flag. |
| `--no-window` | Disable scrcpy window entirely. Implies `--no-video-playback`. |
| `--no-window-aspect-ratio-lock` | Disable window aspect ratio lock, allowing free resizing with borders. |
| `--render-driver=<name>` | Request SDL to use a specific render driver (direct3d, opengl, opengles2, opengles, metal, software). |
| `--render-fit=<mode>` | Configure how rendering fits the window (letterbox, stretched, unscaled). Default is letterbox unless `--flex-display` is used. |
| `--window-borderless` | Disable window decorations (display a borderless window). |
| `--window-title=<text>` | Set a custom window title. |
| `--window-x=<value>`, `--window-y=<value>` | Set the initial window position. Default is auto. |
| `--window-width=<value>`, `--window-height=<value>` | Set the initial window dimensions. Default is 0 (automatic). |

### Video & Codecs

| Flag | Description |
|---|---|
| `--angle=<degrees>` | Rotate the video content by a custom angle, in degrees (clockwise). |
| `-b`, `--video-bit-rate=<value>` | Encode the video at the given bit rate (e.g., 8M for 8000000 bits/s). Default is 8M. |
| `--capture-orientation=<value>` | Set the capture video orientation (0, 90, 180, 270, and flips). Prefix with @ to lock to natural or initial orientation. |
| `--ignore-video-encoder-constraints` | Bypass reported video encoder size and alignment limits if the device reports incorrect capabilities. |
| `--list-encoders` | List video and audio encoders available on the device. |
| `-m`, `--max-size=<value>` | Limit both width and height of the video, preserving aspect ratio. Default is 0 (unlimited). |
| `--max-fps=<value>` | Limit the frame rate of screen capture. |
| `--min-size-alignment=<alignment>` | Configure the minimum video size alignment (power-of-2 values: 1, 2, 4, 8, 16). Default is 1. |
| `--no-downsize-on-error` | Disable automatic retry with a lower definition on MediaCodec errors. |
| `--no-mipmaps` | Disable mipmap generation used for downscaling quality in OpenGL. |
| `--no-video` | Disable video forwarding entirely. |
| `--no-video-playback` | Disable video playback on the computer. |
| `-N`, `--no-playback` | Disable both video and audio playback on the computer. |
| `--v4l2-sink=<dev>` | Output to v4l2loopback device (Linux only). |
| `--v4l2-buffer=<ms>` | Add a buffering delay before pushing V4L2 frames (Linux only). |
| `--video-buffer=<ms>` | Add a buffering delay before displaying video frames to compensate for jitter. Default is 0. |
| `--video-codec=<name>` | Select a video codec (h264, h265, av1, vp8, vp9). Default is h264. |
| `--video-codec-options=<key[:type]=value[,...]>` | Set a list of options for the device video encoder. |
| `--video-encoder=<name>` | Use a specific MediaCodec video encoder. |
| `--video-source=<source>` | Select the video source (display or camera). Default is display. |

### Audio Settings

| Flag | Description |
|---|---|
| `--audio-bit-rate=<value>` | Encode audio at the given bit rate. Default is 128K. |
| `--audio-buffer=<ms>` | Configure the audio buffering delay. Default is 50ms. |
| `--audio-codec=<name>` | Select an audio codec (opus, aac, flac, raw). Default is opus. |
| `--audio-codec-options=<key[:type]=value[,...]>` | Set a list of options for the device audio encoder. |
| `--audio-dup` | Duplicate audio (capture and keep playing on the device). Only available with `--audio-source=playback`. |
| `--audio-encoder=<name>` | Use a specific MediaCodec audio encoder. |
| `--audio-source=<source>` | Select the audio input channel (output, playback, mic, mic-unprocessed, mic-camcorder, mic-voice-recognition, mic-voice-communication, voice-call, voice-call-uplink, voice-call-downlink, voice-performance). Default is output. |
| `--audio-output-buffer=<ms>` | Configure the size of the SDL audio output buffer. Default is 10ms. |
| `--no-audio` | Disable audio forwarding. |
| `--no-audio-playback` | Disable audio playback on the computer. |
| `--require-audio` | Force scrcpy to fail if audio is enabled but does not work. |

### Camera Controls

| Flag | Description |
|---|---|
| `--camera-ar=<ar>` | Select the camera size by its aspect ratio (sensor, `<num>:<den>`, or `<value>`). |
| `--camera-facing=<facing>` | Select device camera by facing direction (front, back, external). |
| `--camera-fps=<value>` | Specify the camera capture frame rate. |
| `--camera-high-speed` | Enable high-speed camera capture mode. |
| `--camera-id=<id>` | Specify the device camera ID to mirror. |
| `--camera-size=<width>x<height>` | Specify an explicit camera capture size. |
| `--camera-torch` | Turn on the camera torch immediately upon startup. |
| `--camera-zoom=<zoom>` | Specify the initial camera zoom level. |
| `--list-cameras` | List all accessible device cameras and configurations. |
| `--list-camera-sizes` | List the valid camera capture sizes. |

### Input & Device Control

| Flag | Description |
|---|---|
| `-G`, `--gamepad=<mode>` | Select how to send gamepad inputs (disabled, uhid, aoa). *Note: `-G` is an alias for `--gamepad=uhid` (or aoa if OTG).* |
| `-K`, `--keyboard=<mode>` | Select how to send keyboard inputs (disabled, sdk, uhid, aoa). *Note: `-K` is an alias for `--keyboard=uhid` (or aoa).* |
| `-M`, `--mouse=<mode>` | Select how to send mouse inputs (disabled, sdk, uhid, aoa). *Note: `-M` is an alias for `--mouse=uhid` (or aoa).* |
| `--mouse-bind=<xxxx[:xxxx]>` | Configure bindings of secondary clicks (right, middle, 4th, 5th). |
| `-n`, `--no-control` | Disable all device control (run in read-only/view-only mode). |
| `--keep-active` | Periodically signal user activity to prevent the device from sleeping. |
| `-w`, `--stay-awake` | Keep the device awake while scrcpy is running and plugged in. |
| `--screen-off-timeout=<seconds>` | Set the screen off timeout while scrcpy is running. |
| `--power-off-on-close` | Turn the device screen off when closing scrcpy. |
| `-S`, `--turn-screen-off` | Turn the device screen off immediately upon connection. |
| `--no-power-on` | Do not power on the device on start. |
| `--legacy-paste` | Inject computer clipboard text as a sequence of key events on Ctrl+V. |
| `--no-clipboard-autosync` | Disable automatic synchronization of clipboard data. |
| `--no-key-repeat` | Do not forward repeated key events when a key is held down. |
| `--no-mouse-hover` | Do not forward mouse hover events (motion without clicks). |
| `--otg` | Run in OTG mode to simulate physical keyboard and mouse via USB, without adb or mirroring. |
| `--prefer-text` | Inject alpha characters and space as text events instead of key events. |
| `--raw-key-events` | Inject key events for all input keys, ignoring text events. |
| `--shortcut-mod=<key>` | Specify the modifiers to use for scrcpy shortcuts (e.g., lctrl, lalt, lsuper). Default is lalt,lsuper. |
| `-t`, `--show-touches` | Enable "show touches" on start (physical touches only). |

### App Launching & Recording

| Flag | Description |
|---|---|
| `--list-apps` | List applications installed on the target device. |
| `--list-displays` | List device displays. |
| `--start-app=<name>` | Start an Android app by its package name upon connection. Use `?` for partial matches and `+` to force-stop before starting. |
| `-r`, `--record=<file.mp4>` | Record screen to a file. |
| `--record-format=<format>` | Force recording format (mp4, mkv, m4a, mka, opus, aac, flac, wav). |
| `--record-orientation=<value>` | Set the record orientation (0, 90, 180, 270). Default is 0. |
| `--time-limit=<seconds>` | Set the maximum mirroring time, in seconds. |

### Connection & System Options

| Flag | Description |
|---|---|
| `-d`, `--select-usb` | Use USB device if multiple devices are connected. |
| `-e`, `--select-tcpip` | Use TCP/IP device if multiple devices are connected. |
| `-s`, `--serial=<serial>` | Connect to a specific device by its serial number. |
| `--tcpip[=[+]ip[:port]]` | Configure and connect the device over TCP/IP. |
| `--force-adb-forward` | Do not attempt to use "adb reverse" to connect to the device. |
| `--kill-adb-on-close` | Kill adb when scrcpy terminates. |
| `--no-cleanup` | Disable restoring the device state (touches, stay awake, power mode) on exit. |
| `--no-terminal-title` | Disable terminal title updates. |
| `-p`, `--port=<port[:port]>` | Set the TCP port (range) used by the client to listen. Default is 27183:27199. |
| `--pause-on-exit[=mode]` | Configure terminal pause on exit (true, false, if-error) to read error messages. |
| `--push-target=<path>` | Set the target directory for pushing files by drag & drop. Default is `/sdcard/Download/`. |
| `--tunnel-host=<ip>`, `--tunnel-port=<port>` | Set the IP/port of the adb tunnel to reach the scrcpy server. Automatically enables `--force-adb-forward`. |
| `-v`, `--version` | Print the version of scrcpy. |
| `-V`, `--verbosity=<value>` | Set the log level (verbose, debug, info, warn, error). Default is info. |
| `--print-fps` | Start FPS counter to print framerate logs to the console. |  

# keyboard shortcuts

(note: mod is by default left-alt or left-super)

| Shortcut | Action |
|---|---|
| mod+q | quit |
| mod+f / f11 | switch fullscreen mode |
| mod+left / mod+right | rotate display left / right |
| mod+shift+left / mod+shift+right | flip display horizontally |
| mod+shift+up / mod+shift+down | flip display vertically |
| mod+z / mod+shift+z | pause / unpause display |
| mod+shift+r | reset video capture/encoding |
| mod+g | resize window to 1:1 (pixel-perfect) |
| mod+w / double-click black borders | resize window to remove black borders |
| mod+h / middle-click | click home |
| mod+b / mod+backspace / right-click (screen on) | click back |
| mod+s / 4th-click | click app_switch |
| mod+m | click menu |
| mod+up / mod+down | volume up / down |
| mod+p | click power (turn screen on/off) |
| right-click (screen off) | power on |
| mod+o / mod+shift+o | turn device screen off (keep mirroring) / turn on |
| mod+r | rotate device screen |
| mod+n / 5th-click | expand notification panel |
| mod+shift+n | collapse notification panel |
| mod+c / mod+x / mod+v | copy / cut / paste device clipboard |
| mod+shift+v | inject computer clipboard text as a sequence of key events |
| mod+k | open keyboard settings on the device |
| mod+i | enable/disable fps counter in logs |
| ctrl+click-and-move | pinch-to-zoom and rotate |
| shift+click-and-move | tilt vertically |
| ctrl+shift+click-and-move | tilt horizontally |
| drag & drop apk / file | install apk or push file to device |
| mod+t / mod+shift+t | turn on / off camera torch |
| mod+up / mod+down | zoom camera in / out |

# environment variables & exit status

environment variables:

| Variable | Description |
|---|---|
| adb | path to custom adb executable. |
| android_serial | device serial to use if no selector is specified. |
| scrcpy_icon_dir | path to the icon directory. |
| scrcpy_server_path | path to the server binary. |

exit status:

| Status | Description |
|---|---|
| 0 | normal program termination |
| 1 | start failure |
| 2 | device disconnected while running |