# Example with Raspberry Pi in a control device (FSG)

TODO...

## Hardware

This example uses the same hardware as the example "[TW39 Raspberry Pi](Example_RPi)" with one exception:
The relay for switching the loop polarity was replaced by a solid state relay (SSR) switching the power for the teletype (230 volts).

<img src="img/FSG1.jpg" width="645px">

<img src="img/FSG2.jpg" width="320px">
<img src="img/FSG5.jpg" width="320px">
<img src="img/FSG7.jpg" width="320px">
<img src="img/FSG6.jpg" width="320px">
<img src="img/FSG3.jpg" width="320px">
<img src="img/FSG4.jpg" width="320px">

The FL/A connector as solderes on the Raspberry Pi Zero W to connect an external antenne - a metal case is not WLAN-friendly.

##### Power

Two industrial power supplies are added to source 5 volt for the RPi and 24 volt for the current loop.

> *Note: For a teletype without a real control device (FSG) in line a loop voltage is adequate.*

##### Pin Connection for RPi

* TXD = Pin 11 (GPIO 17)
* RXD = Pin 13 (GPIO 27)
* Number Switch = Pin 31 (GPIO 6)
* AT-Button = Pin 24 (GPIO 8)
* ST-Button = Pin 26 (GPIO 7)
* Show Sign = Pin 15 (GPIO 22) over NPN-transistor to 24 volts
* GND = Pin 6 and/or 9, 14, 20, 25, 30, 34, 39
* 5V = Pin 2 or 4

> *Note: All buttons/switches connected to GND*

> *Note: These are the default pins. Other combinations can be set in `telex.json` file.*

### RPi Pinout

<img src="img/RPiPinout.png" width="310px">

### Interface Connection

<img src="img/piTelexPCB.png" width="500px">

---

## Software

See [TW39 Raspberry Pi](Example_RPi)
