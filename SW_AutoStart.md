## Set up automatic start of telex service at boot:

When your piTelex is finally configured to your needs and everything is working fine, you might want to start pitelex.service automagically at boot time.

### via `systemd` and  `byobu` 

(recommended; tested on _buster_ and _bullseye_):

  * Make sure byobu and screen are installed: 

        $ sudo apt install screen byobu

  * Change to piTelex' subdirectory `systemd`and edit `pitelex.service` to configure piTelex path (WorkingDirectory=,ExecStart=) and user (User=), if needed. (For a standard raspbian installation, the defaults should be OK and need no change.) 

         $ cd ~/piTelex/systemd
         $ vi pitelex.service

      Chances are that `vi` ist not your favourite text editor. Don't panic: any text editor will do, e.g. `nano` is a good choice.

  * Install the service file: 

         $ sudo cp pitelex.service /lib/systemd/system/

  * Configure pitelex to be started on boot: 

         $ sudo systemctl enable pitelex.service

  * Start pitelex service now: 

         $ sudo systemctl daemon-reload && sudo systemctl start pitelex.service

  * Test: 

     * `$ systemctl status pitelex.service` should say _active (running)_.

     * `$ byobu-screen -list` should show the piTelex session as _detached_.

  If everything is fine up to now, piTelex is now running transparently in the background.
  Connect to the console at any time using

         $ byobu-screen

  Detach using `F6`, piTelex will continue to run.

  Start, restart and stop piTelex using systemd service commands:

        $ sudo systemctl [start|stop|restart|status] pitelex.service

  Inside byobu, piTelex can also be terminated using `CTRL-C`, `CTRL-C`. The byobu
  session will also quit. systemd will restart everything after 10 s.

### Alternative Methods:

  1. **rc.local**:
     * Edit rc.local with `sudo vi /etc/rc.local`
     * Before `exit 0` at end add `sudo /home/pi/piTelex/telex.py &`

  1. **crontab**:
     * Edit system crontab file with `sudo crontab -e`
     * Add at end `@reboot /home/pi/piTelex/telex.py -G`
       > Note: See [here](SW_ConfigCmdLine) for more args


---
