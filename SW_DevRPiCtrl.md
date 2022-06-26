# Device Module "RPiCtrl"

## Module Information

### System

| System | Comments |
| --- | --- |
| RPi | All boards with Raspbian
| PC Linux | n/a
| PC Windows | n/a
| Mac | n/a

### Dependencies

| Python<br>Module | Install | Anaconda |
| --- | --- | --- |
| pigpio | pip install pigpio | conda install pigpio

### Command Line Arguments

None.

### Config File Parameter


|Parameter| Default | Type/Range | Description|
|---------|---------|------------|------------|
|pin\_number\_switch|0|number|GPIO# of pin connected to number switch of CCU; if 0, use kbd dialling
|inv\_number\_switch|true|false / true|If true, use inverted signal on pin
|pin\_button\_AT|0|number|GPIO# of button AT (optional) Button connects to GND
|pin\_button\_ST|0|number|GPIO# of button ST (optional) Button connects to GND
|pin\_button\_LT|0|number|GPIO# of button LT (optional) Button connects to GND
|pin\_button\_1T|0|number|GPIO# of Single button (optional), press button 1T repeatedly to cycle through states Offline,  Active, WB
|||||
|pin\_LED\_A|0|number|GPIO# of LED indicating state „A“ ; LED connects to GND (1kOhm in series!)
|pin\_LED\_WB|0|number|GPIO# of LED indicating state „WB“ ; LED connects to GND  
|pin\_LED\_WB\_A|0|number|GPIO# of LED indicating state „WB\_A“  ; LED connects to GND (1kOhm in series!)
|pin\_LED\_status\_R|0|number|GPIO# of RED status LED ; LED connects to GND  (330Ohm in series!)
|pin\_LED\_status\_G|0|number|GPIO# of GREEN status LED ; LED connects to GND  (330Ohm in series!)
|||||
|pin\_power|0|number|GPIO# of pin used to switch off teletype power for power saving
|inv\_power|false|false / true|If true, use inverted signal on pin
|||||
|pin\_button\_U1|0|number|GPIO# of button user1 (optional) Button connects to GND
|text\_button\_U1|"RY"|string|text to print if button user1 is pressed
|pin\_button\_U2|0|number|GPIO# of button user2 (optional) Button connects to GND
|text\_button\_U2|"RYRY ... RY"|string|Text associated with button user2
|pin\_button\_U3|0|number|GPIO# of button user3 (optional) Button connects to GND
|text\_button\_U3|"#" |string|Text associated with button user3
|pin\_button\_U4|0|number|GPIO# of button user4 (optional) Button connects to GND
|text\_button\_U4|"@"|string|Text associated with button user4

## Description

This module is only useful when running PiTelex on  a RPi, and contains no hardware driver like RPiTTY; in fact, it enables the use of several GPIO-pins of the RPi for extended control.

Especially when using piTelex without a CCU, its functions (and UI) must be replicated by piTelex. This module provides you with the required features.

To make use of its functions, create a device entry in the config file (Default: RPiCtrl) that points to this module and enable it.


* `pin_button_[AT|ST|LT]`: Pressing pushbuttons connected from these pins to ground will switch piTelex to the corresponding state:
  AT to start an outgoing call, ST to end a connection, LT to enter local mode.

* If dialing with number switch, it can be connected to `pin_number_switch`.
  > Hint: Set `pin_number_switch` of module RPiTTY to -1 in this case.

* `button_1T` is a special variation of the above buttons. Pressing it repeatedly will cycle through the states AT,ST,LT,off

* `pin_LED_[WB|A|WB_A]` allow to connect LED's for signalisation of the respective states 

   * WB - ready to dial ("Wählbereitschaft")
   * A  - Active (Connected or in local mode)
   * WB_A - LED lit in states A and WB


* `pin_LED_status_[R|G]` are meant to connect to a dual LED (red/green) which delivers more detailed information about piTelex' states by combination of different brightness levels of the two LED colors. 

> Hint: All LED's must have a resistor of 500-1000 ohms in series, depending on the LED type.

* `pin_button_U[1..4]` Allow you to create hardware shortcut buttons. Pressing pushbuttons connected from these pins to ground will output the corresponding text defined in `text_button_U[1..4]`.




## Implementation

TODO