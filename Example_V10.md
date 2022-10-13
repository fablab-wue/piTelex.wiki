# Example with V.10 Compact USB Interface


The teletypes TeKaDe FS200Z typically have a V.10 interface. The teletypes FS220Z have normally installed a TW39 interface (with ADo8 plug) but this can be exchanged by a V.10 interface which is provided by some military shops.

The V.10 interface cable is provided with a 25 pin Sub-D male plug.

> 
> **Important:**
>
> Some adapters are not supported correctly by **Linux**! The CTS detection does not work. The CTS is used to detect the teletype going online (LIN-button). There is no difference in description or device info to the working once.
>
> All adapters - also the newest CH340G - can not handle fast incoming characters with teletype setting on **Linux**.
>
> **The same adapters works correctly on Windows-PCs.**
>
> As long no Linux-guru can provide a solution for this problem, this interface is for **Windows-PCs only**! (see Raspberry Pi solution in other example)
> 

## Hardware

<img src="img/V.10.JPG" width="320px">

All you need is a CH340-USB-adapter with RS232 level and a adapter cable/case as seen in the picture.

### Schematics

<img src="img/V10AdapterEcho.png" width="300px">

> __For more electronic details see [Electronic for V.10](HW_V10).__

### Adapter Variants

<img src="img/V10AdapterVar1a.jpg" width="300px"> <img src="img/V10AdapterVar1b.jpg" width="300px"> <img src="img/V10AdapterVar1c.jpg" width="300px"> <img src="img/V10AdapterVar1d.jpg" width="300px">

<img src="img/V10AdapterVar2a.jpg" width="300px"> <img src="img/V10AdapterVar2b.jpg" width="300px">

### FS200 Settings

Below the printer cover are some switches. Set them as followed:

* __≡__ to __1__. Printer feed control - line spacing.
* __❮/≡__ to __⦾__ (on). Return-button implies WR  (CR) and ZI (LF).
* __Speaker__ as you wish.
* __✦__ to __⦾__ (on). ID (Kennungsgeber) can be send to other machines.
* __Abruf__ (request) to __⦾__ (on). The ID (Kennungsgeber) can be requested from other machines.
* __50__ bd. Other baud rates can also be used but must be set in config file `telex.json`..
* __ARQ__ to __⧂__ (off).
* __HDx/Dx__ to __HDx__ (half duplex).

With duplex protocol switch set to __HDx__ and using the adapter with diodes the own typed text is echoed back (hardware loop) and printed in __red__ and the text from the other machine is printed in __black__.

##### Program the device ID (Kennungsgeber)

* Press `LOK`-key
* Press `A.../1...`-key
* Type in the text `KENNUNG:`
  * Red LED in `MAG`-key is on
* Press the return-key and type your ID like `12345 MYSELF D` (max. 18 characters) and press the return-key
* Press `MAG`-key
  * Red LED in `MAG`-key turns off
  * Status is printed

> For more setting details see the FS200 user manual (German language)

---

## Software

For piTelex installation see [SW_Install](SW_Install)

This adapter is handles by the software module [CH340TTY](SW_DevCH340TTY).

Start the program `telex.py` with arguments `-V <TTY>` on Windows:

    python3 telex.py -V COM3

Adapt the COM name based on your PC system setup.

### i-Telex Connection

To use the i-Telex communication module start the program with the additional `-I` option:

    python3 telex.py -I 2342 -V COM3

The argument `-I` starts the i-Telex [client](SW_DevITelexClient) and  the argument `-I <port>` starts client AND the [server](SW_DevITelexSrv) listening to the port.

#### Establish a Call to an other i-Telex device

Follow this steps:

* Press `LIN`-key.
  * The LED in `LIN`-key is on.
  * The FS200 powers up the printer.
  * The paper illumination is switched on.
* Type in the i-Telex-Number on the keyboard.
  * If the number is complete and valid a connection is established automatically.
  * If a LED is present in the adapter cable this LED is switched on at an established connection.
* Type your message...
* To end a connection press `LOK`-key and wait 1 second.
  * The connection is automatically ended by the FS200.
  * The LED in the `LOK`-key is turned off after a timeout of about 30 seconds.

> Note: There is no explicit ST-button (stop) on the FS200.

#### Receive a Call from an other i-Telex device

If the FS200 is in idle mode (all LEDs off), it is ready for receiving a call.

On an incoming call the FS200 starts the printer and switches the paper illumination on. Each incoming character is printed immediately.

If you want to write back (chat), you have to press the `LIN`-key first.

The connection is closed by the caller or by FS200 timeout.

> For more info on i-Telex communication see [i-Telex Net](https://www.i-telex.net/) (German language)

<img src="img/FS220.jpg" width="300px">

TODO more text...