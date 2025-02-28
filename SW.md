# Software

## Overview
piTelex software is completely written in Python and should therefore run on several platforms. Whereas the main target system is a RaspBerry pi running Raspberry Pi OS, the software can also be run on a PC running Windows or Linux. 

<img src="img/SW_Modules.png" width="1330px">

## Modules
The software is built up from modules which serve different tasks. Besides the central management module [MCP](SW_DevMCP) which contains the state machine and coordinates the other selected modules, there are three groups of modules:

* The first group is needed to connect to the physical typewriter via it's individual transmission protocol. These are:
    * [CH340TTY](SW_DevCH340TTY) to connect a TTY using TW39 protocol via USB-Adapter with CH340 chip  
    * [RPiTTY](SW_DevRPiTTY) to connect a TTY using TW39 or V.10 protocol via Raspberry Pi and GPIO lines
    * [ED1000](SW_DevED1000) to connect a TTY using ED1000 protocol via SoundCard
    * [terminal](SW_DevTerminal) to connect POS devices

Each piTelex installation must enable one of these modules in order to communicate with the TTY. Depending on the TTY type, it is also necessary to build a matching hardware interface between piTelex and the TTY. Details can be found in the [hardware section](https://github.com/fablab-wue/piTelex/wiki/HW) of the wiki.

* The second group establishes connections to "the outside world":
    * [Screen](SW_DevScreen) Allows bidirectional typing and control of the TTY from a computer's terminal screen 
    * [ITelexClient](SW_DevITelexClient): Client for i-Telex protocol (needed for outgoing i-Telex connections)
    * [ITelexSrv](SW_DevITelexSrv): Server for i-Telex and Telnet protocol (for incoming i-Telex connections)
    * [News](SW_DevNews) to print files provided by third party software, e.g. (but not limited to) RSS-feeds
    * [RSS](SW_DevRSS) is a compact client to print messages from RSS channels
    * [IRC](SW_DevIRC) to connect to IRC servers
<!--    * [Twitter](SW_DevTwitter) to handle twitter channels -->

At least one of them must be enabled; depending on your needs you may enable additional modules.  
For an i-Telex station, usually at least `Screen`, `ITelexSrv`, `ITelexClient` are needed

* Besides the above modules, there are some miscellaneous utility modules:
    * [Eliza](SW_DevEliza) a fun therapist which poses questions and handles answers in a funny(?) manner
    * [Log](SW_DevLog) provides logging to a file
    * [Archive](SW_DevArchive) to archive all incoming and outgoing messages in a separate subdirectory
    * ...

The main program `telex.py` starts and coordinates the software modules as configured in the configuration file and by commandline arguments.

How to install the software on different platforms is explained in the [software section](https://github.com/fablab-wue/piTelex/wiki/SW) of the wiki.

How to enable or disable modules and configure their properties is described in section [Configuration](SW_Config).

<!--

## Modules


<img src="img/SW_Modules.png" width="1330px">

### Device Modules

For more information on single module click on the link in the table.

| Module | Description | System | State |
| :--- | :--- | --- | --- |
  | [MCP](SW_DevMCP) | Handling common tasks | all | RC
  | [Screen](SW_DevScreen) | Type and display on screen | PC-W, PC-L | RC
 | [Log](SW_DevLog) | Log to file | all | RC
  | [Terminal](SW_DevTerminal) | TODO | all (USB, RS232) | RC
  | [CH340TTY](SW_DevCH340TTY) | TODO | all (USB) | RC
  | [RPiTTY](SW_DevRPiTTY) | TODO | RPi | RC
  | [ED1000](SW_DevED1000) | TODO | PC-W, PC-L | ALPHA
  | [ITelexClient](SW_DevITelexClient) | Client for i-Telex protocol | all | BETA
  | [ITelexSrv](SW_DevITelexSrv) | Server for i-Telex and Telnet protocol | all | BETA
  | [News](SW_DevNews) | TODO | all | ALPHA
   | [IRC](SW_DevIRC) | TODO | all | planned
  | [Eliza](SW_DevEliza) | TODO | all | RC

---

## State Machine

The internal states are controlled by escape sequences. 

| ESC | Description |
| --- | --- |
| AT | User start outgoing call
| ST | User stop outgoing call
| LT | User set to Locale mode
| A | Connected
| Z | Disconnected
| WB | Begin dialing
| #&lt;number&gt; | Dialing is finished, request IP-address, connect
--> 