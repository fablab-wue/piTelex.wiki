# Software Installation

## Raspberry Pi
> Note: To control a teletype running TW39 or V.10 protocol, a Raspberry Pi Zero W is more than sufficient. If you plan to use the ED1000 protocol, you should better look for a Pi 3b+ or Pi 4, because the needed [FSK](P_ED1000_FSK) computation would be too much for a Pi Zero.

### Setting up the OS
* **Recommended:** 
  * Download and flash RASPBIAN image to a MicroSD-Card (min. 8GB) using the download tool `raspberrypi imager` from https://raspberry.pi.com/software;
    here you can configure several needed options at download time:
     * select the type of image (pi os lite version is sufficient)
     * set hostname, username, password
     * activate the ssh server
     * configure WiFi (SSID and credentials)
     * configure timezone, locale

  * Boot the RPi from this freshly flashed µSD-Card

  * Log in to your RPi via SSH (username/password as configured at download time)
    > Note: On Windows system use program Putty
  * Use `sudo raspi-config` to set the following remaining options:
     * **Disable** SPI in menu `Interfacing Options` -> `SPI`
     * (optional) Enable I2C if needed in menu `Interfacing Options` -> `I2C`
     * (optional) Enable 1-Wire if needed in menu `Interfacing Options` -> `1-Wire`


* **alternatively (step by step)**

    * Download RASPBIAN image and flash to MicroSD card (min. 8GB)
      * See: https://www.raspberrypi.org/downloads/

    * Boot the RPi (can take more than a minute at first time)

    * For the next steps you need access to the command line on the RPi. This can be done in different ways:

      1. Use HDMI-monitor and USB-keyboard

      1. Use a USB to Ethernet adapter:
         * Use tools like nmap to find the IP address of the RPi in your local network.
         * Use SSH to connect to this IP
           > Note: On Windows system use program Putty

      1. Use a USB to Serial adapter with 3.3V TTL level:
         * Connect to RPi debug-serial pins TXD and RXD
         * Use SSH to connect to this tty
           > Note: On Windows system use program Putty

      1. Change boot files on MicroSD card for headless NDIS (USB/Ethernet) connection:
         * See: http://www.circuitbasics.com/raspberry-pi-zero-ethernet-gadget/   **or**
           https://www.factoryforward.com/pi-zero-w-headless-setup-windows10-rndis-driver-issue-resolved/
         * Use SSH to connect to `raspberrypi.local`
           > Note: On Windows system use program Putty
           > Note: NDIS setup a network with address 169.254.*.*/16. It can take several minutes til the DNS entry is available

    * Login with user `pi` and password `raspberry`

    * Use `sudo raspi-config` to configure RPi system:
      * Set new password in menu `Change User Password`
      * Change device name in menu `Network Options` -> `Hostnames` (e.g. 'piTelex')
      * Set WIFI access to your local network. Set SSID and key in menu `Network Options` -> `WIFI`
      * Set Localization in menu `Localization Options` -> `Change Locale`
      * Set Timezone in menu `Localization Options` -> `Timezone`

### Installing required software
* First, update your RPi system:

      sudo apt-get update
      sudo apt-get upgrade

* Install additional programs and libs:

      sudo apt-get install python3 python3-pip
      sudo apt-get install pigpio
      sudo apt-get install git

* Start pigpio daemon:

      sudo systemctl start pigpiod
      sudo systemctl enable pigpiod

* Install additional python libs:

      sudo pip3 install commentjson

* If using the software module for CH340, install additional python libs:

      sudo pip3 install pyserial

* If using the software module for ED1000, install additional python libs:

      sudo pip3 install numpy scipy pyaudio
      
* Download piTelex repository from GITHUB:
      
      git clone https://github.com/fablab-wue/piTelex.git

  > If you plan not to use the master branch, select your favourite branch with

  > `git clone -b <name_of_the_branch> https://github.com/fablab-wue/piTelex.git`

* Make python file executable:
      
      sudo chmod +x /home/pi/piTelex/telex.py

* Test if telex program is working:
  * Start telex with:

         cd ~/piTelex
         ./telex.py -G

    > Note: See args chapter below for more args
  * Stop with Ctrl-C

