# Electronic for V.10 Interface

<img src="img/V.10.JPG" width="320px">

Some teletypes have an optional V.10 interface like the **TeKaDe FS200Z / FS220Z**. The V.10 definition is near to V.24 (RS-232) with a voltage limit of -6...6V.

Most modern UARTs and serial-adapters do not support 50 baud and/or 5 bits. **BUT!** The USB-to-serial-chip **CH340** does support it!

In online stores you find an adapter cable USB to RS-232 (not TTL) with a 9-pin Sub-D connector with this **CH340** chip - **not FTDI, not Prolific, not CP210x**. With this adapter you only have to solder an adapter to connect your teletype to your PC.

> **Important:**
> Some adapters are not supported correctly by Linux! The CTS detection does not work. There is no difference in description or device info to the working once. The same adapters work correctly in Windows.

For FS200Z / FS220Z images see https://johanneskok.com/collection_rtty/FS200/examples/gallery-in-page.html

### Adapter:

#### Standard Adapter Schematic

<img src="img/V10Adapter.png" width="252px">

Note: the gray cables are optional.

#### Adapter Schematic with (Hardware) Local Echo

If you want to have a local echo (seeing own typed character) than switch the FS220/FS200 to HDx (half duplex switch) and use the following schematics:

<img src="img/V10AdapterEcho.png" width="252px">

With this change and duplex switch set to HDx the own typed text is printed in red and the text from the PC/RPi is printed in black.

> Note: Use Schottky diodes

> Note: A software send/echo back does not work! The machine is designed to get back each bit immediately.

Optional a LED can be connected between DTR and ground to display an established connection.

#### V.10 Pin Description

| Name | Pin* | Description |
| --- | --- | --- |
| D1 | 2 | Transmit data (teletype out)
| D2 | 3 | Receive data (teletype in)
| Betr.b. | 20 | If Telex is powered up, the "Beriebsbereit" (German for "ready for use") is set to +5V.
| S2 | 4 | If LIN-button (equal to AT-button on FSG) is pressed S2 is set to +5V and line communication is active.
| M2 | 5 | A rising edge (negative to positive) on M2 make a beep sound. Other dependencies to this pin are not known.
| ARQ | 17 | This is used to request a saved message from teletype (not used in this project).
| E* | 7, 9, 11, (12, 13, 14) | Ground

*) Pins on 25 pin Sub-D male plug.

### Platforms

With this USB adapter cable the teletype can be connected to a Windows-PC, a Linux-PC, a Mac (not tested) or a Raspberry Pi.
