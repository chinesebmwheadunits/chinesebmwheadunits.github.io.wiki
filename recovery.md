> This method will probably work with Android 7.1 only!

You will need the following tools to unbrick your device:

* A soldering iron with a fine tip.
* Some desoldering lint
* tweezers
* Philips screw driver.
* A steady hand.
* An USB A-A (OTG) cable.

Perform the following steps to unbrick your device.

1. Remove the Philips screws and the cover of the unit.
2. Locate the Android daugtherboard that sits on top of the MCU baseboard.
3. Locate the pins that read OTG and the pins next to it.
1. Remove the SMD 10ohm OTG resistor.
2. Bridge the pins new to the 10ohm OTG resistor. This is the volume up key. 
3. Power up the unit. It will reboot in MASK mode. The screen will stay on "No Signal" during the flash process.
4. Hook up the unit to the PC.
5. Started [RKBATCH](https://www.rockchip.nl/downloads/) tool.
6. Select the unit number and press upgrade. After succesful completion:
6. Removed the bridge over the volume pins.
7. Install back the 10ohm resistor.
8. Power the system back on: It should boot into Android straight away.