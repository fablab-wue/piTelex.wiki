# Raspberry Pi in a control device / replacing a control device (FSG)

If you do not have a CCU (FSG) or your CCU is defective, it is also possible to mimic/replace the CCU behaviour via piTelex in a special mode, so that you can connect a current loop teleprinter directly to piTelex and use it with full CCU functionality.

## Hardware

* The relay for switching the loop polarity is replaced by a power relay switching the mains power for the teletype (230 volts).

* Furthermore, three additional pushbuttons, connected from the RPi's GPIO to GND, take over the functionality of `AT`, `ST` and `LT` buttons of the CCU. 

* The state of the CCU can be indicated via the LEDs `LED_A` (line active), `LED_WB` (ready to dial, "**W**ähl**B**ereit"), `LED_LT` (local mode), which are connected from RPi GPIO pins to GND with a series resistor of 1kOhm. 

* ALternatively you may concentrate all that to a minimalistic single pushbutton `1T` which will cycle through the states, and one dual color LED `LED_status_R`(red terminal) and `LED_status_G`(green terminal). 

* If you want to dial via number switch, connect the nsi/nsr contacts between a pin `pin_number_switch` of the RPi and Ground (0V).

> [!IMPORTANT]
> For the current loop power supply, a voltage of about 24V= will be sufficient, because we only have to feed the TTY's receiver coil which normally needs about 15V= at 40mA. There is no CCU  with considerably higher resistance. 
>Higher supply voltages result in unnecessary high power losses in the control circuit, which requires more cooling.
## Software

See [TW39 Raspberry Pi](Example_RPi)

`telex.json` has to reflect the missing CCU, and must configure piTelex for this special mode.
This is done by modifying the `RPiTTY` device enries a bit and, most important, activating the `RPiCtrl` device which allows to specify the pushbuttons and LEDs mentioned above. For Details see [SW_DevRPiCtrl](SW_DevRPiCtrl)



### Example 1
Here piTelex is installed in the gutted housing of a defective original CCU unit. Number switch and buttons are still used to control piTelex.
This example uses the same piTelex hardware as the example "[TW39 Raspberry Pi](Example_RPi)" except using a SSR for power switching.

<img src="img/FSG1.jpg" width="645px">

<img src="img/FSG2.jpg" width="320px">
<img src="img/FSG5.jpg" width="320px">
<img src="img/FSG7.jpg" width="320px">
<img src="img/FSG6.jpg" width="320px">
<img src="img/FSG3.jpg" width="320px">
<img src="img/FSG4.jpg" width="320px">

The FL/A connector is soldered on the Raspberry Pi Zero W to connect an external antenna - a metal case is not WLAN-friendly.

##### Power

Two industrial power supplies are added to source 5 volt for the RPi and 24 volt for the current loop.

##### Pin Connection for RPi

* TXD = Pin 11 (GPIO 17)
* RXD = Pin 13 (GPIO 27)
* Number Switch = Pin 31 (GPIO 6)
* AT-Button = Pin 24 (GPIO 8)
* ST-Button = Pin 26 (GPIO 7)
* Show Sign = Pin 15 (GPIO 22) over NPN-transistor to 24 volts
* GND = Pin 6 and/or 9, 14, 20, 25, 30, 34, 39
* 5V = Pin 2 or 4

> *Note: All buttons/switches connected to GND*

> *Note: These are the default pins. Other combinations can be set in `telex.json` file.*

### RPi Pinout

<img src="img/RPiPinout.png" width="310px">

### Interface Connection

<img src="img/piTelexPCB.png" width="500px">

### Example 2

This is a fully DYI solution with a custom circuit layout. The ULN driver IC has been replaced by a few cheap BC337 and some resistors. TIP50 isn't really needed, transistor types with lower U_CEmax values will do (we just have 25V as loop voltage...).

Power supply uses two industrial hybrid modules, one provides 5V for the logic and the other one delivers 24V loop voltage. This solution has significantly less power loss and stays therefore cooler than a linear 7805 to reduce 24V to 5V but is in fact a bit more expensive. There are many ways to Rome...

The number switch is taken from an old phone. NSI and NSR are used to form the dial impulses, NSA is unused.

The pushbuttons contain built in LEDs which are assigned as follows:


|button|LED|
|------|---|
|`AT`| `LED_WB`|
|`ST`| `LED_A`|
|`LT`| `LED_LT`|

![DSCF1654](https://github.com/fablab-wue/piTelex/assets/74686345/a1faad78-b6bd-4a71-bab5-05857e17751b)![DSCF1655](https://github.com/fablab-wue/piTelex/assets/74686345/66593ecb-235e-4a9b-839e-f3e833bda20a)

#### Schematics
![pitelex](https://github.com/fablab-wue/piTelex/assets/74686345/560c03b7-abcc-4dcd-a2e5-eb860b24f034)

#### Sections `RPiTTY`and `RPiCtrl`of `telex.json`:
(used pins are not always standard...)

```JSON
    "RPiTTY": {
      "type": "RPiTTY",
      "enable": true,
      "pin_txd": 27,
      "pin_rxd": 17,
      "inv_rxd": false,
      "pin_relay": 6,
      "inv_relay": false,
      "pin_number_switch": -1, # we use the definition in RPiCtrl, therefore deactivate it here
      "baudrate": 50,
      "coding": 0,
      "loopback": true,
      "use_observe_line": false 
    },
    "RPiCtrl": {
      "type": "RPiCtrl",
      "enable": true,
      "pin_number_switch": 5,
      "inv_number_switch": false,
      "pin_button_1T": 0, # we use explicit AT,ST,LT buttons
      "pin_button_AT": 25,
      "pin_button_ST": 7,
      "pin_button_LT": 8,
      "pin_LED_A": 23,
      "pin_LED_WB": 24,
      "pin_LED_LT": 16,
      "pin_LED_status_R": 0, # unused
      "pin_LED_status_G": 0, # unused
    },
```

