## Software configuration

In general, piTelex has to be started from the directory it lives in. On Unix'ish systems, this is usually `$HOME/piTelex` (with `$HOME as the home directory of the logged in user).

To start piTelex, change to this directory and run the main routine `telex.py`:

```bash
cd  ~/piTelex
./telex.py [args]
```

`telex.py` can have several [command line args](SW_ConfigCmdLine), which can be used to control a coarse subset of the possible configuration options. Fine grained configuration is done via the central [configuration file](SW_ConfigJSON), which defaults to 

```bash
./telex.json
```

All command line arguments are optional. If the settings in `telex.json` are correct and sufficient, no additional command line args are necessary. 
If neither the configuration file is existent (or cannot be accessed/read) nor command line parameters are given, piTelex tries to use some built in defaults (good luck with this ...)

For details see: Configuring piTelex 

- by [command line parameters](SW_ConfigCmdLine) 
- by [configuration file](SW_ConfigJSON)

These pages deliver a lot of details which might be confusing at first glance. But they also give a good picture of the concepts and the great flexibility of the system. 

For your first practical configuration steps you might - ideally **after** reading the aforementionned pages :-) - follow this 

- [Initial Configuration guide](SW_ConfigInitial) 

as a starting point.



