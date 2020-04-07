
<img src="img/ED1000SC.JPG" width="400px">

## Hardware

<img src="img/ED1000SC.jpg" width="504px">

Base is a 10Euro USB-soundcard connected to a PC or a Raspberry Pi (2, 3B, 3B+, 3A, 4).

<img src="img/ED1000Schematic.png" width="300px">

Only 5 passive electronic components are needed to connect the USB-soundcard to the teletype.

### Compact Cable Example

<img src="img/ED1000Cable1.jpg" width="320px"> <img src="img/ED1000Cable2.jpg" width="320px">

The USB-soundcard with cable was cutted off and soldered direct to the electronic components.
The ADo8-cable-plug has a little space to cover the passive electronic components.

### TRRS Adapter Example

<img src="img/ED1000TRRS1.jpg" width="320px"> <img src="img/ED1000TRRS2.jpg" width="320px">

Same USB-soundcards are availible with a TRRS-plug. The ADo8-wall-plug holds a TRRS-connector and the passive electronic components.

### RPi Case Example

<img src="img/ED1000Case1.jpg" width="320px"> <img src="img/ED1000Case2.jpg" width="320px">

There are Raspberry Pi cases available with extra space for a modified ADo8 plug. It's also space for the USB-soundcard and the passive electronic components.

---

## Software

For Installation see [SW_Install](SW_Install)

This electronic is handles by the software module [ED1000](SW_DevED1000).

Start the program with arguments -E on RPi:
    
    telex -E -I 2342

Note: The argument -I is to start the i-Telex [client](SW_DevITelexClient) and [server](SW_DevITelexSrv) at port 2342.

## ???

TODO