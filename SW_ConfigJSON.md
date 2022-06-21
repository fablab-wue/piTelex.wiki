### Configuration file

piTelex main configuratuon tool is a text file in [JSON](https://www.json.org) format, editable by any text editor of your choice.
It's default name is `telex.json`and it is by default located in the piTelex directory.
Path and file name can be overriden by [command line parameter](SW_ConfigCmdLine) `-c` / `--config`.

The file consists of a dictionary of devices which are under control of piTelex, followed by a global section containing some steering variables / settings. The device dictionary object has the name `devices{}`. 

Each device definition herein is again a named JSON object; the device names can be chosen freely, e.g. `myFavouriteTeletype`or whatever name you prefer. Furthermore, there are two mandatory properties for each device:

   * `type : <ModuleName>` points to the corresponding [software module](SW_Modules) for the device
   * `enabled : true | false` determines wether piTelex recognizes the device entry or not

followed by module-specific configuration parameters as explained in the [Summary of Config Params](SW_ConfigParams) and the respective [module descripion](SW_Modules).



-- To be done....