### Set up automatic start of telex service at boot:
If everything is working fine up to here, you might want to start pitelex.service automagically at boot time. 
This can be done in different ways:
  1. **rc.local**:
     * Edit rc.local with `sudo nano /etc/rc.local`
     * Before `exit 0` at end add `sudo /home/pi/piTelex/telex.py &`

  1. **crontab**:
     * Edit system crontab file with `sudo crontab -e`
     * Add at end `@reboot /home/pi/piTelex/telex.py -G`
       > Note: See args chapter below for more args

  1. **byobu** on systems running systemd (tested on Raspbian buster):

     * Make sure byobu and screen are installed: `sudo apt install screen byobu`

     * Adapt pitelex.service (from piTelex's subdirectory "systemd") to configure piTelex path (WorkingDirectory=,ExecStart=) and user (User=), if needed

     * Install service file: `sudo cp pitelex.service /lib/systemd/system/`

     * Configure pitelex to be started on boot: `sudo systemctl enable pitelex.service`

     * Start pitelex service now: `sudo systemctl daemon-reload && sudo systemctl start pitelex.service`

     * Test: 

        * `systemctl status pitelex.service` should say _active (running)_.

        * `byobu-screen -list` should show the piTelex session as _detached_.

     If everything is fine up to now, piTelex is now running transparently in the background.
     Connect to the console at any time using

         `byobu-screen`

     Detach using F6, piTelex will continue to run.

     Start, restart and stop piTelex using systemd service commands:

         `sudo systemctl [start|stop|restart|status] pitelex.service`

     Inside byobu, piTelex can also be terminated using `CTRL-C`, `CTRL-C`. The byobu
     session will also quit. systemd will restart everything after 10 s.

     NB: Depending on the modules/options you use, the service may need internet
     access on start. On Raspberry Pi with Raspbian 10 (buster), this requires
     enabling the following option in raspi-config additionally:

      * 3 Boot Options
          * B2 Wait for Network at Boot


If everything works, make a backup of the MicroSD card 

---

## PC-Linux

* Install dependencies:

      sudo apt-get install python3 python3-pip git
      sudo pip3 install commentjson

  * If using USB-Serial-Adapter (TW39, TWM and V.10) additional install:

      sudo pip install pyserial

  * If using USB-Sound-Card (ED1000) additional install:

      sudo pip install pyaudio numpy scipy

* Install telex program:

      git clone https://github.com/fablab-wue/piTelex

* Make python file executable with:

      sudo chmod +x /home/pi/piTelex/telex.py

* Test if telex program is working
  * Start telex with:

        cd ~/piTelex
        ./telex.py <args>

    > Note: See args chapter below for more args
  * Test ...
  * Stop with Ctrl-C

* Prepare system to start clock program at startup. This can be done in different ways:
  1. Start with rc.local:
     * Edit rc.local with `sudo nano /etc/rc.local`
     * Before `exit 0` at end add `sudo /home/pi/piTelex/telex.py &`

  1. Start with crontab:
     * Edit system crontab file with `sudo crontab -e`
     * Add at end `@reboot /home/pi/piTelex/telex.py <args>`
       > Note: See args chapter below for more args
  
  1. Using byobu on systems running systemd: see above 
---

## PC-Windows

* Install a Python interpreter with version 3.5 or higher (e.g. [Anaconda](https://www.anaconda.com/))

* Download source from https://github.com/fablab-wue/piTelex.git as zip file

* Expand the zip file to your disk (e.g. `C:\piTelex`)

* Start a command prompt (or Anaconda prompt) as administrator

* Install python dependencies:

            pip install commentjson

  * If using USB-Serial-Adapter (TW39, TWM and V.10) additionally install:

            pip install pyserial

  * If using USB-Sound-Card (ED1000) additionally install:

            pip install pyaudio numpy scipy

* Start a command prompt (or Anaconda prompt) as normal user

* Navigate to the piTelex directory:

      cd \piTelex

* Start program:

      python telex.py <args>

> Note: Depending on your python environment/setup you have to use the programs `python3` and `pip3` instead.

TODO

---

## piTelex Arguments (args)

##### Interface to Teletype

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
