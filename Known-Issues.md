There are many known issues with these units and some of them have been either mitigated or resolved. This page tries to list as many of them as possible with solutions if there are any.

## When I switch to my original car interface the display is distorted or the unit displays "No Signal".
Either you don't have the original LVD cable connected to the back of the unit or you don't have the right car type selected in the settings menu.
To change the car type in the settings menu:

* Go to factory setup (code is probably either 1314 or 2018).
* Change your car type. When your Car is not listed, choose something that is closest to your system. Try multiple if you have to.

## When I select reverse, the sound stops playing.
This is a feature that can be disabled from the factory setup:

* Go to factory setup (code is probably either 1314 or 2018).
* Change the BackcarSnd option.

## My GPS is slow to start or it loses fix in tunnels.

There is an app for that. Credits to pipould for a solution:

* I switched the GPS input to the original BMW one, lighting fast, fixes in seconds vs minutes for a cold boot. * I installed an app to keep the GPS on all time: https://play.google.com/store/apps/d...om.a13.gpslock
* Coupled with an app to ensure it starts the previous at boot: https://play.google.com/store/apps/d...com.startupapp

Result: The unit boots, as soon as it locks GPS it starts here maps. As it's plugged with the BMW antenna, it's near instant.

## Can I change the ring tone of the carkit?

Yes you can. Make sure you have an mp3 with your favourite tune. You should first connect to the Android Debug Bridge (ADB) through USB or [WIFI](Android-Wifi-Debugging). Then issue the following commands:

```
adb root
adb remount
adb push <path to local ring.mp3> /system/ring.mp3
```
This will:

* Make sure that adb runs as root on the device.
* Remounts the system partition as read write.
* Pushes your local ringtone mp3 to the right location on the system partition.

## My SD card or USB stick is not recognized.

You need to format it as Fat32 and use the MBR parition type. Guid partition type does not work.