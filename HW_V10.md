# Electronics for V.10 Interface

The german company __TeKaDe__ produced teletypes for the German military (Bundeswehr). The gray office version __FS220Z__ was delivered with the well known TW39-interface and was powered with 220 volts. The green portable/outdoor version __FS200Z__ comes with  __V.10-interface__ (which is similar to RS232 or V.24) and a power connector for a 24 volt truck battery. This teletype was built to work with the control device (FSG) __FAG200__ which converts the V.10 signal to TW39 or ED1000. The teletypes are often named omitting the "Z", which only means "zugelassen" (German for "approved") especially in terms of radiation problems.
The interface cards are pluggable and can be exchanged.

For FS200 / FS220 images see https://old.fernschreibamt-hausneindorf.de/html/tekade_fs220.html

* If you own a FAG200, you can connect it to piTelex as a standard TW39 resp. ED1000 Teletype.

**In addition, piTelex offers several options to connect a  FS200/FS220 teletype directly i.e without an FSG.**

* If your FS200/FS220 has a single current interface with an ADo8 plug, the page [piTelex replaces FSG](Example_FSG) is what you should read.

* Those who own a FS200/FS220 with a V.10 interface, please continue reading here :)



## V.10 Pin Description
V.10 uses a DB25 connector with the male version at the teleprinter.

| Name | Pin* | Description |
| --- | --- | --- |
| D1 | 2 | Transmit data (teletype out). The levels are  -5...-6V for SPACE and +5...6V for MARK.|
| D2 | 3 | Receive data (teletype in). The levels are  -5...0V for SPACE and +5...6V for MARK. Some V.10-cards are not working with 0V for SPACE; they need at least -0.05V.|
| Betr.b. | 20 | When Telex is powered up, the "Beriebsbereit" (German for "ready for use") is set from 0V to +5V. |
| S2 | 4 | When LIN-button (equal to AT-button on FSG) is pressed, S2 changes from  -5...-6V to +5...6V and line communication is active. |
| M2 | 5 | A rising edge (negative to positive) on M2 makes a short beep sound. Other dependencies to this pin are not known. Some of the V.10-cards starts a permanent beep which can only be stopped by power off.|
| ARQ | 17 | This is used to request a saved message from teletype (not used in this project).|
| ? | 6 | A wire is connected to pin 6 in Sub-D-connector but not connected inside the V.10-card.|
| E... | 7, 9, 11, (12, 13, 14) | Ground|

*) Pins on 25 pin Sub-D male plug.

The input circuits of the V.10 interface used in the FS200/FS220 tolerate voltages of +/-9V without damages

---

## V.10 Interface with USB-RS232 Adapter

The FS200/FS220 with V.10-interface-board) can be connected directly to a PC or Raspberry Pi without any FSG. 
__Only a USB-serial-adapter and some wires are needed__.

<img src="img/V.10.JPG" width="320px">

The V.10 definition is near to V.24 (RS-232) with a voltage limit of -6...6V. Modern USB-adapters use a voltage range of about -5...5V. So the two 'worlds' can be connected without any hardware damage.

In online stores one can find adapter cables which convert USB to RS-232 (not TTL !) with a 9-pin Sub-D connector.

> [!IMPORTANT]
>
> The **CH340** is the only chip which supports baudrates of 50, 75, 100 and 200 baud! 
> Be sure to buy only adapters with CH340 chip. Not FTDI, not Prolific, not CP210x or others



### Version 1: Standard Adapter Schematics

All you need for communication with the teletype are two connectors and wires (the gray connections are optional):

<img src="img/V10Adapter.png" width="252px">

This works with the FS220/FS200 set to `Dx` (full duplex) and echoed characters back by software.


### Version 2: Adapter Schematic with (Hardware) Local Echo Hack

If you want to have a local echo (seeing own typed character) then switch the FS220/FS200 to `HDx` (half duplex) and use the following hack schematics:

<img src="img/V10AdapterEcho.png" width="252px">

Electronic parts:
 - Diodes: 1N4148
 - R<sub>Loop</sub> (near diodes): 2.2 kOhm
 - R<sub>LED</sub> : 1 kOhm

With this change and duplex switch set to `HDx` the own typed text is printed in red and the text from the PC/RPi is printed in black.

Optional a LED can be connected between DTR and ground to display an established connection or whatever the software signals with the DTR line.

<img src="img/V10AdapterVar2a.jpg" width="320px">

> [!NOTE]
>
> A software send/echo back does not print in red! The machine is designed to get back each bit immediately for this feature.

> [!TIP]
>
> See also implementation example [V.10 example](Example_V10)
>

---

## V.10 Interface with Raspberry Pi over GPIO (Version 1, low cost)

### Adapter Schematic with (Hardware) Local Echo

If you want to have a local echo (seeing own typed character) then switch the FS220/FS200 to `HDx` (half duplex) and use the following hack schematics:

<img src="img/RPi_V10.png" width="500px">

Electronic parts:
 - Driver: 74HCT00
 - R<sub>Level</sub> (TTL in/out): 2.2 kOhm
 - R<sub>LED</sub>: 470 Ohm
- C: 10µF 10V Low ESR or Tantal

> [!IMPORTANT]
>
> It is important to use a 74**HCT**00 and not a 74**HC**00.  The HCT-family is compatible with TTL-3.3V-logic levels.
> The chip must be powered by 5V.

The 2.2kOhm resistors are used to limit the current in the suppressor diodes. The limit is needed from -5...5V to TTL-5V-level as well as from TTL-5V-level to TTL-3.3V-level. Te resistor between D1 and D2 is a Hack to move the D2-level a little bit to negative to support all V.10-FS200-cards.

With this change and duplex switch set to `HDx` the own typed text is printed in red and the text from the PC/RPi is printed in black.

An optional LED can be connected between relay-output GPIO and ground to display ready-for-dial state and an established connection.

A built example can be found here: [Example_V10RPi](Example_V10RPi)

--- 

## V.10 Interface with Raspberry Pi over GPIO (Version 2, uses MAX232 driver)

The more complex version uses the MAX232 which supports the symmetric voltages of the V.10 protocol and avoids the "negative voltages hack".


- The Schematics and full PCB data can be found here:
  https://github.com/fablab-wue/piTelex.supplement/tree/master/PCB_KiCad/piTelex_V10_1.0.0

- A built example is described here: [Example_V10RPiV2](Example_V10RPiV2).

