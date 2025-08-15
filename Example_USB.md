# Example with TW39 Compact USB Interface
## Hardware

<img src="img/USB.JPG" width="320px">

This is the first approach with a USB to TTL adapter (middle), a DC/DC converter (bottom) and a self-made-board (top) for current regulator, reading and controlling the loop.

<img src="img/TelexCH340.png" width="504px">


### Schematics

<img src="img/TelexUSB3.png" width="518px">

This can be used with a Windows-PC, Linux-PC, Mac (not tested) and Raspberry Pi.

### Version 2

<img src="img/USBCase.JPG" width="400px">

The actual version uses the base PCB from the Raspberry Pi project part which is mounted in a lasered plywood case together with a DC/DC converter 5 to 30V and the CH340 board.


### RTS/CTS Hack for TW39

To decode the TW39 protocol correctly, it is necessary to detect a permanent low and high level on the RXD pin. Neither the CH340 chip nor the drivers drivers can handle that. The hack is to use a separate input pin (CTS) to detect the state of the line.

__Therefore the pin RXD has to be connected to pin CTS of the CH340 chip.__

Most PCBs with the CH340 chip do not route the CTS pin to a connector. Use a thin wire to connect the pins 3 and 9 directly on the chip.

<img src="img/CH340.png" width="120px">

On some CH340-Adapter boards, the CTS line can be accessed via a soldering point like here:

<img src="img/CH340-CTS.jpg" width="120px">
---

## Software

For Installation see [SW_Install](SW_Install)

This electronic is handled by the software module [CH340TTY](SW_DevCH340TTY).

Start the program with arguments -W TTY on Linux:
    
```bash
$ ./telex.py -W /dev/ttyUSB0
```

or on Windows:
    
```bash
$ ./telex.py -W COM3
```

Adapt the com/tty port name to your PC/RPi setup.

