## Software configuration

In general, the software has to be started from the directory it lives in. On Unix'ish systems, this is usually `$HOME/piTelex` (with `$HOME as the home directory of the logged in user).

To start piTelex, change to this directory and run the main routine `telex.py`:

    cd  ~/piTelex
    ./telex.py [args]

`telex.py` has several command line args, which can be used to control a coarse subset of the possible configuration options. Fine grained configuration is done via the central configuration file, which defaults to 

    ./telex.json

All arguments are optional. If the settings in `telex.json` are correct and sufficient, no additional command line args are necessary. 
If neither the configuration file is existent (or cannot be accessed/read) nor command line parameters are given, piTelex tries to use some built in defaults (good luck wit this ...)

Both configuration options are discussed in detail below.


### piTelex Arguments 

##### Teletype interfaces

    | arg (short form) | arg (long form) | Description                                        | default | See also                       |
    |------------------|-----------------|----------------------------------------------------|---------|--------------------------------|
    |        -G        | --RPiTW39       | enable GPIO on RPi with TW39 teletype              | false   | [RPiTTY](SW_DevRPiTTY)         |
    |        -C        | --RPiCtrl       | enable RPi button controls and LEDs                | false   | [RPiCtrl](SW_DevRPiCtrl        |
    |        -X        | --terminal
    [R
    

|
| Environment / Hardware | args | args (long) | Documentation |
| --- | --- | --- | --- |
| RPi with piTelex-board | `-G` | `--RPi-TW39` | [RPiTTY](SW_DevRPiTTY)
| with USB-Serial-Adapter (without dialing) | `-Y TTY` | `--tty TTY` | [CH340TTY](SW_DevCH340TTY)
| with USB-Serial-Adapter to TW39 (pulse dial) | `-W TTY` | `--tty-TW39 TTY` | [CH340TTY](SW_DevCH340TTY)
| with USB-Serial-Adapter to TWM (keypad dial) | `-M TTY` | `--tty-TWM TTY` | [CH340TTY](SW_DevCH340TTY)
| with USB-Serial-Adapter to V.10 | `-V TTY` | `--tty-V10 TTY` | [CH340TTY](SW_DevCH340TTY)
| with USB-Sound-Card to ED1000 | `-E` | `--audio-ED1000` | [ED1000](SW_DevED1000)

##### Gateway to Outside World

| Gateway | args | args (long) | Comments |
| --- | --- | --- | --- |
| i-Telex | `-I PORT` <br>`-I 0` | `--i-Telex PORT`<br>`--i-Telex 0` | for [Client](SW_DevITelexClient) and [Server](SW_DevITelexSrv) at port *PORT*<br>for [Client](SW_DevITelexClient) only
| Telnet | - | - | *Now part of i-Telex-Server in ASCII mode*
| IRC | `-C` | `-IRC` | TODO [IRC](SW_DevIRC)
| News | `-N FOLDER` | - | TODO [News](SW_DevNews)
| Eliza Chat Bot | `-Z` | `--eliza` | [Eliza](SW_DevEliza) - for demonstration and fun

##### More Args

| Option | args | args (long) | Comments |
| --- | --- | --- | --- |
| ID | `-k ID` | `--idID`<br>`--KG ID` | If your teletype has no ID-generator ('Kennungsgeber') you can add  this option to respond a given ID on WRU requests.
| Log to file | `-L FILE` | `--log FILE` | If you want to log all incoming and outgoing characters you can add this option.
| Save args | `-s` | `--save` | To save all args to txConfig.json file you can add this option. After that you don't have to type args at telex start.

##### Properties

With the arguments above only a subset of program and module properties can be set!

Use args to choose the base type of interface and gateway with default properties. With adding the arg `-s` all (default) properties are written to file `txConfig.json`.

With entries in this file the args are not longer needed. At next time start the program `telex.py` without any args - unless you want to add/overwrite a feature.

The properties in file `txConfig.json` can be changed with an editor of your choice.


TODO
