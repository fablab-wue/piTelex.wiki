# Tools & Gadgets around piTelex

## Access `telex.json` on SD-card with Windows-PC

A normal Windows-PC can not access the the Raspberry Pi (Linux) partition because it is formatted as ext4 (or btrfs). But the BOOT-partition is formatted as FAT32 which Windows can read and write.
The idea is to move the configuration file `telex.json` to the BOOT-partition and replace the original file with a symlink that the piTelex program can access it.

```
sudo mkdir /boot/config/
sudo mv /home/pi/piTelex/telex.json /boot/config/
ln -s /boot/config/telex.json /home/pi/piTelex/telex.json
```

With this change the Windows user sees a `config` folder on the SD-card and can change the `telex.json` with notepad (or any better editor like notepad++)


---


## OFF-button on Raspberry Pi

If you plan to use an Raspberry Pi of any kind and plan not to power it up all the time, it is heavily recommended to use this option, to ensure to not mess up your SD-card, your linux-installation and last but not least your Pi.

> IMPORTANT: For using this functionality, it is important, to enable the "secure power off" feature of the Raspberry Pi on first startup.

First, navigate to `/boot/config.txt`, then insert the code-lines below in section "[all]" right at the bottom of the document:

```
# Shutdown-button
dtoverlay=gpio-shutdown,gpio_pin=21
```
The value '21' represents the GPIO number. GPIO-21 is connected to pin 40 at RPi-connector


---


## Display network address in 1st console

Create file `/lib/dhcpcd/dhcpcd-hooks/00-fix-ifwireless`

```
case $interface in
        "wlan"*)
                if [ "$ifwireless" -ne "1" ]
                then
                        syslog err "env ifwireless not set to 1 on interface $interface, enforcing"
                        export ifwireless=1
                fi
                ;;
        *)
                echo "$interface not a wlan device"
                ;;
esac
```

create file `/lib/dhcpcd/dhcpcd-hooks/99-myip`

```
case "$reason" in
        BOUND|RENEW|REBIND|REBOOT|TIMEOUT)
                echo "\r\n\r\nMy IP Address is ${new_ip_address} (${interface})\r\n" > /dev/console
                ;;
        EXPIRE|FAIL|RELEASE|STOP)
                echo "\r\n\r\nDevice ${interface} disconnected\r\n" > /dev/console
                ;;
esac
```


***
## Running multiple `piTelex` instances on the same host (Raspberry Pi and Linux)

It is possible to run more than one piTelex process simultaneously on the same host in order to control two ore more teletypes, as long as the host provides sufficient CPU, memory and I/O ressources. Even an older Raspberry Pi is able to manage two or three TW39 teletypes (ED1000 machines need much more computing power). 

* The [hardware interfaces](HW) must exist separately for each teleytpe. 

* Each teletype **MUST** use different hardware ports (GPIO-lines / USB-Ports / sound cards) 

* In order to receive incoming connections, each teletype **MUST** own separate TCP-Ports

* It is **recommended** to also separate the logfiles, archives a.s.o. (if enabled) to avoid messing up the entries of the different teletypes / piTelex instances.

* A single software installation is sufficient. Just call `telex.py` with different configuration files for each teletype. For example:

      ./telex.py -c t100.json
      ./telex.py -c fs220.json
      ./telex.py -c t68d.json

See [here](https://github.com/fablab-wue/piTelex/wiki/SW_Install#set-up-automatic-start-of-telex-service-at-boot) for ideas on how to manage these instances as simultaneous background processes which automagically start at boot time. 

***
## Punching human readable letters into punched tape

piTelex has a built in facility that allows punching human readable characters into punched tape. <br>
Just switch on the punching unit of your teletype, connect your computer to piTelex' screen, and enter

    <ESC>LT<ENTER>
    <ESC>FONT<ENTER>

This turns the teleprinter on (`LT`) and puts piTelex into "font mode" (`FONT`). From now on, everything you type at your computer's keyboard is punched in clear text to the teleprinter punched tape. The teletype itself outputs garbage, simply ignore that. To end this mode, just enter

    <ESC>ST<ENTER>

The teletype switches off and piTelex returns to standby mode.  

#### Example tape output (text is "TEST"):

              ---------------------------------
            /     OOOOO OOOO  OOO OOOOO      /
           /        O   O    O      O       /
          +++++++++++++++++++++++++++++++++
           \        O   OOO   OO    O      \
             \      O   O       O   O       \
              \     O   OOOO OOO    O        \
               --------------------------------