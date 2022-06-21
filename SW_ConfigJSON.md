### Configuration file

piTelex main configuratuon tool is a text file in [JSON](https://www.json.org) format, editable by any text editor of your choice.
It's default name is `telex.json`and it is by default located in the piTelex directory.
Path and file name can be overriden by [command line parameter](SW_ConfigCmdLine) `-c` / `--config`.

The file consists of a dictionary of devices which are under control of piTelex, followed by a global section containing some steering variables / settings. The device dictionary object has the name `devices{}`. 

Each device definition herein is again a named JSON object; the device names can be chosen freely, e.g. `myFavouriteTeletype`or whatever name you prefer. Furthermore, there are two mandatory properties for each device:

   * `type : <ModuleName>` points to the corresponding [software module](SW) for the device
   * `enabled : true | false` determines wether piTelex recognizes the device entry or not

followed by module-specific configuration parameters as explained in the [Summary of Config Params](SW_ConfigParams) and the respective [module description](SW).

The global section that follows the device definitions consists of the following directives:

| Parameter | Default | Values | Description|
|-----------|---------|--------|------------|
|debug|3|1 .... 5|Debug level (will be deprecated soon)
|errorlog_path|error_log|string|Directory path for Error log
|wru\_id|[none]|string|Software-WRU-ID
|wru\_replace\_always|false|false / true|if true, always replace Hardware-WRU by Software-WRU
|wru\_fallback|||deprecated (replaced by wru\_replace\_always)
|continue\_with\_no\_printer|true|false / true|if true, ignore missing / faulty printer device; if false, abort connections if teleprinter fails to start up
|dial\_timeout|2.0|'+‘ / float (0.0...55.0)|idle time after last dialled digit to start dial process; if  ‚+‘, „plus-dialling“ selected, if ‚0‘, instant dialling is used (see documentation in txDevMCP.md)


