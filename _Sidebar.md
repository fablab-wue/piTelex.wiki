<img src="img/piTelexLogo80.png" width="80px">

## [piTelex Wiki Start Page](Home)




### Software

* [Overview](SW)
* [Installation](SW_Install)
* [Configuration](SW_Config)
  * [Command Line Arguments](SW_ConfigCmdLine)
  * [Configuration File](SW_ConfigJSON)
  * [Devices](SW_Modules)
  * [Initial Setup](SW_ConfigInitial)
  * [Summary of Config Params](SW_Config_Params)
* [Logging](SW_DebugLog)
* [Debugging tips](SW_Debug)
* [Auto Start at Boot](SW_AutoStart)



### Hardware

* [Overview](HW)
* [Electronics for __TW39__ Current Loop](HW_ILoop)
  * [Power supply for Current Loop](HW_ILoop_Power)
* [Electronics for __ED1000__](HW_ED1000)
* [Electronics for __V.10__](HW_V10)
* [SEU-M Board](https://github.com/fablab-wue/MicroTelex/wiki/Electronic_SEU-M)
* [PCB Layouts](HW_PCB)



### Using piTelex

* __Local use__
  * [First test: Local mode](SW_LocalMode)
  * [piTelex' internal command line interface](SW_CmdLine)
  * [Punch human readable tapes](SW_FontMode)
* __i-Telex__
  * [Overview](ITelex_Overview)
  * [Sending telexes](SW_ITelex_TX)
  * [Receiving telexes](SW_ITelex_RX)
  * [Circumvent DS-Lite restrictions](SW_DSLite)
* __Advanced Topics__
  * [Setting up a news ticker via News device](SW_RSS-feed)
  * [Setting up a news ticker via RSS device](SW_DevRSS)
  * [Print predefined texts](SW_TextBlocks)
  * [Multiple piTelex Instances](SW_MultipleInstances)
  * [E-Mail notification for new telex](SW_NotifyMail)
  * [Switching mains for the teletype](SW_MainsPower)

* __Tips, Tools & Gadgets__
  * [Acccess SD-Card from Windows](SW_WinSDcard)
  * [Show INET Address in Console](SW_ShowNetAddr)
  * [Off-button for RPi](SW_OffButtonRPi)
  * [RPi undervoltage problems](SW_RPi_armboost)
  * [Manual Type Simulator](SW_HandTypeSimulator)
  * [Automatic translation of incoming messages](SW_DevBabelfish)



### Build Examples

* __TW39__ (current loop)
  * [with USB<->TTL Adapter (CH340)](Example_USB)
  * [with RPi GPIO, driving a CCU (FSG)](Example_RPi)
  * [with RPi GPIO, without a CCU (FSG)](Example_FSG)
* __ED1000__ (FSK modulation)
  * [with USB sound card](Example_ED1000)
* __V.10__ (TeKaDe FS200, FS220)
  * [with USB<->RS232 Adapter (CH340)](Example_V10)
  * [with RPi GPIO (low cost)](Example_V10RPi)
  * [with RPi GPIO and MAX232](Example_V10RPiV2)
  * [FS200Z/FS220Z Short HOWTO](HOWTO_FS200)

* __SEU-M-board based__
  * [with Austrian AGT](Example_SEU-M_OeAGT) (Ö-AGT, current loop)
  * [as replacement for SEU-B card inside LO2000, LO2001, LO3000](Example_SEU-M_LO2000)



### Additional Information

* [Pinouts](A)
* [Baudot-Murray-Code](P_BMC)
* [TW39 / TWM Transmission](P_TW39)
* [ED1000 Transmission](P_ED1000)
  * [Frequency Shift Keying](P_ED1000_FSK)
* [State Machine concept](SW_DevMCP)
