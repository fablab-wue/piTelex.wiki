# Software Installation

## Debian based Linux systems including Raspberry Pi OS

verified for Raspberry Pi OS _**bullseye**_ and _**bookworm**_

>[!IMPORTANT]
>These instructions assume that you have set the default user for `piTelex` to be 
>          `pi` 
>and thus have also set the default home directory  
>          `/home/pi`. 
>For different user names or path specs, the values must be adjusted accordingly!

### 1. Install the OS _(Raspberry Pi only)_:


  * **Download and install the tool `raspberrypi imager`** from https://raspberrypi.com/software. It is available for Windows, linux and Mac.
    
  * **Download and flash** the OS image to a MicroSD-Card (min. 8GB) using the `raspberry pi imager`.
See [here](SW_imager) for details.

  * **Boot the RPi** from this freshly flashed µSD-Card (First boot will take its time, so stay relaxed...)

  * **Log in to your RPi** via secure shell: 

     * linux systems: `ssh <user>@<hostname>`

     * windows systems: use e.g. program `putty` as terminal software for logging in via ssh

     Use `<hostname>` and `<user>` as well as the password as configured at flashing time (default user is `pi`, see above).


  * **Set Raspberry Options**

      Logged in to the RPi, use `sudo raspi-config` to set the following remaining options:
     * Menu "**Interface options**":
         * Disable `SPI`
     * Menu "**System**":
         * Enable `Wait for network at boot`
     * Menu "**Localisation Options**":
         * Generate locales as needed
   > [!NOTE]
   > Depending on the OS version, the menu structure may vary.
   
  > **Alternative step by step installation method:** [step by step](SW_InstallPiStepbyStep) (not really recommended, but nevertheless cool ...)

### 2. Update your OS and reboot:

      $ sudo apt update
      $ sudo apt upgrade
      $ sudo shutdown -r now


### 3. Install required software:


* Python 3 should be already installed by default; if not, install it manually:

      $ sudo apt -y install python3

* Python lib commentjson allows comments in the configuration file

      $ sudo apt -y install python3-commentjson


      

### 4. Optional prerequisites

#### a) Only for a RaspBerry Pi:
* Install GPIO libs _(Raspberry Pi only)_

      $ sudo apt -y install python3-pigpio


* Start pigpio daemon _(Raspberry Pi only)_

      $ sudo systemctl start pigpiod

* Check if daemon is running: _(Raspberry Pi only)_

      $ sudo systemctl status pigpiod
    should say "running"...

* Enable pigpio daemon to start at boot: _(Raspberry Pi only)_

      $ sudo systemctl enable pigpiod


#### b) Only if module CH340 is to be used (all hardware platforms):
* Install additional python lib for serial communications

      $ sudo apt -y install python3-serial

#### c) Only if module ED1000 is to be used (all hardware platforms):
* Install python libs for handling FSK

      $ sudo apt -y install python3-numpy python3-scipy python3-pyaudio

>[!NOTE] 
>The software dependencies listed here are sufficient for "normal" piTelex use. 
>More specific piTelex modules may require further python packages which are listed on the resp. [module page](https://github.com/fablab-wue/piTelex/wiki/SW_Modules).

### 5. Download and install `piTelex`
There are two methods to download and install the piTelex software.

* **Github** provides access to the development repositories of piTelex. Here you can obtain the newest versions of piTelex, but on the other hand, there is a (small) risk to download also the latest bugs :-)

* **Release Archives** are statically packed and tested snaphots of the github repository. This ensures a definite software version which only contains the well known bugs :-)

Decide for yourself...

#### a) Using git

* Install github

      $ sudo apt -y install git

* Clone the github repository as normal user, i.e. _without_ **sudo**
      
      $ cd ; git clone https://github.com/fablab-wue/piTelex.git

  This will put the complete software tree in a directory `piTelex` in your home directory.

> [!NOTE]
> If you plan not to use the master branch, select your favourite branch with<br>
> `git clone -b <name_of_the_branch> https://github.com/fablab-wue/piTelex.git`

#### b) Using a release archive
    
* Download the desired zip- or tar.gz-Archive from https://github.com/fablab-wue/piTelex/releases and extract it to the home directory of user pi:

         $ cd
         $ wget https://github.com/fablab-wue/piTelex/archive/refs/tags/<release>.zip
         $ unzip <release>.zip> 

  --or--

         $ cd
         $ wget https://github.com/fablab-wue/piTelex/archive/refs/tags/<release>.tar.gz
         $ tar xfvz <release>.tar.gz

  where \<release\> is \<year\>-\<month\>, e.g. "2025-02".

  This ends up  with a subdirectory `piTelex-<release>` containing the complete piTelex software.

* Rename `piTelex-<release>` to `piTelex` or put a symbolic link to it:

        $ mv piTelex-<release> piTelex

  --or--

        $ ln -s piTelex-<release> piTelex

>[!NOTE]
>Renaming or linking is not mandatory, but all standard instructions assume that the piTelex software is located in the directory `$HOME/piTelex`. If you choose not to rename or link, you must ensure that you adjust the path details where necessary.

>[!NOTE]
> Putting a link is preferred over renaming, because it allows you to hold different releases under your home directory and to activate a certain release by linking it to "piTelex".


### 6. Finalize the installation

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

    Chances are that piTelex' configuration still doesn't meet your environment. You may try to select the correct mode by specifying [command line arguments](SW_ConfigCmdLine), but really fine grained control can only be achieved by editing the [configuration file](SW_ConfigJSON) to reflect your needs. Now it's time to read the pages about the [Configuration](SW_Config) of your system in detail. 

    You can take the actual configuration file `telex.json` as a starting point and develop it to your needs. Another approach is to [let piTelex generate a stripped down initial version](https://github.com/fablab-wue/piTelex/wiki/SW_ConfigInitial) of telex.json (which also needs fine tuning, but might reflect your needs more closely right from the start).

    If the trouble persists, consult the [Debugging section](SW_DebugLog) for further tips. 
    In the meantime you may stop piTelex with Ctrl-C (possibly twice) or by entering `<ESC>`exit`<Enter>`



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

> [!Note]
> Depending on your python environment/setup you have to use the programs `python3` and `pip3` instead.

  Ideally, your terminal will present you a freshly blanked screen and after a couple of seconds a line "**-=TELEX=-**" and a flashing prompt.
  If this happens, sit back and go for a cup of coffee :1st_place_medal:  . 
  But chances are that you will encounter a bunch of error messages. Don't give up :-)
  piTelex isn't configured yet to meet your hardware environment. You may try to select the correct mode by specifying [command line        arguments](SW_ConfigCmdLine), but really fine grained control can only be achieved by editing the [configuration file](SW_ConfigJSON) to     reflect your needs. Now it's time to read the pages about the [Configuration](SW_Config) of your system. If the trouble persists, consult the [Debugging section](SW_DebugLog) for further tips. 

 In the meantime you may

  * Stop piTelex with Ctrl-C (possibly twice) or by entering `<ESC>`exit`<Enter>`

