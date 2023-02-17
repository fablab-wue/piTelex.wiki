# Command line interface 
piTelex provides a small command line interface. It can be reached

1. by entering the command `cli` at the terminal (module [screen](SW_DevScreen))
1. by dialing '009'

This gives you access to the commands listed below. At the teleprinter, each command is entered by a `<CR><LF` combination.

| cmd | Description|
|-----|------------|
| whoami | prints "pitelex-cli"
| wru | prints software answerback, if configured |
| debug | prints configured debug level (deprecated)|
| ping | :-) |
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
