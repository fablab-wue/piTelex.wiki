# Software Installation

## Debian based Linux systems including Raspberry Pi OS

verified for Raspberry Pi OS _**bullseye**_ 

### Set up the OS _(Raspberry Pi only)_:


* **Recommended Method:** 
  * Download the tool **`raspberrypi imager`** from https://raspberrypi.com/software and start it
  * Select the type of image (32bit/64bit depending on your hardware). 

    For use with piTelex, the **Lite Version** of the Raspberry Pi OS is recommended, since we just need the "bare metal", no desktop, no graphics, no office apps, no movie players :-) 

    See [here](SW_imager) for details on how to configure your download.

  * **Download and flash** the OS image to a MicroSD-Card (min. 8GB) using the download tool

  * **Boot the RPi** from this freshly flashed µSD-Card (First boot will take its time, so stay relaxed...)

  * **Log in to your RPi** via SSH (username/password as configured at download time)
    > Note: On Windows system use program Putty
  * **Use `sudo raspi-config`** to set the following remaining options:
     * Menu "**Interface options**":
         * Disable `SPI`
     * Menu "**System**":
         * Enable `Wait for network at boot`
     * Menu "**Localisation Options**":
         * Generate locales as needed

* > **Alternative Method:** [step by step](SW_InstallPiStepbyStep) (not really recommended, but nevertheless cool ...)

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

* Check if daemon is running: _(Raspberry Pi only)_

      $ sudo systemctl status pigpiod
    should say "running"...

* Enable pigpio daemon to start at boot: _(Raspberry Pi only)_

      $ sudo systemctl enable pigpiod

* Install additional python lib for serial communication _(only if module CH340 is to be used)_

      $ sudo apt -y install python3-serial

* Install python libs for handling FSK _(only if module ED1000 is to be used)_

      $ sudo apt -y install python3-numpy python3-scipy python3-pyaudio

* Install github

      $ sudo apt -y install git
      
### Download and install `piTelex`
* Clone the github repository as normal user, i.e. _without_ **sudo**
      
      $ git clone https://github.com/fablab-wue/piTelex.git

  This will put the complete software tree in a directory `piTelex` in your home directory.

  > If you plan not to use the master branch, select your favourite branch with
  >
  > `git clone -b <name_of_the_branch> https://github.com/fablab-wue/piTelex.git`

* Make the python file executable 

         $ cd ~/piTelex
         $ chmod +x telex.py

* Now check and adapt the settings in `telex.json` (according to the section "Configuration").
  Then try to start telex as _normal_ user (i.e. _without_ **sudo**):

         $ ./telex.py 

    Ideally, your terminal will present you a freshly blanked screen and after some seconds a line **-=TELEX=-** and a prompt.
    If this happens: congratulations! Sit back and go for a cup of coffee... 
    But maybe either nothing happens, or you encounter a bunch of error messages. 

    **Don't give up :-)**

    Chances are that piTelex' configuration still doesn't meet your hardware environment. You may try to select the correct mode by specifying [command line arguments](SW_ConfigCmdLine), but really fine grained control can only be achieved by editing the [configuration file](SW_ConfigJSON) to reflect your needs. Now it's time to read the pages about the [Configuration](SW_Config) of your system in detail. If the trouble persists, consult the [Debugging section](SW_DebugLog) for further tips. 

    In the meantime you may

* Stop piTelex with Ctrl-C (possibly twice) or by entering `<ESC>`exit`<Enter>`


> Note: Remember to restart `telex.py` after changes have been made to the configuration file.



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

  Ideally, your terminal will present you a freshly blanked screen and after a couple of seconds a line "**-=TELEX=-**" and a flashing prompt.
  If this happens, sit back and go for a cup of coffee :1st_place_medal:  . 
  But chances are that you will encounter a bunch of error messages. Don't give up :-)
  piTelex isn't configured yet to meet your hardware environment. You may try to select the correct mode by specifying [command line        arguments](SW_ConfigCmdLine), but really fine grained control can only be achieved by editing the [configuration file](SW_ConfigJSON) to     reflect your needs. Now it's time to read the pages about the [Configuration](SW_Config) of your system. If the trouble persists, consult the [Debugging section](SW_DebugLog) for further tips. 

 In the meantime you may

  * Stop piTelex with Ctrl-C (possibly twice) or by entering `<ESC>`exit`<Enter>`


> Note: Remember to restart `telex.py` after changes have been made to the configuration file.

