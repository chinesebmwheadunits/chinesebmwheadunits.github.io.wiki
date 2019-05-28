These units come in different variants and improve as time evolves. There are a lot of commonalities as well, so we will start with the basic parts that every unit has. It is important to understand that these units incorporate different parts working together to provide a "seamless and integrated" experience. To some extent they succeed, sometimes the manufacturers fail miserably. Understanding the functions of the different parts will allow you to understand the limitations and sometimes work around them.

These units are wanted for their [Features](Features) and integration in the Car, but as it's not designed by BMW nor Google, it's impossible to achieve the same level of integration as a factory unit. They are very good however and breath new life into years old car infotainment systems. 

## MCU

The first important part of the unit is the MCU. A [microcontroller unit](http://en.wikipedia.org/wiki/Microcontroller_unit) is a small computer on a single integrated circuit containing a processor core, memory, and programmable input/output peripherals. Program memory in the form of Flash is also often included on chip, as well as a typically small amount of RAM. Microcontrollers are designed for embedded applications, in contrast to the microprocessors used in personal computers or other general purpose applications.

Our head units contain an [STM32F105RB MCU ](https://www.st.com/en/microcontrollers-microprocessors/stm32f105rb.html). The STM32F105RB connectivity line MCU incorporates the high-performance ARM® Cortex®-M3 32-bit RISC core operating at a 72 MHz frequency, high-speed embedded memories (Flash memory of 128K Kbytes and SRAM 64 Kbytes), and an extensive range of enhanced I/Os and peripherals connected to two APB buses. In our head unit it's connected to the [CAN bus](https://en.wikipedia.org/wiki/CAN_bus) of the car and the can bus of the original radio (it kind of sits in between to intercept the steering button signals).
It's connected via [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter) (serial port) to the android board and its connected via [GPIO](https://en.wikipedia.org/wiki/General-purpose_input/output) to the [TW8836](https://www.renesas.com/eu/en/products/audio-video/display/display-processors/device/TW8836.html) video processor.

![MCU in our units. Courtesy of dice66 on Bimmerpost](https://raw.githubusercontent.com/chinesebmwheadunits/chinesebmwheadunits.github.io/master/images/mcu.jpg)

The MCU is responsible for the "low level" operations inside the unit and to tie everything together. For instance if we put the transmission in reverse, the following events and actions will take place:

* The reverse signal is captured by the MCU, listening on the CAN bus for incoming messages.
* The MCU sends a signal to the TW8836 video processor to switch to the reverse camera as video source. It also tells the TW8836 to display several overlays (tracks, parking sensors and buttons) above the reverse camera image.
* It switches audio source (when configured) from android to the reverse camera.
* It captures steering angle info and translates it into tracks on screen, which it then sends to the TW8836 to display.

The sequence clearly displays that the Android part is not involved in any of these operations. You can put the car in reverse while Android boots, and it will still work. It doesn't consume much power and is powered at all times, even when the ignition is off. It's responsible for correctly shutting down android when the ignition is turned off to avoid draining the battery.

## Android

The units contain an android [daugther board](https://www.techopedia.com/definition/6772/daughterboard) (which sometimes is replacable and updatable, ask your vendor) that run the android part of the head unit. We've come to see several versions of this daugtherboard. Which I will refer to as android generations:

* Gen 1, which was an Android 4.4 [Rockchip PX3](http://www.rock-chips.com/a/en/products/rkpower/2015/1125/730.html) based unit with 1GB RAM and 16GB of ROM. There are some semi upgraded versions around with either a PX5 or higher (5, 6) android versions or 2GB of RAM.
* Gen 2, which was an Android 7.1 [Rockchip PX3](http://www.rock-chips.com/a/en/products/rkpower/2015/1125/730.html) based unit with 2GB RAM and 32GB of ROM. The units with these boards have two usb ports instead of one.
* Gen 3a, which is an Android 8.0 (and now 9.0) with a [Rockchip RX3399](http://www.rock-chips.com/a/en/products/RK33_Series/2016/0419/758.html) which is conveniently referred to by the Chinese as PX6 (although that processor does not exist). It has 2GB RAM and 32GB of ROM. Some 4GB RAM versions seem to exist as well.
* Gen 3b, which is an Android 8.0 (and now 9.0) with a [Qualcomm Snapdragon 625](https://www.qualcomm.com/products/snapdragon-625-mobile-platform). It has 2GB RAM and 32GB of ROM. Some 4GB RAM versions seem to exist as well.

![Android Gen2 daughter board. Courtesy of teletype on XDA developers.](https://raw.githubusercontent.com/chinesebmwheadunits/chinesebmwheadunits.github.io/master/images/Android.jpg)

## TW8836

The Renasas (used to be Intersil) [TW8836](https://www.renesas.com/eu/en/products/audio-video/display/display-processors/device/TW8836.html) is a highly integrated LCD video processor that incorporates many of the features required to create multipurpose LCD display systems into a single package. It switches audio and video inputs, converts analog sources to digital and features font display and 9 overlays for displaying bitmaps. It also handles touch input from the touch layer of the LCD, and drives LCD output.

![TW8836. Courtesy of dice66 on Bimmerpost](https://raw.githubusercontent.com/chinesebmwheadunits/chinesebmwheadunits.github.io/master/images/TW8836.jpg)

One of the functions it provides is passing through the original video signal so that you can see the display of your Mask, CCC, CIC or NBT computer system in your BMW.

## Mainboard variants.

There are a lot of variants of these units around. Partly this is because BMW has a lot of different models as well. Expect units for every [Exx and Fxx series BMW out there](https://www.carmagazine.co.uk/car-news/industry-news/bmw/all-the-bmw-e-and-f-codenames-explained/). BMW also went through different iterations of it's [I-Drive car computer / navigation combo](https://www.bimmer-tech.net/blog/item/54-bmw-cic-nbt-nbtevo) (CCC (and mask), CIC, NBT). So it can happen that a model got an update from CCC tot CIC while maintaining the same model designation. Always make sure that your head unit matches the car and model year.
The units themselves are produced by different manufacturers although they share the software / hardware platform. There are likely software and hardware differences between manufacturers. Big ones seem to be [UGO Digital Electronics Co.,Ltd](http://www.ugode.com/) and [Shenzhen Geshi Electronic Technology Co., Ltd](http://www.szgeshi.com/).

## A word of caution.

There are many different [firmware versions](Software#Firmware) for these units. As said previously, the combination of BMW model, I-drive generation, manufacturer and hardware version of the unit itself dictate the final design of the Mainboard and MCU firmware. A firmware from another unit is not necessarily compatible with your unit. The [Firmware page ](Software#Firmware) explains in more detail which updates you can install and which ones you cannot. The unit provides some protection, by refusing to flash, but this does not seem to be 100% safe. Some people have bricked their units. Beware!