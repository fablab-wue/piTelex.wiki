# Example with V.10 Compact USB Interface

The teletypes TeKaDe FS200Z typically have a V.10 interface. The teletypes FS220Z have normally installed a TW39 interface (with ADo8 plug) but this can be exchanged to a V.10 interface.

The V.10 interface are delivered with a 25 pin Sub-D male plug.

## Hardware

<img src="img/V.10.JPG" width="320px">

All you need is a CH340-USB-adapter with RS232 level and a adapter cable/case as seen in the picture.

### Schematics

<img src="img/V10AdapterEcho.png" width="300px">

For details see [Electronic for V.10](HW_V10).

### FS200 Settings

Below the printer cover are some switches. Set as followed:

* __=__ to 1. Printer feed control.
* __<|=__ to on. Return-button implies WR  (CR) and ZI (LF).
* __Speaker__ as you wish.
* __+__ (star) to on. ID can be send to other machine.
* __Abruf__ (request) to on. ID can be requested from other machine.
* __50__ bd. Other baud rates can also be used but must be set in config file.
* __ARQ__ to off.
* __HDx__ (half duplex).

See also FS200 manual to setup the device ID (Kennungsgeber)

With duplex switch set to HDx and using the adapter with diodes the own typed text is printed in red and the text from the other machine is printed in black.

---

## Software

For Installation see [SW_Install](SW_Install)

This electronic is handles by the software module [CH340TTY](SW_DevCH340TTY).

Start the program with arguments -V TTY on Linux:
    
    python3 telex.py -V /dev/ttyUSB0

or on Windows:

    python3 telex.py -V COM3

Adapt the com/tty port name to your PC/RPi setup.

### i-Telex Connection

To use the i-Telex communication module start the program with option:

    python3 telex.py -I 2342

The argument -I starts the i-Telex [client](SW_DevITelexClient) and [server](SW_DevITelexSrv) at port 2342.

To establish a connection to an other i-Telex device follow this steps:

* Press LIN-button. The FS200 powers up the printer.
* Type in the i-Telex-Number on the key board. If the number is complete and valid a connection is established automatically.
* If a LED is present in the adapter cable this LED is switched on at an established connection.
* Type your message...
* To end a connection press LOK-button. The connection is automatically ended by the FS200 if the device is idle for more than a minute.

TODO