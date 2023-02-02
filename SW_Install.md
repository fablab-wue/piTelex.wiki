# Software Installation

## Debian based Linux systems including Raspberry Pi OS

verified for Raspberry Pi OS _**bullseye**_ 

### Set up the OS _(Raspberry Pi only)_:


* **Recommended Method:** 
  * **Download and flash the OS image** to a MicroSD-Card (min. 8GB) using the download tool `raspberrypi imager` from https://raspberrypi.com/software;
    here you can configure several needed options at download time:
     * select the type of image (pi os lite version is sufficient)
     * set hostname, username, password
     * activate the ssh server
     * configure WiFi (SSID and credentials)
     * configure timezone and locale

  * **Boot the RPi** from this freshly flashed µSD-Card (First boot will take its time, so stay relaxed...)

  * **Log in to your RPi** via SSH (username/password as configured at download time)
    > Note: On Windows system use program Putty
  * **Use `sudo raspi-config`** to set the following remaining options:
     * Menu "**Interface options**":
         * Disable `SPI`
         * Enable `I2C` and / or `1-Wire` (optional, only if needed)
     * Menu **System**:
         * Enable `Wait for network at boot` (recommended)
     * Menu **Localisation Options**:
         * Generate locales as needed

* **Alternative Method:** [step by step](SW_InstallPiStepbyStep) (not really recommended, but nevertheless cool ...)

* **Update your OS:**

      $ sudo apt update
      $ sudo apt upgrade


### Install required software (all Debian _bullseye_ platforms)


* Python 3 should be already installed by default; if not, install it manually:

      $ sudo apt -y install python3

* Python lib commentjson allows comments in the configuration file

      $ sudo apt -y install python3-commentjson

* Install GPIO libs _(Raspberry Pi only)_

      $ sudo apt -y install python3-pigpio


* Start pigpio daemon _(Raspberry Pi only)_

      $ sudo systemctl start pigpiod

* Check if daemon is running:

      $ sudo systemctl status pigpiod

* Enable pigpio daemon to start at boot:

      $ sudo systemctl enable pigpiod

* Install additional python lib for serial communication _(only if module CH340 is to be used)_

      $ sudo apt -y install python3-pyserial

* Install python libs for handling FSK _(only if module ED1000 is to be used)_

      $ sudo apt -y install python3-numpy python3-scipy python3-pyaudio

* Install github

      $ sudo apt -y install git
      
* Download piTelex repository from GITHUB (as normal user, i.e. _without_ **sudo**)
      
      $ git clone https://github.com/fablab-wue/piTelex.git

  > If you plan not to use the master branch, select your favourite branch with
  >
  > `git clone -b <name_of_the_branch> https://github.com/fablab-wue/piTelex.git`

### Test if telex program is working

* Make the python file executable and start telex as normal user (i.e. _without_ **sudo**):

         $ cd ~/piTelex
         $ chmod +x telex.py
         $ ./telex.py 

    Ideally, your terminal will present you a freshly blanked screen and after some seconds a line **-=TELEX=-** and a flashing prompt.
    If this happens: congratulations! Sit back and relax. But chances are that you will encounter a bunch of error messages. 

    **Don't give up :-)**

    piTelex isn't configured yet to meet your hardware environment. You may try to select the correct mode by specifying [command line     arguments](SW_ConfigCmdLine), but really fine grained control can only be achieved by editing the [configuration file](SW_ConfigJSON) to     reflect your needs. Now it's time to read the pages about the [Configuration](SW_Config) of your system. If the trouble persists, consult the [Debugging section](SW_DebugLog) for further tips. 

    In the meantime you may

* Stop piTelex with Ctrl-C (possibly twice) or by entering `<ESC>`exit`<Enter>`


> Note: Remember to restart `telex.py` after changes to the configuration file have been made.

### Set up automatic start of telex service at boot:

When your piTelex is finally configured to your needs and everything is working fine, you might want to start pitelex.service automagically at boot time.

