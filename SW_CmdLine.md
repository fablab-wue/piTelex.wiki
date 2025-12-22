# Command line interface 
piTelex provides a small funny internal command line interface which gives you access to the commands listed below. 

### Start the interface...

+ by entering the command `<ESC>cli<ENTER>` at the terminal (module [screen](SW_DevScreen))<br>
  _Input rule for the commands:_ `cmd<ENTER>`

or 

+ by dialing '009' at the teleprinter / CCU<br>
  _Input rule for the commands:_ `cmd<CR><LF>`

### Available commands:

<!--
| cmd | Description|
|-----|------------|
| whoami | prints "pitelex-cli"
| wru | prints software answerback, if configured |
| debug | prints configured debug level (deprecated)|
| ping | prints "pong" |
| ip | prints IPV4-address and hostname |
| port | prints configured i-telex port |
| dev | prints the names of the enabled devices and the associated software modules |
| exit | prints "bye", leaves the cmdline interface and turns the teleprinter off|
|||
|      | **Linux only commands** |
| ipx | prints IP information
| cpu | prints cpu load
| mem | prints memory usage
| disk | prints disk usage
| uptime | prints uptime since last reboot
| w | lists logged in users
-->

<pre>
  HELP, ?        - show this help
  CPU            - show CPU load
  DEV, DEVICES   - list enabled devices
  DISK           - show root filesystem usage
  IP             - list local interfaces and IPv4 addresses
  IPX            - show external (WAN) IPv4 address
  KG, WRU        - show WRU ID
  LUPD           - linux system update (apt-get update/upgrade)
  MEM            - show memory usage
  PING           - ping 8.8.8.8, (4 packets)
  PORT           - show i-Telex port (if configured)
  TUPD           - piTelex update from GitHub (stable)
  TUPD-T         - piTelex update from GitHub (testing)
  UPTIME         - show system uptime
  W              - show logged in users
  WHOAMI         - identify this CLI
  WLAN           - scan WLAN networks (requires sudo password)
  WPS            - connect WLAN via WPS (requires sudo password)
  REBOOT         - reboot system (requires sudo password)
  SHUTDOWN       - shutdown system (requires sudo password)
  EXIT           - exit CLI
</pre>  
