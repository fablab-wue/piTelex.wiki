## Debugging and Logging Options

If something doesn't work as expected, there are a few options that can help identify the problem.

### Relevant Parameters

Module|Parameter|Default|Type or range|Comment
------|---------|-------|-------------|-------
||||
(Global)|debug|3|1 .... 5|Debug level (will be deprecated soon)
(Global)|errorlog_path|error_log|string|Directory path for Error log
(Global)|errorlog_level|"INFO"|"NOTSET", "DEBUG",<br>"INFO", "WARN",<br>"ERROR", "CRITICAL"| verbosity of error log (see python manual)
||||
Log|filename|"log.txt"|string|path to transcript file
||||
Screen|show\_ctrl|true|false / true|if true, show control sequences on screen
Screen|show\_info|false|false / true|if true, show additional info on screen
Screen|show_BuZi|false|false / true| if true, show special characters for Bu / Zi on screen
||||
ED1000SC|recv\_debug|false|false / true|If true, output recv\_debug.log file inside which the respective filter power output levels for every sample are recorded. Use only for debugging (file will grow quickly).


### Error logging
All logged information is saved in a monthly rotating file inside the path given. If the latter is relative, it's interpreted relative to where this Python file is stored. The parameter `errorlog_path` specifies the directory where piTelex will put its logging output.

The logging level can be set in `telex.json`.
Available loglevels are NOTSET, DEBUG, INFO, WARN, ERROR, CRITICAL. Only log messages that reach or exceed the configured level will produce an entry in the logfile. Standard log level is INFO.

> Note: Use DEBUG level with care: Depending on the selected modules the error log can grow rapidly! Keep an eye on your logfile :-)  


### Module `log`:
The above mentioned error logging is different from the function of the `log` module. It implements a communication trace log (i.e. it logs the data read from all piTelex modules). To use this kind of logging, include and enable the module and specify the filename of the log file. `filename`may be an absolute file path: if given as a relative path, it is related to piTelex' home directory. 
This file logs all data and commands (`ESC`-*) that run through the central loop, in correct order. 

### Module `screen`:
If enabled, this module can be equipped with more verbosity by setting `show_ctrl`, `show_BuZi` and/or `show_info` to `true`.

### Module ED1000:
To help identify problems with ED1000 devices, enabling `recv_debug` gives you a **very** verbose log file `recv_debug.log` of filter power output levels for every sample.

### Miscellaneous

<!-- #### Global parameter `debug`:
Really useless, in fact. No more function nowhere in the program code AFAIK. Should be removed ASAP :-)
-->

Furthermore, `wireshark` is a useful tool for debugging at network level. piTelex' subdirectory `tshark`contains some suitable cli scripts; the output can be visualized by wireshark's GUI.
## What to do if...

### Installation fails

If piTelex throws error messages after initial installation, check the following items:

* Try to generate a tailored `telex.json` according to the [Configuration Guide](SW_ConfigInitial). Be sure to call `telex.py` from the directory it lives in; this directory must also contain the actual `telex.json` by default. If location or name of your configuration file differs from this default, you must specify it by the cmdline arg `-c <path-to-cfg-file>`.

* Chances are that the default (file and directory) paths in the default `telex.json` and even in your newly generated configuration file do not meet your local environment. Be sure to adapt them to your needs: edit the file by hand.

* Some device modules require additional python modules to be available. These are documented in the source code, in this wiki's module description and also in the full blown example of `telex.json`. Take care to have all of these modules properly installed.

* Depending on your OS and distribution, there are several ways to install python modules:

     * by system tools (`sudo apt install <pkgname>`)

     * by the python installer `pip` or `pip3` as root user (`sudo pip install <module>`)

     * by `pip` or `pip3` as normal user (`pip install <module>`)
   
  If in doubt, you should figure out which of these methods work for your environment .... 

* Try to disable all hardware device modules, so that a mere software telex (module screen) is left, and monitor the change in behaviour.
Or try to disable all but hardware modules (Log,i-Telex,Twitter,....) and monitor the change in behaviour. This might give you a better idea of the error reason (hopefully...).
### Good luck!
