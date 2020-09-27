# Electronic for V.10 Interface

The German company __TeKaDe__ produced teletypes for the German military (Bundeswehr). The gray office version __FS220(Z)__ was delivered with the well known TW39-interface and was powered with 220 volts. The green portable/outdoor version __FS200(Z)__ comes with  __V.10-interface__ and a power connector for a 24 volt truck battery. This teletype was build to work with the control device (FSG) __FAG200__ which converts the V.10 signal to TW39 or ED1000.

Nowadays the teletypes are not longer used by the military and sold out on eBay and some military shops.

For FS200 / FS220 images see https://johanneskok.com/collection_rtty/FS200/examples/gallery-in-page.html

#### V.10 Pin Description

| Name | Pin* | Description |
| --- | --- | --- |
| D1 | 2 | Transmit data (teletype out)
| D2 | 3 | Receive data (teletype in)
| Betr.b. | 20 | If Telex is powered up, the "Beriebsbereit" (German for "ready for use") is set to +5V.
| S2 | 4 | If LIN-button (equal to AT-button on FSG) is pressed S2 is set to +5V and line communication is active.
| M2 | 5 | A rising edge (negative to positive) on M2 make a beep sound. Other dependencies to this pin are not known.
| ARQ | 17 | This is used to request a saved message from teletype (not used in this project).
| E... | 7, 9, 11, (12, 13, 14) | Ground

*) Pins on 25 pin Sub-D male plug.

---

## V.10 Interface with USB-RS232 Adapter

> 
> **Important:**
>
> Some adapters are not supported correctly by **Linux**! The CTS detection does not work. The CTS is used to detect the teletype going online (LIN-button). There is no difference in description or device info to the working once.
>
> All adapters - also the newest CH340G - can not handle fast incoming characters with teletype setting on **Linux**.
>
> **The same adapters works correctly on Windows-PCs.**
>
> As long no Linux-guru can provide a solution for this problem, this interface is for **Windows-PCs only**! (see Raspberry Pi solution in next chapter)
> 

The __FS200__ (or FS220 with V.10-interface-board) can be connected directly to a PC or Raspberry Pi without any FSG. __Only a USB-serial-adapter and some wires are needed__.

<img src="img/V.10.JPG" width="320px">

The V.10 definition is near to V.24 (RS-232) with a voltage limit of -6...6V. Modern USB-adapters use a voltage range of about -5...5V. So the two 'worlds' can be connected without any hardware damage.

Most modern UARTs and serial-adapters do not support 50 baud and/or 5 bits. **BUT!** The USB-to-serial-chip **CH340** does support it!

In online stores you find an adapter cable USB to RS-232 (not TTL) with a 9-pin Sub-D connector with this **CH340** chip - **not FTDI, not Prolific, not CP210x**. The CH340 is the only chip which supports baudrates of 50, 75, 100 and 200 baud.

#### Standard Adapter Schematic

All you need for communication with the teletype are two connectors and wires:

<img src="img/V10Adapter.png" width="252px">

> Note: the gray cables are optional.

This works with the FS220/FS200 set to Dx (full duplex switch) and echoed characters back by software.

#### Adapter Schematic with (Hardware) Local Echo Hack

If you want to have a local echo (seeing own typed character) than switch the FS220/FS200 to HDx (half duplex switch) and use the following hack schematics:

<img src="img/V10AdapterEcho.png" width="252px">

Electronic parts:
 - Diodes: 1N4148
 - R<sub>Loop</sub> (near diodes): 2.2 kOhm
 - R<sub>LED</sub> : 1 kOhm

With this change and duplex switch set to HDx the own typed text is printed in red and the text from the PC/RPi is printed in black.

Optional a LED can be connected between DTR and ground to display an established connection or whatever the software signals with the DTR line.

<img src="img/V10AdapterVar2a.jpg" width="320px">

> Note: A software send/echo back does not print in red! The machine is designed to get back each bit immediately for this feature.

See also implementation example [V.10 example](Example_V10)

#### Platforms

With this USB adapter cable the teletype can be connected to a Windows-PC.

---

## V.10 Interface with Raspberry Pi over GPIO

#### Adapter Schematic with (Hardware) Local Echo

If you want to have a local echo (seeing own typed character) than switch the FS220/FS200 to HDx (half duplex switch) and use the following hack schematics:

<img src="img/RPi_V10.png" width="500px">

Electronic parts:
 - Driver: 74HCT00
 - R<sub>Level</sub> (TTL in/out): 2.2 kOhm
 - R<sub>LED</sub>: 1 kOhm
- C: 10µF 10V Low ESR or Tantal

It is important to use a 74HCT00 and not a 74HC00 beause of the input levels. The chip must be powered by 5V.
The 2.2kOhm resistors are used to limit the current in the supressor diodes.

> <<< UNDER CONSTRUCTION >>>

With this change and duplex switch set to HDx the own typed text is printed in red and the text from the PC/RPi is printed in black.

Optional a LED can be connected between M2 and ground to display an established connection.

See also implementation example [V.10-RPi example](Example_V10RPi)

#### Platforms

Raspberry Pi...

> <<< UNDER CONSTRUCTION >>>
