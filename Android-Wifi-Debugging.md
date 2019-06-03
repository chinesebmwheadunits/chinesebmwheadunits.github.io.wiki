Attaching a USB cable for debugging purposes might not always be easy when the unit is installed in the car. Luckily Android provides tools to connect [ADB](https://developer.android.com/studio/command-line/adb) over wifi. To connect the debugger through wifi perform the following steps:

* Install Terminal Emulator in Head Unit (https://play.google.com/store/apps/details?id=jackpal.androidterm&hl=en)
* Open Terminal Emulator and write following commands:

```setprop service.adb.tcp.port 5555
ifconfig wlan0
```
  This last command will show you the hu ip, remember it
* Enable USB debugging in developer options in HU, if its enabled, disable and enable again.
* Now in the pc you need ADB, and run following commands (substitute 1.2.3.4 by the ip you found out earlier in terminal)

```
adb connect 1.2.3.4:5555
```
Congratulations, the Android Debug Bridge should be connected.