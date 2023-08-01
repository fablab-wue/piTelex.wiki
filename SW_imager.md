# Using `Raspberry Pi imager`

All Raspberries support 32-bit images. For piTelex, this is sufficient. Furthermore, the Lite Version is recommended especially for use with smaller Raspis. Downloads and system upgrades will take significantly less time with the light version, and piTelex really only uses the "naked system" without any desktop apps.

* ## Call the imager tool and click "Select OS":

  ![Imager Main window](img/Imager_main.png)

* ## Select "Other Raspberry OS"

  ![How to select the OS version](img/Imager_select-OS-other.png)

* ## Select the Lite Version:

  ![How to select the Lite Version](img/Imager_select-OS-lite.png)

* ## Configure the download image for use with your environment:

  Click the gear wheel button to enter the configuration window.

  ![How to configure the download (1)](img/Imager_select-setup.png)

  Now enter the values:

  * set hostname 

  * set username (usually "pi") and password for login 

  * activate the ssh server

  * configure WiFi (SSID and credentials, Country)

  * configure timezone and keyboard locale

  **Don't forget to save your settings!**

  ![How to configure the download (2)](img/Imager_config-OS.png)

* ## Select your SD CARD (min. 8 GB in size)

  ![How to select the SD Card](img/Imager_select-card.png)

* ## Now everything should be prepared for a succesful download. Click "Write" to start the Transfer.

  ![Write](img/Imager_select_Write.png)