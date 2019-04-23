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

* HDx (half duplex)
* 50 baud (other baud rates can also be used but must be set in config file)
* CRLF on (return-button implies WR and ZI)
* ARQ off

See also FS200 manual to setup the device ID (Kennungsgeber)

---

## Software

For Installation see [SW_Install](SW_Install)

This electronic is handles by the software module [CH340TTY](SW_DevCH340TTY).

Start the program with arguments -V TTY on Linux:
    
    telex.py -V /dev/ttyUSB0 -I 2342

or on Windows:
    
    telex.py -V COM3 -I 2342

> Note: The argument -I is to start the i-Telex [client](SW_DevITelexClient) and [server](SW_DevITelexSrv) at port 2342.

### i-Telex

To establish a connection to an other i-Telex device folow this steps:

* Press LIN-button. The FS200 powers up the printer.
* Type in the i-Telex-Number on the key pad. If the number is complete and valid a connection is established automatically.
* If a LED is present in the adapter cable this LED is switched on at an established connection.
* Type your message...
* To end a connection press LOC-button. The connection is automatically ended by the FS200 if the device is idle for more than a minute.

TODO