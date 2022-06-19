<img src="img/Header.JPG" width="1024px">

# <img src="img/piTelexLogo80.png" width="40px">- piTelex

**Control a historic Telex device with a Raspberry Pi (or PC) in Python 3.**

The goal is to connect a historic telex device (teletype) with [TW39 protocol](P_TW39) or [ED1000 protocol](P_ED1000) to a modern Windows/Linux-PC via USB and/or a Raspberry Pi (via GPIO) with minimal hardware.

One part of the project is the hardware to adapt the [current loop](HW_ILoop) for TW39 to modern logic level ports; the same for [ED1000](HW_ED1000).
As side effect teletypes with [V.10 interface](HW_V10) (like TeKaDe FS200 / FS220) can also be connected via USB-adapter or via Raspberry GPIO and handled by the software.

The other part is the Python [software](SW) to send and receive the serial data (50 baud, 5 data-bits) and decode the "[Baudot-Murray-Code](P_BMC)" character set (also called "CCITT-2" or "ITA2") to ASCII.

Now that the TTY hardware devices can be connected and controlled, it is time to connect the machines to the outer world.

Several software modules provide connection with other [i-Telex](https://www.i-telex.net) devices, IRC or Twitter Servers as well as local services (local typing and printing, logging, archiving and so on).

---

### Typical and tested teletype combinations:

| Computer | Hardware | Protocol | SW-Module | Description |
| :--- | :--- | :--- | :--- | :--- |
| PC-Linux,<br>PC-Windows | CH340 USB-Serial-Adapter TTL<br>+ [I-Loop-Electronic](HW_ILoop) | [TW39](P_TW39) | [CH340TTY](SW_DevCH340TTY) | for mechanical teletypes
| RPi | CH340 USB-Serial-Adapter TTL<br>+ [I-Loop-Electronic](HW_ILoop) | [TW39](P_TW39) | [CH340TTY](SW_DevCH340TTY) | for mechanical teletypes
| RPi  | GPIO on RPi<br>+ [I-Loop-Electronic](HW_ILoop) | [TW39](P_TW39) | [RPiTTY](SW_DevRPiTTY) | for mechanical teletypes
| PC-Linux,<br>PC-Windows | CH340 USB-Serial-Adapter V.24<br>+ [V.10-Cable](HW_V10) | V.10 | [CH340TTY](SW_DevCH340TTY) | for TeKaDe FS200 / FS220
| PC-Linux,<br>PC-Windows | USB-Sound-Card<br>+ [ED1000-Electronic](HW_ED1000) | [ED1000](P_ED1000) | [ED1000](SW_DevED1000) | for (more) modern electronic teletypes<br>*IN DEVELOPMENT*

RPi: Raspberry Pi (at least Zero W) with Raspian image

### Connection from/to Outer Space

| Type | Protocol | SW-Module | Description |
| :--- | :--- | :--- | :--- |
| [i-Telex]( https://www.i-telex.net/) | TCP/IP | [ITelexClient](SW_DevITelexClient)<br>[ITelexSrv](SW_DevITelexSrv) | i-Telex-protocol (baudot) and ASCII
| Telnet | TCP/IP | [ITelexSrv](SW_DevITelexSrv) | *Now part of i-Telex-Server*
| Screen | Keyboard + Monitor | [Screen](SW_DevScreen) | for testing and debugging
| IRC | | [IRC](SW_DevIRC) | IRC Severs
| News | File based | [News](SW_DevNews) | RSS Servers
| Twitter | | [Twitter]/SW_Twitter]| in development

---

## Build Examples

### TW39 Compact USB Interface

<img src="img/USB.JPG" width="160px">

 * [Example with TW39 Compact USB Interface](Example_USB)

### TW39 Raspberry Pi Interface

<img src="img/RPiTW39.JPG" width="160px">

 * [Example with Raspberry Pi](Example_RPi)

### V.10 Interface for TeKaDe FS200Z / FS220Z

<img src="img/V.10.JPG" width="160px">

* [Example with V.10](Example_V10)

### ED1000 Interface

<img src="img/ED1000SC.JPG" width="160px">

* [Example with ED1000](Example_ED1000)
