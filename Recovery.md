You will need the following tools to unbrick your device:

* A soldering iron with a fine tip.
* Some desoldering lint
* tweezers
* Philips screw driver.
* A steady hand.
* Correct px3.img file for Android 7.1. Correct px6.zip for PX6 Android 8.0
* An USB A-A (OTG) cable.

## Android 7.1

Perform the following steps to unbrick your device.

1. Remove the Philips screws and the cover of the unit.
2. Locate the Android daugtherboard that sits on top of the MCU baseboard.
3. Locate the pins that read OTG and the pins next to it.
4. Remove the SMD 10ohm OTG resistor.
5. Bridge the pins new to the 10ohm OTG resistor. This is the volume up key. 

![The OTG and Volume pins](https://raw.githubusercontent.com/chinesebmwheadunits/chinesebmwheadunits.github.io/master/images/otg-pins.jpg)

6. Power up the unit. It will reboot in MASK mode. The screen will stay on "No Signal" during the flash process.
7. Hook up the unit to the PC.
8. Started [RKBATCH](https://www.rockchip.nl/downloads/) tool. Select the px3.img file.
9. Select the unit number and press upgrade. After succesful completion:

![The RKBATCH tool flashing](https://raw.githubusercontent.com/chinesebmwheadunits/chinesebmwheadunits.github.io/master/images/batchtool.jpg)

10. Removed the bridge over the volume pins.
11. Install back the 10ohm resistor.
12. Power the system back on: It should boot into Android straight away.

## Android 8.0

1. Remove the Philips screws and the cover of the unit.
2. Locate the Android daugtherboard that sits on top of the MCU baseboard.
3. Remove the aluminium bracket. The resistor is hidden beneath it.
3. Locate the pins that read OTG and the pins next to it.
4. Remove the SMD 10ohm OTG resistor.
5. Hook up the unit to the PC with the USB cable.

Run the following commands from the platform-tools folder of the [Android SDK](https://developer.android.com/studio) (you need the command line tools only).

```
adb usb
adb devices (only to verify the connection)
adb root
adb reboot sideload
adb devices (only to verify that the device is in sideload mode)
adb sideload px6.zip
adb reboot
```

## Formatting your /data partition.

It might be that your /data partition got to a point that your unit does not function correctly anymore. It can be wiped and formatted during a system update / restore by renaming the android update file that is placed on the USB drive:

* For Android 7.1: rename from px3.img to px3_reset.img
* For Android 8+: rename from px6.zip to px6_format.zip

It will wipe your data partition and you start with a fresh android.