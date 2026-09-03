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
    - who needs audio and video anyways ?  
        - [who needs alarm anyway  ? ](https://youtu.be/4YB-Lix9oN4)  
        - [who needs radio anyways ? ](https://youtu.be/Ud3psboXIoo?t=5) 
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


<table>
  <thead>
    <tr>
      <th>Flag</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan="2" align="center"><strong>Display & Window Management</strong></th>
    </tr>
    <tr>
      <td>`--always-on-top`</td>
      <td>Make scrcpy window always on top (above other windows).</td>
    </tr>
    <tr>
      <td>`--background-color=<hexcolor>`</td>
      <td>Set the background color, encoded as hexadecimal color code (e.g., #222 or 234567). Default is dark gray.</td>
    </tr>
    <tr>
      <td>`--crop=<width:height:x:y>`</td>
      <td>Crop the device screen on the server based on the device's natural orientation.</td>
    </tr>
    <tr>
      <td>`--disable-screensaver`</td>
      <td>Disable the computer's screensaver while scrcpy is running.</td>
    </tr>
    <tr>
      <td>`--display-id=<id>`</td>
      <td>Specify the device display ID to mirror. Default is 0.</td>
    </tr>
    <tr>
      <td>`--display-ime-policy=<value>`</td>
      <td>Set the policy for the IME (Input Method Editor). Options: local, fallback, hide.</td>
    </tr>
    <tr>
      <td>`--display-orientation=<value>`</td>
      <td>Set the initial display orientation. Options: 0, 90, 180, 270, flip0, flip90, flip180, flip270. Default is 0.</td>
    </tr>
    <tr>
      <td>`-f`, `--fullscreen`</td>
      <td>Start in fullscreen.</td>
    </tr>
    <tr>
      <td>`-x`, `--flex-display`</td>
      <td>Continuously resize the virtual display to match the client window.</td>
    </tr>
    <tr>
      <td>`--new-display[=<width>x<height>[/<dpi>]]`</td>
      <td>Create a new virtual display with the specified resolution and density. If omitted, defaults to main display dimensions.</td>
    </tr>
    <tr>
      <td>`--no-vd-destroy-content`</td>
      <td>Prevent running apps from closing when a virtual display is removed; apps are migrated back to the main display.</td>
    </tr>
    <tr>
      <td>`--no-vd-system-decorations`</td>
      <td>Disable virtual display system decorations flag.</td>
    </tr>
    <tr>
      <td>`--no-window`</td>
      <td>Disable scrcpy window entirely. Implies `--no-video-playback`.</td>
    </tr>
    <tr>
      <td>`--no-window-aspect-ratio-lock`</td>
      <td>Disable window aspect ratio lock, allowing free resizing with borders.</td>
    </tr>
    <tr>
      <td>`--render-driver=<name>`</td>
      <td>Request SDL to use a specific render driver (direct3d, opengl, opengles2, opengles, metal, software).</td>
    </tr>
    <tr>
      <td>`--render-fit=<mode>`</td>
      <td>Configure how rendering fits the window (letterbox, stretched, unscaled). Default is letterbox unless `--flex-display` is used.</td>
    </tr>
    <tr>
      <td>`--window-borderless`</td>
      <td>Disable window decorations (display a borderless window).</td>
    </tr>
    <tr>
      <td>`--window-title=<text>`</td>
      <td>Set a custom window title.</td>
    </tr>
    <tr>
      <td>`--window-x=<value>`, `--window-y=<value>`</td>
      <td>Set the initial window position. Default is auto.</td>
    </tr>
    <tr>
      <td>`--window-width=<value>`, `--window-height=<value>`</td>
      <td>Set the initial window dimensions. Default is 0 (automatic).</td>
    </tr>
    <tr>
      <th colspan="2" align="center"><strong>Video & Codecs</strong></th>
    </tr>
    <tr>
      <td>`--angle=<degrees>`</td>
      <td>Rotate the video content by a custom angle, in degrees (clockwise).</td>
    </tr>
    <tr>
      <td>`-b`, `--video-bit-rate=<value>`</td>
      <td>Encode the video at the given bit rate (e.g., 8M for 8000000 bits/s). Default is 8M.</td>
    </tr>
    <tr>
      <td>`--capture-orientation=<value>`</td>
      <td>Set the capture video orientation (0, 90, 180, 270, and flips). Prefix with @ to lock to natural or initial orientation.</td>
    </tr>
    <tr>
      <td>`--ignore-video-encoder-constraints`</td>
      <td>Bypass reported video encoder size and alignment limits if the device reports incorrect capabilities.</td>
    </tr>
    <tr>
      <td>`--list-encoders`</td>
      <td>List video and audio encoders available on the device.</td>
    </tr>
    <tr>
      <td>`-m`, `--max-size=<value>`</td>
      <td>Limit both width and height of the video, preserving aspect ratio. Default is 0 (unlimited).</td>
    </tr>
    <tr>
      <td>`--max-fps=<value>`</td>
      <td>Limit the frame rate of screen capture.</td>
    </tr>
    <tr>
      <td>`--min-size-alignment=<alignment>`</td>
      <td>Configure the minimum video size alignment (power-of-2 values: 1, 2, 4, 8, 16). Default is 1.</td>
    </tr>
    <tr>
      <td>`--no-downsize-on-error`</td>
      <td>Disable automatic retry with a lower definition on MediaCodec errors.</td>
    </tr>
    <tr>
      <td>`--no-mipmaps`</td>
      <td>Disable mipmap generation used for downscaling quality in OpenGL.</td>
    </tr>
    <tr>
      <td>`--no-video`</td>
      <td>Disable video forwarding entirely.</td>
    </tr>
    <tr>
      <td>`--no-video-playback`</td>
      <td>Disable video playback on the computer.</td>
    </tr>
    <tr>
      <td>`-N`, `--no-playback`</td>
      <td>Disable both video and audio playback on the computer.</td>
    </tr>
    <tr>
      <td>`--v4l2-sink=<dev>`</td>
      <td>Output to v4l2loopback device (Linux only).</td>
    </tr>
    <tr>
      <td>`--v4l2-buffer=<ms>`</td>
      <td>Add a buffering delay before pushing V4L2 frames (Linux only).</td>
    </tr>
    <tr>
      <td>`--video-buffer=<ms>`</td>
      <td>Add a buffering delay before displaying video frames to compensate for jitter. Default is 0.</td>
    </tr>
    <tr>
      <td>`--video-codec=<name>`</td>
      <td>Select a video codec (h264, h265, av1, vp8, vp9). Default is h264.</td>
    </tr>
    <tr>
      <td>`--video-codec-options=<key[:type]=value[,...]>`</td>
      <td>Set a list of options for the device video encoder.</td>
    </tr>
    <tr>
      <td>`--video-encoder=<name>`</td>
      <td>Use a specific MediaCodec video encoder.</td>
    </tr>
    <tr>
      <td>`--video-source=<source>`</td>
      <td>Select the video source (display or camera). Default is display.</td>
    </tr>
    <tr>
      <th colspan="2" align="center"><strong>Audio Settings</strong></th>
    </tr>
    <tr>
      <td>`--audio-bit-rate=<value>`</td>
      <td>Encode audio at the given bit rate. Default is 128K.</td>
    </tr>
    <tr>
      <td>`--audio-buffer=<ms>`</td>
      <td>Configure the audio buffering delay. Default is 50ms.</td>
    </tr>
    <tr>
      <td>`--audio-codec=<name>`</td>
      <td>Select an audio codec (opus, aac, flac, raw). Default is opus.</td>
    </tr>
    <tr>
      <td>`--audio-codec-options=<key[:type]=value[,...]>`</td>
      <td>Set a list of options for the device audio encoder.</td>
    </tr>
    <tr>
      <td>`--audio-dup`</td>
      <td>Duplicate audio (capture and keep playing on the device). Only available with `--audio-source=playback`.</td>
    </tr>
    <tr>
      <td>`--audio-encoder=<name>`</td>
      <td>Use a specific MediaCodec audio encoder.</td>
    </tr>
    <tr>
      <td>`--audio-source=<source>`</td>
      <td>Select the audio input channel (output, playback, mic, mic-unprocessed, mic-camcorder, mic-voice-recognition, mic-voice-communication, voice-call, voice-call-uplink, voice-call-downlink, voice-performance). Default is output.</td>
    </tr>
    <tr>
      <td>`--audio-output-buffer=<ms>`</td>
      <td>Configure the size of the SDL audio output buffer. Default is 10ms.</td>
    </tr>
    <tr>
      <td>`--no-audio`</td>
      <td>Disable audio forwarding.</td>
    </tr>
    <tr>
      <td>`--no-audio-playback`</td>
      <td>Disable audio playback on the computer.</td>
    </tr>
    <tr>
      <td>`--require-audio`</td>
      <td>Force scrcpy to fail if audio is enabled but does not work.</td>
    </tr>
    <tr>
      <th colspan="2" align="center"><strong>Camera Controls</strong></th>
    </tr>
    <tr>
      <td>`--camera-ar=<ar>`</td>
      <td>Select the camera size by its aspect ratio (sensor, `<num>:<den>`, or `<value>`).</td>
    </tr>
    <tr>
      <td>`--camera-facing=<facing>`</td>
      <td>Select device camera by facing direction (front, back, external).</td>
    </tr>
    <tr>
      <td>`--camera-fps=<value>`</td>
      <td>Specify the camera capture frame rate.</td>
    </tr>
    <tr>
      <td>`--camera-high-speed`</td>
      <td>Enable high-speed camera capture mode.</td>
    </tr>
    <tr>
      <td>`--camera-id=<id>`</td>
      <td>Specify the device camera ID to mirror.</td>
    </tr>
    <tr>
      <td>`--camera-size=<width>x<height>`</td>
      <td>Specify an explicit camera capture size.</td>
    </tr>
    <tr>
      <td>`--camera-torch`</td>
      <td>Turn on the camera torch immediately upon startup.</td>
    </tr>
    <tr>
      <td>`--camera-zoom=<zoom>`</td>
      <td>Specify the initial camera zoom level.</td>
    </tr>
    <tr>
      <td>`--list-cameras`</td>
      <td>List all accessible device cameras and configurations.</td>
    </tr>
    <tr>
      <td>`--list-camera-sizes`</td>
      <td>List the valid camera capture sizes.</td>
    </tr>
    <tr>
      <th colspan="2" align="center"><strong>Input & Device Control</strong></th>
    </tr>
    <tr>
      <td>`-G`, `--gamepad=<mode>`</td>
      <td>Select how to send gamepad inputs (disabled, uhid, aoa). *Note: `-G` is an alias for `--gamepad=uhid` (or aoa if OTG).*</td>
    </tr>
    <tr>
      <td>`-K`, `--keyboard=<mode>`</td>
      <td>Select how to send keyboard inputs (disabled, sdk, uhid, aoa). *Note: `-K` is an alias for `--keyboard=uhid` (or aoa).*</td>
    </tr>
    <tr>
      <td>`-M`, `--mouse=<mode>`</td>
      <td>Select how to send mouse inputs (disabled, sdk, uhid, aoa). *Note: `-M` is an alias for `--mouse=uhid` (or aoa).*</td>
    </tr>
    <tr>
      <td>`--mouse-bind=<xxxx[:xxxx]>`</td>
      <td>Configure bindings of secondary clicks (right, middle, 4th, 5th).</td>
    </tr>
    <tr>
      <td>`-n`, `--no-control`</td>
      <td>Disable all device control (run in read-only/view-only mode).</td>
    </tr>
    <tr>
      <td>`--keep-active`</td>
      <td>Periodically signal user activity to prevent the device from sleeping.</td>
    </tr>
    <tr>
      <td>`-w`, `--stay-awake`</td>
      <td>Keep the device awake while scrcpy is running and plugged in.</td>
    </tr>
    <tr>
      <td>`--screen-off-timeout=<seconds>`</td>
      <td>Set the screen off timeout while scrcpy is running.</td>
    </tr>
    <tr>
      <td>`--power-off-on-close`</td>
      <td>Turn the device screen off when closing scrcpy.</td>
    </tr>
    <tr>
      <td>`-S`, `--turn-screen-off`</td>
      <td>Turn the device screen off immediately upon connection.</td>
    </tr>
    <tr>
      <td>`--no-power-on`</td>
      <td>Do not power on the device on start.</td>
    </tr>
    <tr>
      <td>`--legacy-paste`</td>
      <td>Inject computer clipboard text as a sequence of key events on Ctrl+V.</td>
    </tr>
    <tr>
      <td>`--no-clipboard-autosync`</td>
      <td>Disable automatic synchronization of clipboard data.</td>
    </tr>
    <tr>
      <td>`--no-key-repeat`</td>
      <td>Do not forward repeated key events when a key is held down.</td>
    </tr>
    <tr>
      <td>`--no-mouse-hover`</td>
      <td>Do not forward mouse hover events (motion without clicks).</td>
    </tr>
    <tr>
      <td>`--otg`</td>
      <td>Run in OTG mode to simulate physical keyboard and mouse via USB, without adb or mirroring.</td>
    </tr>
    <tr>
      <td>`--prefer-text`</td>
      <td>Inject alpha characters and space as text events instead of key events.</td>
    </tr>
    <tr>
      <td>`--raw-key-events`</td>
      <td>Inject key events for all input keys, ignoring text events.</td>
    </tr>
    <tr>
      <td>`--shortcut-mod=<key>`</td>
      <td>Specify the modifiers to use for scrcpy shortcuts (e.g., lctrl, lalt, lsuper). Default is lalt,lsuper.</td>
    </tr>
    <tr>
      <td>`-t`, `--show-touches`</td>
      <td>Enable "show touches" on start (physical touches only).</td>
    </tr>
    <tr>
      <th colspan="2" align="center"><strong>App Launching & Recording</strong></th>
    </tr>
    <tr>
      <td>`--list-apps`</td>
      <td>List applications installed on the target device.</td>
    </tr>
    <tr>
      <td>`--list-displays`</td>
      <td>List device displays.</td>
    </tr>
    <tr>
      <td>`--start-app=<name>`</td>
      <td>Start an Android app by its package name upon connection. Use `?` for partial matches and `+` to force-stop before starting.</td>
    </tr>
    <tr>
      <td>`-r`, `--record=<file.mp4>`</td>
      <td>Record screen to a file.</td>
    </tr>
    <tr>
      <td>`--record-format=<format>`</td>
      <td>Force recording format (mp4, mkv, m4a, mka, opus, aac, flac, wav).</td>
    </tr>
    <tr>
      <td>`--record-orientation=<value>`</td>
      <td>Set the record orientation (0, 90, 180, 270). Default is 0.</td>
    </tr>
    <tr>
      <td>`--time-limit=<seconds>`</td>
      <td>Set the maximum mirroring time, in seconds.</td>
    </tr>
    <tr>
      <th colspan="2" align="center"><strong>Connection & System Options</strong></th>
    </tr>
    <tr>
      <td>`-d`, `--select-usb`</td>
      <td>Use USB device if multiple devices are connected.</td>
    </tr>
    <tr>
      <td>`-e`, `--select-tcpip`</td>
      <td>Use TCP/IP device if multiple devices are connected.</td>
    </tr>
    <tr>
      <td>`-s`, `--serial=<serial>`</td>
      <td>Connect to a specific device by its serial number.</td>
    </tr>
    <tr>
      <td>`--tcpip[=[+]ip[:port]]`</td>
      <td>Configure and connect the device over TCP/IP.</td>
    </tr>
    <tr>
      <td>`--force-adb-forward`</td>
      <td>Do not attempt to use "adb reverse" to connect to the device.</td>
    </tr>
    <tr>
      <td>`--kill-adb-on-close`</td>
      <td>Kill adb when scrcpy terminates.</td>
    </tr>
    <tr>
      <td>`--no-cleanup`</td>
      <td>Disable restoring the device state (touches, stay awake, power mode) on exit.</td>
    </tr>
    <tr>
      <td>`--no-terminal-title`</td>
      <td>Disable terminal title updates.</td>
    </tr>
    <tr>
      <td>`-p`, `--port=<port[:port]>`</td>
      <td>Set the TCP port (range) used by the client to listen. Default is 27183:27199.</td>
    </tr>
    <tr>
      <td>`--pause-on-exit[=mode]`</td>
      <td>Configure terminal pause on exit (true, false, if-error) to read error messages.</td>
    </tr>
    <tr>
      <td>`--push-target=<path>`</td>
      <td>Set the target directory for pushing files by drag & drop. Default is `/sdcard/Download/`.</td>
    </tr>
    <tr>
      <td>`--tunnel-host=<ip>`, `--tunnel-port=<port>`</td>
      <td>Set the IP/port of the adb tunnel to reach the scrcpy server. Automatically enables `--force-adb-forward`.</td>
    </tr>
    <tr>
      <td>`-v`, `--version`</td>
      <td>Print the version of scrcpy.</td>
    </tr>
    <tr>
      <td>`-V`, `--verbosity=<value>`</td>
      <td>Set the log level (verbose, debug, info, warn, error). Default is info.</td>
    </tr>
    <tr>
      <td>`--print-fps`</td>
      <td>Start FPS counter to print framerate logs to the console.</td>
    </tr>
  </tbody>
</table>

# environment variables

environment variables:

| Variable | Description |
|---|---|
| adb | path to custom adb executable. |
| android_serial | device serial to use if no selector is specified. |
| scrcpy_icon_dir | path to the icon directory. |
| scrcpy_server_path | path to the server binary. |

# exit status

| Status | Description |
|---|---|
| 0 | normal program termination |
| 1 | start failure |
| 2 | device disconnected while running |