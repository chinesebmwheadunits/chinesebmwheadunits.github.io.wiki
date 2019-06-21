The Chinese software on these units has some serious flaws. Good news is that with every released unit, the quality seems to be improving. Bad news is that after sales support is pretty non-existent and most users will never receive updates from their sellers. However there are some things you can improve yourself:

* The android part is usually upgradable and generic for all units as long as you stay on the same API level e.g. Android Release. So you can update any 7.1 unit with a newer 7.1 image, any 8.0 unit with a newer 8.0 image and so on.
* The 7.1 and 8.0 units are rootable.
* The MCU is upgradable but device specific. Read about it below.
* The EventCenter APK that runs on these units can be patched to alter some functionality of the ROM and carkit, most notable to disable the task killer and remove the telephone mute - left speaker functionality while navigating.

## Android

### Becoming root.

To become root on android 7.1, installing SuperSU is you best bet. Other root methods are known to brick the unit and you will not be able to boot into recovery, since none of the normal hardware buttons (like power or volume) are available on these machines. There are published [root methods](rooting) for Android 7.1 and Android 8 available.

### Recovery of a bricked unit (Android brick).

Congratulations! You have bricked your Android part of the head unit. Symptoms are boot loops, hanging at the BMW logo or no screen at all. What will work is things controlled by the MCU, like the reverse screen. Luckily you can unbrick your unit by using an OTG cable, a soldering iron and some software tools. Go ahead and perform your [recovery](recovery).

### Native apps

In this wiki we refer to all the apps that come with the unit and control unit specific things as "Native Apps". Those are mostly just front-end interfaces to MCU applications, they are android applications that have the sole purpose of displaying what the MCU is doing and controlling some of it, the actual logic processing of those operations is handled by the MCU.

Some of the MCU operations do not require user input at the interface. for example, when you put your car in reverse, the MCU detects that through the canbus input and "tells" the TW8836 chip to display the rearview camera; also it tells the sound processor to mute the volume from all other possible audio sources if set to do so. This proces does not involve Android at all, even the setting to mute sounds is in the MCU memory. This setting is user defined, and as such it needs a way for the user to turn it ON or OFF. This brings another "native" layer to android: some of the settings in the familiar "Settings" application of android are comparable to the "native Apps" in that they display in Android as any of the usual applications, but they are really a front end to settings that get set and reside in the MCU. This also includes some sound settings, Steering wheel controls, radio and tv settings and more.

Other MCU operations such as switching to the native interface or displaying the dashboard app do require user input and require the ability to display status to the user. Hence the need for "Native Apps". Many have complained that those apps could be better and often we can see the question on both forums "Can we replace the music app with a better one?". While this is probably possible you could lose functionality that is embedded in these apps, e.g. the ability to receive hardware button events from the I-Drive controller to skip tracks.

Forum member donaldta on XDA-developers summed it up the best in this post saying:

"Let me give you analogy though to explain how they work. The comparison would be like a television remote control and a television. In this case, the Android APK is the remote control and the MPU is television. When you press a button on the remote it triggers a function on the television. The remote control does not actually participate in processing for the function, it merely triggers it. Additionally, just because you like the look and feel of a particular remote control, doesn't mean that you can use it with a different television."

We are making progress with reverse engineering the MCU and understanding the commands issued by these applications. This might open up avenues to improve their functionality or add this to other applications.

## MCU

There are multiple variants of the MCU firmware around for different versions of the Hardware board. To identify your version have a look at the settings -> settings info page:

![MCU version](https://raw.githubusercontent.com/chinesebmwheadunits/chinesebmwheadunits.github.io/master/images/mcuversion.jpg)

The version string for the mcu consists of several parts. For the image above these parts are:

* **415144** This is a head unit model code. It's an hexadecimal representation of the first three bytes of a 10 byte model code that is stored at the end of a firmware file (and in flash memory). If this model code does not match with your unit you will not be able to flash the MCU. The head unit will silently fail and hang at "Ready to upgrade, please wait...".
* **bLZH** This is probably the [manufacturer code](Hardware#mainboard-variants). The b is unknown but always the same (bmw?), LZH and GS are two manufacturers of the unit.
* **CCC** This is the [I-drive navigation variant](Hardware#mainboard-variants) of the car. BMW has gone through multiple generations of the I-drive/navigation combo. **It is possible to cross flash CCC / CIC / NBT firmwares but this will stop the unit from functioning correctly!** Verify whether you have an CCC / CIC / NBT firmware.
* **HW8** Hardware revision of the board. Verify that it matches.
* **180921** Firmware revision date in format YYMMDD. You can crossflash different versions but ideally you get the latest. This is the only part of the firmware string that is not relevant for flashing.

Firmwares are available from 

https://github.com/chinesebmwheadunits/mcu. There are patched versions that disable the auto dimming feature. If you have a version of a firmware that is not listed, but where you have the mcuupdate.bin file, please create an issue in the repository so we can list it and patch it to disable the auto dimming feature.

### Updating the firmware

The procedure for updating the firmware is listed below:

1. Format an USB drive (or SD card) as FAT32 with an MBR (not GUID!) partition table.
2. Place the mcuupdate.bin file in the root of the drive or SD card.
3. Navigate to settings -> system info on the unit.
4. Press the Firmware Upgrade button. Click on the check mark to apply the firmware update.
5. Wait for the firmware update to complete. It should count from 0 to 100%. It will automatically reboot the unit after the update is complete.