#### via `**systemd**` and  `byobu` (recommended; tested on _buster_ and _bullseye_):

  * Make sure byobu and screen are installed: 

        `$ sudo apt install screen byobu`

  * Change to piTelex' subdirectory `systemd`and edit `pitelex.service` to configure piTelex path (WorkingDirectory=,ExecStart=) and user (User=), if needed

         $ cd ~/piTelex/systemd
         $ vi pitelex.service
        
  * Install the service file: 

        `$ sudo cp pitelex.service /lib/systemd/system/`

  * Configure pitelex to be started on boot: 

        `$ sudo systemctl enable pitelex.service`

  * Start pitelex service now: 

        `$ sudo systemctl daemon-reload && sudo systemctl start pitelex.service`

  * Test: 

     * `$ systemctl status pitelex.service` should say _active (running)_.

     * `$ byobu -list` should show the piTelex session as _detached_.

  If everything is fine up to now, piTelex is now running transparently in the background.
  Connect to the console at any time using

         $ byobu

  Detach using F6, piTelex will continue to run.

  Start, restart and stop piTelex using systemd service commands:

        $ sudo systemctl [start|stop|restart|status] pitelex.service

  Inside byobu, piTelex can also be terminated using `CTRL-C`, `CTRL-C`. The byobu
  session will also quit. systemd will restart everything after 10 s.

#### Alternative Methods:

  1. **rc.local**:
     * Edit rc.local with `sudo vi /etc/rc.local`
     * Before `exit 0` at end add `sudo /home/pi/piTelex/telex.py &`

  1. **crontab**:
     * Edit system crontab file with `sudo crontab -e`
     * Add at end `@reboot /home/pi/piTelex/telex.py -G`
       > Note: See [here](SW_ConfigCmdLine) for more args


---
<!--
## PC-Linux

* Install dependencies:

      $ sudo apt -y install python3 python3-pip git
      $ sudo apt -y install python3-commentjson

  * If using USB-Serial-Adapter (TW39, TWM and V.10) additional install:

      $ sudo apt -y install python3-pyserial

  * If using USB-Sound-Card (ED1000) additional install:

      $ sudo apt -y install python3-pyaudio python3-numpy python3-scipy

* Install telex program:

      git clone https://github.com/fablab-wue/piTelex

* Make python file executable with:

      sudo chmod +x /home/pi/piTelex/telex.py

* Test if telex program is working
  * Start piTelex with:

        cd ~/piTelex
        ./telex.py <args>

    > Note: See [here](SW_ConfigCmdLine) for more args

  * Test ...
  * Stop with Ctrl-C

* Prepare system to start clock program at startup. This can be done in different ways:
  1. Start with rc.local:
     * Edit rc.local with `sudo nano /etc/rc.local`
     * Before `exit 0` at end add `sudo /home/pi/piTelex/telex.py &`

  1. Start with crontab:
     * Edit system crontab file with `sudo crontab -e`
     * Add at end `@reboot /home/pi/piTelex/telex.py <args>`
       > Note: See [here](SW_ConfigCmdLine) for more args
  
  1. Using byobu on systems running systemd: see above 
---
-->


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

  Ideally, your terminal will present you a freshly blanked screen and after some seconds a line **-=TELEX=-** and a flashing prompt.
  If this happens, sit back and relax. But chances are that you will encounter a bunch of error messages. Don't give up :-)
  piTelex isn't configured yet to meet your hardware environment. You may try to select the correct mode by specifying [command line        arguments](SW_ConfigCmdLine), but really fine grained control can only be achieved by editing the [configuration file](SW_ConfigJSON) to     reflect your needs. Now it's time to read the pages about the [Configuration](SW_Config) of your system. If the trouble persists, consult the [Debugging section](SW_DebugLog) for further tips. 

 In the meantime you may

  * Stop piTelex with Ctrl-C (possibly twice) or by entering `<ESC>`exit`<Enter>`


> Note: Remember to restart `telex.py` after changes to the configuration file have been made.

