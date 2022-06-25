# Device Module "RPiTTY"
TODO...

## Module Information

### System

| System | Comments |
| --- | --- |
| RPi | All boards with Raspian
| PC Linux | -
| PC Windows | -
| Mac | -

### Dependencies

| Python<br>Module | Install | Anaconda |
| --- | --- | --- |
| pigpio | pip install pigpio | conda install pigpio

### Command Line Arguments

    -G
    --RPiTTY

### Config File Parameter

| Param | Default | Description |
| :--- | --- | :--- |
| baudrate | 50 |
| bytesize | 5 |
| stopbits | 1.5 |
| pin_txd | 17 |
| pin_rxd | 27 |
| pin_fsg_ns | 6 | connected to rxd
| pin_rel | 22 |
| pin_dir | 11 |
| pin_oin | 10 |
| pin_opt | 9 |
| pin_sta | 12 |
| inv_rxd | False |
| inv_txd | False | not implemented yet
| uscoding | False |
| loopback | True |

|Parameter| Default | Type/Range | Description|
|---------|---------|------------|------------|
|mode|"TW39"|"TW39" / "V10"|TW39 for all TTY‘s with high voltage current loop; V10 for machines with V.10 interface (mainly TeKaDe FS200 / FS220)
|baudrate|50|38 ... 50 … 200|Baud rate
|bytesize|5|5 … 8|# of databits
|stopbits|1.5|1 / 1.5 / 2|# of stopbits
|pin\_txd|17|number|GPIO# of TX-Data pin
|inv\_txd|false|false / true|If true, use inverted signal on TX-Data pin, not possible with PIGPIO
|pin\_dir|0|number|GPIO# of DIR pin. This pin is set to 1 on transmitting each byte for hardware loopback supression
|pin\_rxd|27|number|GPIO# of RX-Data pin
|inv\_rxd|false|false / true|If true, use inverted signal on RX-Data pin
|pin\_relay|22|number|GPIO# of relay coil pin; in non-FSG mode used to switch the line power of the teletype; in FSG mode, relay is used to alter the polarity of the current loop when a connection is established; see corresponding hardware description
|inv\_relay|false|false / true|If true, use inverted signal on pin
|pin\_power|0|number|GPIO# of pin used to switch off current loop
|inv\_power|false|false / true|If true, use inverted signal on pin
|pin\_number\_switch|6|number|GPIO# of pin connected to the number switch; typically wired to pin\_rxd. Use -1 if pin\_number\_switch in module RPiCtrl is used
|pin\_fsg\_ns|6|number|GPIO# of pin connected to the number switch; typically wired to pin\_rxd, deprecated
|inv\_number\_switch|false|false / true|If true, use inverted signal on pin
|use\_observe\_line|true|false / true|If true, monitor *pin\_observe\_line* for state changes of >0,5s
|pin\_observe\_line|[pin\_rxd]|number|GPIO# of pin to observe
|inv\_observe\_line|[inv\_rxd]|false / true|If true, use inverted signal on pin
|coding|0|0,1,2,3|0:ITA2=CCITT2, 1:US, 2:MKT2, 3:ZUSE (see txCode.md) 
|loopback|true|false / true|if true, sent characters are removed from receive buffer
|timing\_rxd|false|false / true|?
|WB\_pulse\_length|40|number|set length of WB pulse in milliseconds
|double\_WR|false|false / true|if true, add an extra \<CR\> to give the old machines more time to move to the start of the line


## Description

The build in UART of the RPi can’t handle 50 baud.

The correct timing can be formed jitter-free with the library “PiGPIO”. Receiving can be handled by asynchronous callbacks implemented in this library. With this also a Linux based computer like the RPi can handle precise and reliable timings.

## Implementation

TODO