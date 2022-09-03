## Debugging and Logging Options

If something doesn't work as expected, there are a few options that can help identify the problem.

### Relevant Parameters

Module|Parameter|Default|Type or range|Comment
------|---------|-------|-------------|-------
||||
(Global)|debug|3|1 .... 5|Debug level (will be deprecated soon)
(Global)|errorlog_path|error_log|string|Directory path for Error log
||||
Log|filename|"log.txt"|string|path to logfile
||||
Screen|show\_ctrl|true|false / true|if true, show control sequences on screen
Screen|show\_info|false|false / true|if true, show additional info on screen
Screen|show_BuZi|false|false / true| if true, show special characters for Bu / Zi on screen
||||
ED1000SC|recv\_debug|false|false / true|If true, output recv\_debug.log file inside which the respective filter power output levels for every sample are recorded. Use only for debugging (file will grow quickly).

<!-- #### Global parameter `debug`:
Really useless, in fact. No more function nowhere in the program code AFAIK. Should be removed ASAP :-)
-->
#### Global parameter `errorlog_path`:
Useful for debugging. Can be configured by parameter `errorlog_path`. Specifies the directory where piTelex will put its logging output.
Verbosity can be increased by editing the main file `telex.py` and activating `DEBUG`-level by uncommenting the relevant line:

```python
# Default log level for all modules
ERRLOG_LEVEL = logging.INFO
ERRLOG_LEVEL = logging.DEBUG
```
Use this with care: Depending on the selected modules the error log can grow rapidly! Keep an eye on your logfile :-)

#### Module `log`:
Include and enable the `log` module and specify the filename of the log file. 
`filename`may be an absolute file path: if given as a relative path, it is related to piTelex' home directory. 

This file logs all data and commands (`ESC`-*) that run through the central loop, in correct order. 

#### Module `screen`:
If enabled, this module can be equipped with more verbosity by setting `show_ctrl`, `show_BuZi` and/or `show_info` to `true`.

#### Module ED1000:
To help identify problems with ED1000 devices, enabling `recv_debug` gives you a **very** verbose log file `recv_debug.log` of filter power output levels for every sample.

#### Miscellaneous
Furthermore, `wireshark` is a useful tool for debugging at network level. piTelex' subdirectory `tshark`contains some suitable cli scripts; the output can be visualized by wireshark's GUI.

### Good luck!