valid for scrcpy 4.1  
combined from readme, faq, and scrcpy.exe -help text  
ai was used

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

# command line flags

### display & window management

| Flag | Description |
|---|---|
| --always-on-top | make scrcpy window always on top (above other windows). |
| --background-color=<hexcolor> | set the background color, encoded as hexadecimal color code (e.g., #222 or 234567). default is dark gray. |
| --crop=<width:height:x:y> | crop the device screen on the server based on the device's natural orientation. |
| --disable-screensaver | disable the computer's screensaver while scrcpy is running. |
| --display-id=<id> | specify the device display id to mirror. default is 0. |
| --display-ime-policy=<value> | set the policy for the ime (input method editor). options: local, fallback, hide. |
| --display-orientation=<value> | set the initial display orientation. options: 0, 90, 180, 270, flip0, flip90, flip180, flip270. default is 0. |
| -f, --fullscreen | start in fullscreen. |
| -x, --flex-display | continuously resize the virtual display to match the client window. |
| --new-display[=<width>x<height>[/<dpi>]] | create a new virtual display with the specified resolution and density. if omitted, defaults to main display dimensions. |
| --no-vd-destroy-content | prevent running apps from closing when a virtual display is removed; apps are migrated back to the main display. |
| --no-vd-system-decorations | disable virtual display system decorations flag. |
| --no-window | disable scrcpy window entirely. implies --no-video-playback. |
| --no-window-aspect-ratio-lock | disable window aspect ratio lock, allowing free resizing with borders. |
| --render-driver=<name> | request sdl to use a specific render driver (direct3d, opengl, opengles2, opengles, metal, software). |
| --render-fit=<mode> | configure how rendering fits the window (letterbox, stretched, unscaled). default is letterbox unless --flex-display is used. |
| --window-borderless | disable window decorations (display a borderless window). |
| --window-title=<text> | set a custom window title. |
| --window-x=<value>, --window-y=<value> | set the initial window position. default is auto. |
| --window-width=<value>, --window-height=<value> | set the initial window dimensions. default is 0 (automatic). |

### video & codecs

| Flag | Description |
|---|---|
| --angle=<degrees> | rotate the video content by a custom angle, in degrees (clockwise). |
| -b, --video-bit-rate=<value> | encode the video at the given bit rate (e.g., 8m for 8000000 bits/s). default is 8m. |
| --capture-orientation=<value> | set the capture video orientation (0, 90, 180, 270, and flips). prefix with @ to lock to natural or initial orientation. |
| --ignore-video-encoder-constraints | bypass reported video encoder size and alignment limits if the device reports incorrect capabilities. |
| --list-encoders | list video and audio encoders available on the device. |
| -m, --max-size=<value> | limit both width and height of the video, preserving aspect ratio. default is 0 (unlimited). |
| --max-fps=<value> | limit the frame rate of screen capture. |
| --min-size-alignment=<alignment> | configure the minimum video size alignment (power-of-2 values: 1, 2, 4, 8, 16). default is 1. |
| --no-downsize-on-error | disable automatic retry with a lower definition on mediacodec errors. |
| --no-mipmaps | disable mipmap generation used for downscaling quality in opengl. |
| --no-video | disable video forwarding entirely. |
| --no-video-playback | disable video playback on the computer. |
| -n, --no-playback | disable both video and audio playback on the computer. |
| --v4l2-sink=<dev> | output to v4l2loopback device (linux only). |
| --v4l2-buffer=<ms> | add a buffering delay before pushing v4l2 frames (linux only). |
| --video-buffer=<ms> | add a buffering delay before displaying video frames to compensate for jitter. default is 0. |
| --video-codec=<name> | select a video codec (h264, h265, av1, vp8, vp9). default is h264. |
| --video-codec-options=<key[:type]=value[,...]> | set a list of options for the device video encoder. |
| --video-encoder=<name> | use a specific mediacodec video encoder. |
| --video-source=<source> | select the video source (display or camera). default is display. |

### audio settings

| Flag | Description |
|---|---|
| --audio-bit-rate=<value> | encode audio at the given bit rate. default is 128k. |
| --audio-buffer=<ms> | configure the audio buffering delay. default is 50ms. |
| --audio-codec=<name> | select an audio codec (opus, aac, flac, raw). default is opus. |
| --audio-codec-options=<key[:type]=value[,...]> | set a list of options for the device audio encoder. |
| --audio-dup | duplicate audio (capture and keep playing on the device). only available with --audio-source=playback. |
| --audio-encoder=<name> | use a specific mediacodec audio encoder. |
| --audio-source=<source> | select the audio input channel (output, playback, mic, mic-unprocessed, mic-camcorder, mic-voice-recognition, mic-voice-communication, voice-call, voice-call-uplink, voice-call-downlink, voice-performance). default is output. |
| --audio-output-buffer=<ms> | configure the size of the sdl audio output buffer. default is 10ms. |
| --no-audio | disable audio forwarding. |
| --no-audio-playback | disable audio playback on the computer. |
| --require-audio | force scrcpy to fail if audio is enabled but does not work. |

### camera controls

| Flag | Description |
|---|---|
| --camera-ar=<ar> | select the camera size by its aspect ratio (sensor, <num>:<den>, or <value>). |
| --camera-facing=<facing> | select device camera by facing direction (front, back, external). |
| --camera-fps=<value> | specify the camera capture frame rate. |
| --camera-high-speed | enable high-speed camera capture mode. |
| --camera-id=<id> | specify the device camera id to mirror. |
| --camera-size=<width>x<height> | specify an explicit camera capture size. |
| --camera-torch | turn on the camera torch immediately upon startup. |
| --camera-zoom=<zoom> | specify the initial camera zoom level. |
| --list-cameras | list all accessible device cameras and configurations. |
| --list-camera-sizes | list the valid camera capture sizes. |

## input & device control

| Flag | Description |
|---|---|
| -g, --gamepad=<mode> | select how to send gamepad inputs (disabled, uhid, aoa). |
| -k, --keyboard=<mode> | select how to send keyboard inputs (disabled, sdk, uhid, aoa). |
| -m, --mouse=<mode> | select how to send mouse inputs (disabled, sdk, uhid, aoa). |
| --mouse-bind=<xxxx[:xxxx]> | configure bindings of secondary clicks (right, middle, 4th, 5th). |
| -n, --no-control | disable all device control (run in read-only/view-only mode). |
| --keep-active | periodically signal user activity to prevent the device from sleeping. |
| -w, --stay-awake | keep the device awake while scrcpy is running and plugged in. |
| --screen-off-timeout=<seconds> | set the screen off timeout while scrcpy is running. |
| --power-off-on-close | turn the device screen off when closing scrcpy. |
| -s, --turn-screen-off | turn the device screen off immediately upon connection. |
| --no-power-on | do not power on the device on start. |
| --legacy-paste | inject computer clipboard text as a sequence of key events on ctrl+v. |
| --no-clipboard-autosync | disable automatic synchronization of clipboard data. |
| --no-key-repeat | do not forward repeated key events when a key is held down. |
| --no-mouse-hover | do not forward mouse hover events (motion without clicks). |
| --otg | run in otg mode to simulate physical keyboard and mouse via usb, without adb or mirroring. |
| --prefer-text | inject alpha characters and space as text events instead of key events. |
| --raw-key-events | inject key events for all input keys, ignoring text events. |
| --shortcut-mod=<key> | specify the modifiers to use for scrcpy shortcuts (e.g., lctrl, lalt, lsuper). default is lalt,lsuper. |
| -t, --show-touches | enable "show touches" on start (physical touches only). |

### app launching & recording

| Flag | Description |
|---|---|
| --list-apps | list applications installed on the target device. |
| --list-displays | list device displays. |
| --start-app=<name> | start an android app by its package name upon connection. use ? for partial matches and + to force-stop before starting. |
| -r, --record=<file.mp4> | record screen to a file. |
| --record-format=<format> | force recording format (mp4, mkv, m4a, mka, opus, aac, flac, wav). |
| --record-orientation=<value> | set the record orientation (0, 90, 180, 270). default is 0. |
| --time-limit=<seconds> | set the maximum mirroring time, in seconds. |

### connection & system options

| Flag | Description |
|---|---|
| -d, --select-usb | use usb device if multiple devices are connected. |
| -e, --select-tcpip | use tcp/ip device if multiple devices are connected. |
| -s, --serial=<serial> | connect to a specific device by its serial number. |
| --tcpip[=[+]ip[:port]] | configure and connect the device over tcp/ip. |
| --force-adb-forward | do not attempt to use "adb reverse" to connect to the device. |
| --kill-adb-on-close | kill adb when scrcpy terminates. |
| --no-cleanup | disable restoring the device state (touches, stay awake, power mode) on exit. |
| --no-terminal-title | disable terminal title updates. |
| -p, --port=<port[:port]> | set the tcp port (range) used by the client to listen. default is 27183:27199. |
| --pause-on-exit[=mode] | configure terminal pause on exit (true, false, if-error) to read error messages. |
| --push-target=<path> | set the target directory for pushing files by drag & drop. default is /sdcard/download/. |
| --tunnel-host=<ip>, --tunnel-port=<port> | set the ip/port of the adb tunnel to reach the scrcpy server. automatically enables --force-adb-forward. |
| -v, --version | print the version of scrcpy. |
| -v, --verbosity=<value> | set the log level (verbose, debug, info, warn, error). default is info. |
| --print-fps | start fps counter to print framerate logs to the console. |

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