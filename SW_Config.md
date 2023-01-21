## Software configuration

In general, the software has to be started from the directory it lives in. On Unix'ish systems, this is usually `$HOME/piTelex` (with `$HOME as the home directory of the logged in user).

To start piTelex, change to this directory and run the main routine `telex.py`:

    cd  ~/piTelex
    ./telex.py [args]

`telex.py` has several [command line args](SW_ConfigCmdLine), which can be used to control a coarse subset of the possible configuration options. Fine grained configuration is done via the central [configuration file](SW_ConfigJSON), which defaults to 

    ./telex.json

All command line arguments are optional. If the settings in `telex.json` are correct and sufficient, no additional command line args are necessary. 
If neither the configuration file is existent (or cannot be accessed/read) nor command line parameters are given, piTelex tries to use some built in defaults (good luck with this ...)
Both configuration options are discussed in detail in the sections below:

Configuring piTelex by [command line parameters](SW_ConfigCmdLine) and by [configuration file](SW_ConfigJSON)

These pages deliver a lot of details which might be confusing at first glance. But they also give a good picture of the concepts and great flexibility of the system. For your first practical configuration steps you might - ideally **after** reading the aforementionned pages :-) - follow this [Initial Configuration guide](SW_ConfigInitial) as a starting point.


<!--


### piTelex Arguments 

#### Teletype interfaces
| arg<br>short| arg<br>long      | Description                                                 | default | See also                       |
|-------------|------------------|-------------------------------------------------------------|---------|--------------------------------|
| `-G`        | `--RPiTW39`      | enable GPIO on RPi <br>with TW39 teletype                   | `false` | [RPiTTY](SW_DevRPiTTY)         |
| `-C`        | `--RPiCtrl`      | enable RPi button controls and LEDs                         | `false` | [RPiCtrl](SW_DevRPiCtrl        |
| `-X <TTY>`  | `--terminal <TTY>`| use serial terminal device (8-bit ASCII)                    | `none`  | [Terminal](SW_DevTerminal)     |
| `-Y <TTY>`  | `--tty <TTY>`    | use CH340 USB adapter <TTY> <br> with teletype w/o dialling | `none`  | [CH340TTY](SW_DevCH340TTY)     |
| `-W <TTY>`  | `--ttyTW39 <TTY>`| use CH340 USB adapter <TTY> <br> with TW39 teletype (pulse dial) | `none`| [CH340TTY](SW_DevCH340TTY)     |
| `-M <TTY>`  | `--ttyTW39 <TTY>`| use CH340 USB adapter <TTY> <br> with TWM teletype (keypad dial) | `none`| [CH340TTY](SW_DevCH340TTY)     |
| `-V <TTY>`  | `--ttyV10 <TTY>` | use CH340 USB adapter <TTY> <br> with V.10 teletype (FS220,FS200)| `none`| [CH340TTY](SW_DevCH340TTY)     |
| `-E`        | `--audioED1000`  | enable USB sound card <br> with ED1000 teletype             | `false` | [ED1000](SW_DevED1000)         |
|             | `--noscreen`     | disable screen I/O                                          | `true`  | [Screen](SW_DevScreen)         |


#### Gateways to the Outside World

| arg<br>short| arg<br>long       | Description                                                 | default | See also                       |
|-------------|-------------------|-------------------------------------------------------------|---------|--------------------------------|
| `-I <port>` | `--iTelex <port>` | enable i-Telex client (and server if `<port>` > 0)          | `-1`    | [RPiTTY](SW_DevRPiTTY)         |
| `-N <path>` | `--news <path>`   | enable newsticker (news in folder `<path>`)                 | `none`  | [News](SW_DevNews)             |
| `-T <twa>`  | `--twitter <twa>` | enable twitter client (access details in `<twa>`, see docs) | `none`  | [Twitter](SW_DevTwitter)       |
| `-C <chan>` | `--IRC <chan>`    | enable IRC Client with channel `<chan>`                     | `none`  | [IRC](SW_DevIRC)               |
| `-R <templ>`| `--REST <templ>`  | enable REST client with Template `<templ>`                  | `none`  | [REST](SW_DevREST)             |

#### Further options

| arg<br>short| arg<br>long       | Description                                                 | default | See also                       |
|-------------|-------------------|-------------------------------------------------------------|---------|--------------------------------|
| `-Z`        | `--eliza`         | enable Eliza chat bot                                       | `false` | [Eliza](SW_DevEliza)           |
| `-A`        | `--archive`       | enable archive module                                       | `false` | [Archive](SW_DevAchive)        |
| `-S`        | `--shellcmd`      | enable dictionary of shellcommands                          | `false` | [ConfigFile](SW_DevJson)       |
| `-L <file>` | `--log <file>`    | Log all incoming and outgoing <br>characters to `<file>`        | `none`  | |
| `-d <level>`| `--debug <level>` | turn on debugging at`<level>`                               | `0`     | deprecated                     |
| `-c <file>` | `--config <file>` | set name of central confguration file                       | `./telex.json` | [ConfigFile](SW_DevJson)|
| `-k <id>`   | `--id <id>`<br>`--KG <id>` | set machine id ("Kennungsgeber")<br>leave empty to use Hardware ID| `none`     |                       |
| ``          | `--id-replace-always` | use software id (set with `-k`) <br>if hardware id not available or<br>teleprinter has no answerback unit | `false` |                            |
| ``          | `--errorlogpath <path>`| specify path of errlog directory                           | `./` |       |
| `-q`        | `--quiet`         | disable status messages to stdout                           | `true` |          |
| `-s`        | `--save`          | write actual config to configfile                           | `false` |          |


With the arguments above only a subset of program and module properties can be set!

Use args to choose the base type of interface and gateway with default properties. With adding the arg `-s` all (default) properties are written to file `telex.json`.

With entries in this file the args are not longer needed. At next time start the program `telex.py` without any args - unless you want to temporarily add/override a feature. Final configuration should be saved in `telex.json`or whatever name you prefer for the config-file.

The properties in file `telex.json` can be changed with any text editor of your choice.

-->