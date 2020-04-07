# ED1000 Examples

## Hardware

<img src="img/ED1000SC.JPG" width="400px">

Base is a 10Euro USB-sound-card connected to a PC or a Raspberry Pi (2, 3B, 3B+, 3A, 4).
The USB-sound-cards are available in different cases and cable variations - all works.

<img src="img/ED1000Schematic.png" width="300px">

Only 5 passive electronic components are needed to connect the USB-sound-card to the teletype.

### Compact Cable Example

<img src="img/ED1000Cable1.jpg" width="320px"> <img src="img/ED1000Cable2.jpg" width="320px">

The USB-sound-card with cable was cutted off and soldered direct to the electronic components.
The ADo8-cable-plug has a little space to cover the passive electronic components.

### TRRS Adapter Example

<img src="img/ED1000TRRS1.jpg" width="320px"> <img src="img/ED1000TRRS2.jpg" width="320px">

Same USB-sound-cards are available with a TRRS-plug. The ADo8-wall-plug holds a TRRS-connector and the passive electronic components.

### RPi Case Example

<img src="img/ED1000Case1.jpg" width="320px"> <img src="img/ED1000Case2.jpg" width="320px">

There are Raspberry Pi cases available with extra space for a modified ADo8 plug. It's also space for the USB-sound-card and the passive electronic components.

---

## Software

For Installation see [SW_Install](SW_Install)

This electronic is handles by the software module [ED1000](SW_DevED1000).

Start the program with arguments -E on RPi:
    
    telex.py -E -I 2342

Note: The argument -I is to start the i-Telex [client](SW_DevITelexClient) and [server](SW_DevITelexSrv) at port 2342.

## ???

TODO