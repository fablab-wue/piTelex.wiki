# Example with Raspberry Pi

TODO...

## Hardware for TW39 High Voltage

<img src="img/RPiPCB.JPG" width="400px">

<img src="img/RPiTW39.JPG" width="400px">

<img src="img/pyTelexPCBt.png" width="314px">
<img src="img/pyTelexPCBb.png" width="314px">

Design files can be found in project folder /PCB/

<img src="img/TelexCurrentTXD3.png" width="476px">

### RPi Pinout

<img src="img/RPiPinout.png" width="300px">

Note: For pulse dial in I-loop connect pin 13 (RXD) with pin 31 (DIAL_SW) and configure GPIO 6 for 'pin_fsg_ns' in software.

### Hole System in a Box

<img src="img/RPiOrange.JPG" width="400px">
<img src="img/RPiOrange2.JPG" width="400px">

With a Raspberry Pi and the self-made-PCB in the middle. A DC/DC (Step-Up) for 60V on the left and a DC/DC (Step-Down) for the RPis 5V at front. It is powered by a wall-power-supply with 12V...24V.

This is all you need to connect a teletype (with FSG) to the i-Telex network over internet.

---

## Software

For Installation see [SW_Install](SW_Install)

This electronic is handles by the software module [RPiTTY](SW_DevRPiTTY).

Start the program with arguments -G on RPi:
    
    python3 telex.py -G

Note: The argument -I is to start the i-Telex [client](SW_DevITelexClient) and [server](SW_DevITelexSrv) at port 2342.

## ???

TODO