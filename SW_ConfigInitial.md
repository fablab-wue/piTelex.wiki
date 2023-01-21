### Initial setup

Instead of fiddling with the full blown `telex.json` from the distribution which contains nearly all possible combinations and variants and therefore might be confusing for the first time user, you can use a more convenient method described below.

1. Optional, but recommended:
   save the original `telex.json` for future use, e.g.:
       
         cp telex.json telex.json.orig

1. produce a stripped down config file that is tailored to your needs. 
For a standard current loop TW39 setup with i-Telex connectivity on port 2342 this could be achieved by e.g.

        ./telex.py --RPiTW39 --iTelex 2342 --log pitelex.log --id "134567 dummy d" --save [--config mypitelexconfig.json]

   If you omit the specification of a file name by `--config`, the default file `telex.json` will be overwritten without warning.

1. After that,`telex.json` resp. `mypitelexconfig.json` contains your 'bare metal' config, equipped with default settings. 

1. You may now edit the file to reflect non-standard conditions (e.g. different GPIO-lines). For this fine tuning all  options from section [Configuration file](SW_ConfigJSON) can be used.

With a fine-tuned config-file the cmdline args can be omitted when calling `telex.py` - unless you want to temporarily add/overwrite a feature. 

> Hint: Remember to pass  the correct filename to 'telex.py' (e.g. `./telex.py -c mypitelexconfig.json`) if you did not overwrite the default file `telex.json` in step 2 :-)