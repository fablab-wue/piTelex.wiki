# TW39 / TWM

Legend:

| Symbol | Description |
| :---: | :--- |
| AT | User presses the button 'AT' (German: 'Anruf-Taste') on the FSG to start a call
| ST | User presses the button 'ST' (German: 'Schluß-Taste') on the FSG to end a call
| N*x* | User dials the number _x_ with the number switch on the FSG
| &#x2720; | User presses the key '&#x2720;' (WRU, German: 'Wer da?') to retrieve the ID from the other teletype
| &#x2726; | User presses the button '&#x2726;' on the teletype or on a &#x2720;-request the teletype sends automatically its ID
| T | User presses any key on the keyboard to type the message
| _WB_ | If the central office is ready-for-dialing (after pressing button 'AT'), it sends a pulse to signal this state. Here it is shown with symbol 'WB' (German: 'Wahlbereitschaft')
| _A_ | When the connection to the remote teletype is established, the central office switches polarity to signal the FSG to switch on the power of the teletype
| _Z_ | When the connection to the remote teletype stopped, the central office switches polarity back to signal the FSG to switch off the power of the teletype

> Note: In software the symbols _'WB'_, _'A'_ and _'Z'_ are used as escape sequences to trigger the state.

## Outgoing Call

If the system is in standby ('idle mode') the FSG reduces the line current by switching a resistor in series to the teletype. A typical current is +5...7mA.

> Note: In the software this is detected as permanent low.

### Begin a Call

<img src="img/TW39Call1.png" width="244px">

To start a call the user presses the button 'AT' on the FSG. The FSG switches back to full current of 40mA and the central office prepares for connection. If the central office is ready-for-dialing, it sends a pulse to signal this state. The FSG switches relays to turn on the WB-bulb and release (electrically) the number switch.

### Dialing

<img src="img/TW39Call2TW39.png" width="554px">

TW39: The user can dial the destination number with the number switch on the FSG. The power of the teletype is still off.

<img src="img/TW39Call2TWM.png" width="244px">

TWM: The power of the teletype is switched on. The user can dial the destination number with the numeric keys on the keyboard. The digits are coded in [Baudot-Murray-Code](P_BMC). Some teletypes require the key 'Zi' to be pressed first.

The user dials digit by digit. If the number is complete and valid the central office establishs a connection.

### Connecting

<img src="img/TW39Call3.png" width="244px">

If the connection fails (wrong number or remote teletype is busy), the central office switches polarity to turn on the power of the teletype and after a second switches back for ending the call.

<img src="img/TW39Call4.png" width="244px">

On success, the central office switches polarity to turn on the power of the teletype. During the whole following connection the current is negative.

### Transmitting Content

<img src="img/TW39Call5.png" width="554px">

The user can now start typing the message. The characters are sent as they are typed, at a maximum speed of 6.6 characters per second (400 per minute).

<img src="img/TW39Call6.png" width="554px">

If using a punch tape for sending (or typing fast enough) the characters are transmitted without a pause with maximum speed.

---

## Ending a Call

### Ending by User

<img src="img/TW39Call7.png" width="244px">

To end a call, the user presses the button 'ST' on the FSG. The FSG reduces the current and switches off the 'WB'-bulb. The central office reacts by switching back the polarity again. On that the FSG switches off the power of the teletype. The system is now back in 'idle mode'.

### Ending by Central Office

<img src="img/TW39Call8.png" width="244px">

If the central office wants to end the call it switches polarity again. The FSG reduces the current and switches off the 'WB'-bulb and the power of the teletype. The system is now back in 'idle mode'

---

## Incoming Call

<img src="img/TW39Incomming.png" width="554px">

The central office signals an incoming call with switching of polarity. The FSG switches on all bulbs and the power of the teletype.

Some (modern) central offices send automatically a date and time string and request the ID of the teletype by sending '&#x2720;'.

The user can end the call by pressing the button 'ST' at any time.

---

## &#x2720; WRU (Wer da?)

> Note: 'WRU' is the english short form of 'Who are You'

<img src="img/TW39WRU.png" width="554px">

On an established connection, every side can send the '&#x2720;' character and the remote machine responds automatically with its ID in text form. The ID is coded in [Baudot-Murray-Code](P_BMC).

The user can press the button '&#x2726;' to send the ID of his own machine.

