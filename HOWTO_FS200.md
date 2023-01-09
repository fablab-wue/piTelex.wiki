## Minimalistic HOWTO for the FS200/FS220

The teletypes TeKaDe FS200Z are powered by a 24V= supply and are typically equipped with a V.10 interface (with 25 pin Sub-D male plug). 

The teletypes TeKaDe FS220Z are normally equipped with 230V~ mains supply and a TW39 interface (with ADo8 plug).

Both power supply versions are suitable for either FS200Z / FS220Z, also the line interface modules can be replaced with the respective other type. 
V.10 and TW39 interface boards are provided by some military shops.

### Hardware Settings

Below the printer cover there are some switches. Set them as follows:

* __≡__ to __1__. Printer feed control - line spacing.
* __❮/≡__ to __⦾__ (on). Return-button implies WR  (CR) and ZV (LF) ("Auto-CRLF").
* __Speaker__ Volume as you like.
* __✦__ to __⦾__ (on). Enable ID request; ID (Kennungsgeber) may be sent to other machines.
* __Abruf__ (request) to __⦾__ (on), if needed. If set to on and the FS200 receives a previously saved sequence of characters, it starts the tape reader and sends the contents of the tape to the remote station. If not needed, leave it at __⧂__ (off).
* __100__ bd. or any baud rate you prefer, but remember to adapt the corresponding setting in config file `telex.json`.
* __ARQ__ to __⧂__ (off). (On would allow external character retrieval from reader or keybord memory)
* __HDx/Dx__ to __HDx__ (half duplex).

With duplex protocol switch set to __HDx__ and using the adapter with diodes the own typed text will be echoed back (hardware loop) and printed in __red__ while the text received from the other machine will be printed in __black__.

### Programming of the device ID (Kennungsgeber)

* Press `LOK`
* Press `A.../1...`
* Type in the text `KENNUNG:`
  * Red LED in `MAG`-key  lights up
* Press `return` and type your ID like `12345 MYSELF D` (max. 18 characters) followed by `return`
* Press `MAG`
  * Red LED in `MAG`-key turns off
  * Status is printed


### Receiving a call from a remote i-Telex device

As soon as the FS200 is connected to mains and to a TELEX interface (V.10 or TW39), it is in standby mode and ready for receiving a call. All LED's are off.

* On an incoming call the FS200 starts the printer 
  and switches the paper illumination on (if not, press `BEL` for "Beleuchtung"). 
* Each incoming character is printed immediately.
* If you want to write back (chat), you have to press `LIN` first to connect the keyboard to the line. 
  Then type your answer.
* The connection is closed by either the caller, 
  by pressing `LOK` (see above) 
  or by the mentioned FS200 timeout of ~40s of inactivity.


### Establishing a connection to a remote i-Telex device (outgoing call)

* Press `LIN`.
  * The LED in `LIN`-key lights up.
  * The FS200 powers up the printer.
  * The paper illumination is switched on (if not, press `BEL` for "Beleuchtung").
* Enter the i-Telex-Number of the remote station on the keyboard.
  * As soon as the number is completely entered and valid, a connection is automatically established.
     > Hint: If you configured piTelex for "plus-dialing", you have to enter a '+' after the last digit to start dialing.
  * When the connection has been established, the LED in the adapter cable or in the interface circuit lights up (if present :-) ).
* Type your message...
* To end the connection press `LOK` and wait 1 second.
  * After 1 second, the FS200 terminates the connection automatically.
  * Approx. 40 seconds later the FS200 returns to ready/Standby state; the LED in the `LOK`-key goes out.
  > Note: There is no explicit `ST`-button.

For more details see the [FS200 manual](https://www.cryptomuseum.com/telex/tekade/fs220/files/fs200.pdf) (German language)

For more info on i-Telex communication see [i-Telex Net](https://www.i-telex.net/) (German language)

<img src="img/FS220.jpg" width="300px">

