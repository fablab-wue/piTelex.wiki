# Example with ED1000 Compact USB Interface

The teletypes TeKaDe FS200Z have a V.10 interface. The teletypes FS220Z have normally installes a TW39 interface but this can be exchanged to a V.10 interface.

The V.10 interface are deliverd with a 25 pin Sub-D male plug.

## Hardware

<img src="img/V.10.JPG" width="320px">

All you need is a CH340-USB-adapter with RS232 level and a adapter cable.

### Schematics

<img src="img/V10Adapter.png" width="300px">

---

## Software

For Installation see [SW_Install](SW_Install)

This electronic is handles by the software module [CH340TTY](SW_DevCH340TTY).

Start the program with arguments -V TTY on Linux:
    
    telex -V /dev/ttyUSB0 -I 2342

or on Windows:
    
    telex -V COM3 -I 2342

Note: The argument -I is to start the i-Telex [client](SW_DevITelexClient) and [server](SW_DevITelexSrv) at port 2342.

## ???

TODO