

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