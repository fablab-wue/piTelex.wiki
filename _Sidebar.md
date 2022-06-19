<img src="img/piTelexLogo80.png" width="80px">

## [PiTelex Wiki Start Page](Home)

### Hardware

* [Electronic for __TW39__ Current-Loop](HW_ILoop)
  * [Power for Current-Loop](HW_ILoop_Power)
* [Electronic for __ED1000__](HW_ED1000)
* [Electronic for __V.10__](HW_V10)

### Software

* [Overview](SW)
<!--
* __Modules:__
  * [MCP](SW_DevMCP)
    Handling common tasks
  * [Screen](SW_DevScreen)
    Type and display on screen
  * [Log](SW_DevLog)
    Log to file
  * [CH340TTY](SW_DevCH340TTY)
    USB serial interface
  * [RPiTTY](SW_DevRPiTTY)
    RPi GPIO interface
  * [ED1000](SW_DevED1000)
    Sound card interface
  * [ITelexClient](SW_DevITelexClient)
    i-Telex dial out
  * [ITelexSrv](SW_DevITelexSrv)
    i-Telex dial in
  * [News](SW_DevNews)
    News crawler
  * [IRC](SW_DevIRC)
    IRC client
  * [Eliza](SW_DevEliza)
    Fun Therapist -->
* [Installation](SW_Install)
* [Configuration](SW_Config)
  * [Command line parameters](SW_ConfigCmdLine)
  * [Configuration File](SW_ConfigJSON)
    * [Summary of Config Params](SW_ConfigParams)

### Build Examples

* __TW39__ (current loop)
  * [as Compact USB](Example_USB) (PC)
  * [with Raspberry Pi GPIO](Example_RPi)
      * [in a CCU (FSG) with RPi](Example_FSG)
* __ED1000__ (FSK modulation)
  * [with USB sound card](Example_ED1000)
* __V.10__ (TeKaDe FS200)
  * [with CH340](Example_V10) (Win.PC)
  * [with Raspberry Pi GPIO](Example_V10RPi)

### Additional Information

* [Pinouts](A)
* [Baudot-Murray-Code](P_BMC)
* [TW39 / TWM Transmission](P_TW39)
* [ED1000 Transmission](P_ED1000)
  * [Frequency Shift Keying](P_ED1000_FSK)