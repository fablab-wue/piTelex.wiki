# Switching the mains power for the teletype equipment

In some cases, it makes sense not to leave the telex equipment constantly connected to the mains, for example due to questionable electrical safety of very old devices. In such cases, an energy-saving circuit is recommended.

### Hardware solution
This solution requires a RaspBerry Pi with device module [RPiCtrl](https://github.com/fablab-wue/piTelex/wiki/SW_DevRPiCtrl) enabled, and of course, mains voltage handling.
The power management can be implemented using the telex.json options

* `"pin_power": <n>`            # use GPIO <n> to control the power relay (H=relay on, L= relay off)
* `"inv_power": <bool>`         # if true, use inverted signal (H=relay off, L=relay on)

The output signal at `pin_power` can be used to control a power relay that switches the mains voltage. Examples of how this can be set up can be found in

https://github.com/rwobrecht/piTelex-contrib/tree/main/TW39/V2/Stromversorgung-f%C3%BCr-TW39-mit-Powersave

The options

* `"power_off_delay": <n>`      # wait <n> seconds after poweroff condition before switching off mains
* `"pin_button_PT": <n>`         # use GPIO <n> to toggle power condition by pushbutton
* `"power_button_timeout": <n>` # if switched on by power button, switch off mains after <n> seconds of inactivity 
                                # (probably forgot to switch off manually...)

complete the control options for power management.

### Software solution
Some trade fairs or exhibitions impose strict safety requirements on the devices used and only allow standard-tested, certified devices in the mains voltage range. In these cases, the above solution cannot be used. A purely software-based solution can provide a remedy here:

With device module [ShellCmd](https://github.com/fablab-wue/piTelex/wiki/SW_DevShellCmd) enabled and configured, piTelex can execute system commands when piTelex internal commands occur. In the following exaample, `TP0` (teleprinter power off) and `TP1` (teleprinter power on) are used to send switching commands via `curl` to a FritzBox router with connected DECT-controlled switchable sockets.

```JSON
"shellcmd": {
      "type": "shellcmd",
      "enable": true,
      "LUT": {
        "TP1": "curl -s -o null http://fs200.fritz.box/cm?cmnd=Power%20On",
        "TP0": "curl -s -o null http://fs200.fritz.box/cm?cmnd=Power%20Off"
      }
    }
```
Other WLAN socket systems can be integrated in the same or similar way.