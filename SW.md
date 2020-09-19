# Software

For Installation see [SW_Install](SW_Install)

TODO...

---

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
