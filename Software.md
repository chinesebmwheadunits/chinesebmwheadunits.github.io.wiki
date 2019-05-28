## Android

### Becoming root.

### Native apps

In this wiki we refer to all the apps that come with the unit and control unit specific things as "Native Apps". Those are mostly just front-end interfaces to MCU applications, they are android applications that have the sole purpose of displaying what the MCU is doing and controlling some of it, the actual logic processing of those operations is handled by the MCU.

Some of the MCU operations do not require user input at the interface. for example, when you put your car in reverse, the MCU detects that through the canbus input and "tells" the TW8836 chip to display the rearview camera; also it tells the sound processor to mute the volume from all other possible audio sources if set to do so. This proces does not involve Android at all, even the setting to mute sounds is in the MCU memory. This setting is user defined, and as such it needs a way for the user to turn it ON or OFF. This brings another "native" layer to android: some of the settings in the familiar "Settings" application of android are comparable to the "native Apps" in that they display in Android as any of the usual applications, but they are really a front end to settings that get set and reside in the MCU. This also includes some sound settings, Steering wheel controls, radio and tv settings and more.

Other MCU operations such as switching to the native interface or displaying the dashboard app do require user input and require the ability to display status to the user. Hence the need for "Native Apps". Many have complained that those apps could be better and often we can see the question on both forums "Can we replace the music app with a better one?". While this is probably possible you could lose functionality that is embedded in these apps, e.g. the ability to receive hardware button events from the I-Drive controller to skip tracks.

Forum member donaldta on XDA-developers summed it up the best in this post saying:

"Let me give you analogy though to explain how they work. The comparison would be like a television remote control and a television. In this case, the Android APK is the remote control and the MPU is television. When you press a button on the remote it triggers a function on the television. The remote control does not actually participate in processing for the function, it merely triggers it. Additionally, just because you like the look and feel of a particular remote control, doesn't mean that you can use it with a different television."

We are making progress with reverse engineering the MCU and understanding the commands issued by these applications. This might open up avenues to improve their functionality or add this to other applications.

## MCU

### Updating the firmware