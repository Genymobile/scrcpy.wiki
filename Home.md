
Welcome to the scrcpy wiki!
## Subpages
- [Fail safe connection over Wifi ("scrcpy-wifi-safe") on Github](https://github.com/silidev/scrcpy-wifi-safe)
- [Autostart scrcpy on USB connection with console output with pwsh7 script](https://github.com/silidev/AutoADB-plus)
## Translations
### README
The [README] is available in the following languages:
[README]: https://github.com/Genymobile/scrcpy/blob/master/README.md
- [Deutsch (German, `de`) - v1.22](README.de)
- [Indonesian (Indonesia, `id`) - v1.16](README.id)
- [Italiano (Italiano, `it`) - v1.23](README.it)
- [日本語 (Japanese, `jp`) - v1.19](README.jp)
- [한국어 (Korean, `ko`) - v1.11](README.ko)
- [Português Brasileiro (Brazilian Portuguese, `pt-BR`) - v1.24](README.pt-br)
- [Español (Spanish, `sp`) - v1.21](README.sp)
- [Turkish (Turkish, `tr`) - v1.18](README.tr)
- [简体中文 (Simplified Chinese, `zh-CN`) - v3.1](https://github.com/Genymobile/scrcpy/wiki/README.zh%E2%80%90CN)
- [繁體中文 (Traditional Chinese, `zh-Hant`) - v1.15](README.zh-Hant)

### FAQ
The [FAQ] is available in the following languages:

 - [Italiano (Italiano, `it`) - v1.19](FAQ.it)
 - [한국어 (Korean, `ko`) - v1.11](FAQ.ko)
 - [简体中文 (Simplified Chinese, `zh-CN`) - v3.1](https://github.com/Genymobile/scrcpy/wiki/FAQ.zh%E2%80%90CN)
 - [Português Brasileiro (Brazilian Portuguese, `pt-BR`) - v1.24](FAQ.pt-br.md)

## tips

1.  keep adding and expanding the tips/tricks. so that one can find it out here easily, instead of finding about it later after racking their brains with the docs. ( which most people don't read ) 
2.  scrcpy command line flags are case sensitive !
2. scrcpy has some cool keyboard shortcuts. some are : 
    - press alt+O to turn display backlight off for your phone. to avoid burning your oled/amoled panel when using with -W or --stay-awake flag
3.  useful flags for beginners. ( the flags list is too long )  
  `--max-fps=30 --no-audio --no-video --keep-active -S -w --start-app=com.android.vending -M -K --otg`  
  lookup each in the [docs](https://github.com/Genymobile/scrcpy/tree/master/doc). or `scrcpy -h`
4.  launch apps in a flexible window. giving a native feeling.  
    - run `start "" scrcpy --new-display --keep-active --flex-display --start-app=com.android.vending`   
    - you can have custom resolutions/density `--new-display=1024x768/160`  
      - a common mistake is to write 1024*768 , instead  of 1024x768
    - workaround for white blank screen ( happens when no app is launched on external display : 
      - https://github.com/tytydraco/ExtLaunch/releases  
      - also yet to be tested : https://f-droid.org/en/packages/com.katsuyamaki.DroidOSFOSSLauncher/
6.  using scrcpy over wifi/hotspot ( very useful for android tv as well )
    1.  activate adb over tcp/ip
        1.  `$ adb tcpip 5555` skip this for android 7/8 tvs (enabled by default).
        2.  ALT : needs root https://github.com/RikkaApps/WADB.  
        3.  ALT : if you have shizuku ( or root )  already running on android. you can run this command to activate adb tcpip mode  : `setprop service.adb.tcp.port 5555 && stop adbd && start adbd`
        4.  BEST ALT : needs shizuku. https://github.com/retransmit/DevSwitch ( right now it cant do adb tcpip toggle, maybe this feature will be added soon ) 
    3.  get your ip address `$ adb shell ip route`. example output: "blah blah blah ... src 10.144.13.148". unplug phone. ( hotspot users. on windows run `ipconfig`. your phone ip is the default gateway ipv4. on linux its `ifconfig` )
    4.  connect adb wirelessly `$ adb connect <your_android_ip>:5555`
    5.  run `$ scrcpy`
    6.  if you know your ip and adb over tcp/ip is active, run in one command: `$ scrcpy --tcpip=<your_android_ip>:5555`
7. use scrcpy in control only mode : `scrcpy --no-audio --no-video` ( you also wanna look at different mouse/keyboard modes in the docs ) 
8. Android to android Scrcpy App. 
    -  super useful if your miracast is janky ( most people report that miracast is just janky, frame drops, stutters, disconnects. when using over long sessions ) 
    -  https://github.com/zwc456baby/ScrcpyForAndroid/ . tested and working 👍  
    -  https://f-droid.org/packages/invalid.lena.scrcpy/. didnt test this one yet      
9. Enable e. g. `Caps Lock + Tab` for app switching in `scrcpy`  
   NOTE : Someone Please Refine This ( i cant seem to follow this tip, i dont see configure key mappings setting , maybe this appears only when a certain keyboard mode is used in scrcpy )
    1. **Open Gboard Settings:** Android OS. Go to **Settings** > **System** > **Physical keyboard** on Android.
    2. **Configure Key Mappings:** Gboard. Tap **Customize keys** and select **Caps Lock**.
    3. **Assign Command Function:** Key Remap. Change the key mapping for Caps Lock to **Cmd**.