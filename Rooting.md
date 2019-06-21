## Android 7.1

The easiest way to root Android 7.1 is to perform a firmware upgrade with a prerooted upgrade image. You can either build one yourself or download one. The repository for the source files as well as a binary image are [available here](https://github.com/chinesebmwheadunits/ugodepx3customrom).

Once you have your px3.img (either by building or downloading it). Perform the following steps:

* Format an USB stick with FAT32 and MBR partition table.
* Copy px3.img to the root of the USB stick.
* Insert the USB stick into the unit. After at most 30 seconds it will detect the image and ask you to install it.
* Click install. The unit will reboot and install the image.
* After installation is complete you will need to remove the USB stick to reboot again. Your rooted image will now boot.

## Android 8.0

The published method on XDA developers for rooting general Android 8.0 head units seems to work for Android 8.0 units as well:

https://forum.xda-developers.com/showpost.php?p=76725981&postcount=740

IT's a bit difficult to get the correct SuperSU, but this seems to be the latest without malware (SuperSU was transferred to an unknown chinese party, this one is still from the original developer).

https://download.chainfire.eu/1220/SuperSU/SR5-SuperSU-v2.82-SR5-20171001224502.zip

