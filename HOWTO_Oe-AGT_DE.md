# Ö-AGT mit SEU-M - HowTo
(Deutsch)

<img src="img/SEU-M_close.JPEG" width="320px">
<img src="img/SEU-M_open.JPEG" width="320px">

## Ö-AGT - Sicherheitshinweise

TODO

## Ö-AGT - Prüfung und Inbetriebnahme

* __Sichtprüfung__
Prüfen der Ö-AGT-Platine und der Verkabelung auf (spannungsfrei!):
  * Gebrochene Dioden oder Widerstände
  * Aufgeblähte Elkos
  * Beschädigte Kabel oder deren Isolierung
  * Offene Kabelenden
  * 
  * Brandspuren an Transistoren, Lastwiderständen und Tantal-Kondensatoren
    > Hinweis: Eine Braunfärbung der Platine unter den Leistungs-Widerständen und den Transistoren it normal

* __Wackelprüfung__
Bei alten Elkos kann es vorkommen, dass die Anschlußdrähte im Elko korrodieren. Beim Anlegen einer Spannung kann es zu einem Funkenschlag und/oder ein Kurzschluß kommen.
Deshalb alle Elkos mit wenig Kraft versuchen zu bewegen; ob es sich 'lose' anfühlt.

* __Spannungsprüfung Netzteil__
  > Hinweis: Auf der Platine sind 2 Netzteile vorhanden, die aus einem Trafo gespeist werden und untereinander galvanisch getrennt sind. Somit gibt es auch2 verschiedene Masse-Anschlüsse (LGND, DGND) 
  * __Spannungsprüfung 60V-Teil__
    * Am Test-Pin +60V gegen LGND messen ⇨ +60V ± 3V
    * Am Test-Pin -60V gegen LGND messen ⇨ -60V ± 3V
  * __Spannungsprüfung 12V-Teil__
    * Am Test-Pin 12V gegen DGND messen ⇨ +12V ± 1V

  Sollte gar keine Spannung messbar sein, Sicherungen vor Trafo prüfen.

* __Funktionsprüfung Sender__

* __Funktionsprüfung Empfänger__

TODO

## Ö-AGT - Umbau

Das Ö-AGT bringt schon (fast) alles mit, was man zum Betrieb eines TW39-Fernschreibers braucht. Es müssen nur ein paar Kleinigkeiten angepaßt werden.

* __Zusatzplatine für V.21 entfernen.__
Einige wenige Ö.AGTs wurden mit einer zusätzlichen Platine ausgestattet, die erkennt, ob der Fernschreiber keine WT39-Schnittstelle (Stromschleife), sondern eine V.21-Schnittstelle (Frequenzumschaltung) besitzt. Die 2 Schrauben lösen und die Platine aus der Buchsenleiste ziehen. Den 4-poligen STecker aus der Zusatzplatine ziehen und in die Buchsenleiste der Hauptplatine stecken (weißes kabel zum Platinenrand)

* __ADo8-Kabel entfernen__
Die 4 Adern aus der Lüsterklemme lösen und Kabel entfernen (kann noch für andere Projekte verwendet werden z.B. Fernschreiber-Emulator)

* __ADo8-Buchse - Brückenkabel entfernen__
Die ADo8-Buchse hat 2 Schalter integriert, die schließen, wenn kein Stecker in der Buchse steckt. Unter der Buchse befindet sich ein weißes Kabel zwischen Pin 1 und dem unteren Schalter, der wiederum mit Pin 4 verbunden ist. Dieses Kabel entfernen.
  > Hinweis: Wenn kein Stecker eingesteckt ist, fließt sonst ein dauernd ein Linienstrom von 40mA, der die Lastwiderstände stark erhitzt

* __ADo8-Buchse - Zusatzkabel entfernen__
Die Pins 5 bis 8 der ADo8-Buchse sind über Kabel mit der Lüsterklemme verbunden. Diese dienen (in der Original-Anwendung) die Steckererkennung (Pin 5+6) an den ADo8-Stecker durchzuschleifen und für eine optinale Papierendeerkenung (Pin 7+8).
Diese Kabel können/sollten entfernt werden.

* __ADo8-Buchse - Brücke für Steckererkennung__
Die neueren Fernschreiber (neuer als 50 Jahre) prüfen über Pin 5 und 6 des ADo8-Steckers, ob dieser in der Dose steckt und würden sonst den Dienst verweigern. 
Eine Drahtbrücker oder ein kurzes Kabel an der ADo8-Buchse zwischen Pin 5 und 6 einbauen

* __ADo8-Buchse - Kabel am oberen Schalter belassen!__
Auf der Ö-AGT-Platine ist ein Schaltungsteil, der ein Echo der vom Amt gesendeten Daten verhindert. Ist kein ADo8-Stecker in der Dose werden die Daten vom Amt als Echo zurückgeschickt (it's not a bug, it's a feature!). Für die Steckererkennung wird der obere Schalter der ADo8-Dose verwendet.
Somit muss da Kabel am oberen Schalter da bleiben, wo es ist!

* OPTION: __Spannungsversorgung für SEU-M-Karte__
Die SEU-M-Karte wird mit den 12 Volt des Ö-AGTs versorgt. Die 12V kommen von einem linearen Spannungsreger (LM7812), der mit ca. 20V gespeißt wird. 
Wird auf der SEU-M-Karte nur ein kleiner Microcontroller (ESP, Pico) verwendet, ist die Spannungsversorgung über die 12V ausreichend und ein weiterer Umbau ist nicht notwendig.
Wird jedoch ein Raspberry Pi verwendet, fließt ein wesentlich höherer Strom und der LM7812 würd sehr heiß werden. Für kürzere Tests ist das OK aber für den Dauerbetrieb wird __dringend empfohlen__ die 20V für den Betrieb der SEU-M-Karte zu nehmen!
Die 20V kann auf der Unterseite der Ö-AGT-Platine abgegriffen werden. Dazu muß die Platine ausgebaut werden. Ein Kabel an den runden Brücken-Gleichrichter (+) oder an den silbernen/gelblichen Elko (+) des 12V-Netzteils anlöten.
Ist die SEU-M-Karte mit einer 31-poligen Stiftleiste versehen, kann das 20V-Kabel an Pin 31 der Buchsenleiste (Kartenträger) angelötet werden. 
Ist die SEU-M-Karte mit einer 21-poligen oder 13 poligen Stiftleiste versehen, ist (typischerweise) ein 1-poliger Pfostenstecker (rot) in der SEU-M-Karte eingelötet. Hier ein Kabel mit entsprechender Buchse (LoClip, Dupont) verwenden.

## SEU-M Einbau


<img src="img/SEU-M_uC_base.JPEG" width="320px">
<img src="img/SEU-M_side.JPEG" width="320px">

Vor dem Einbau der SEU-M-Karte in das Ö-AGT sollte nochmal geprüft werden, ob die Spannungen (12V, 20V, 60V) in Ordnung sind.

TODO

## Raspberry Pi SD-Karten-Image

TODO

## Strom-Spar-Schaltung

TODO

## Links

TODO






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

