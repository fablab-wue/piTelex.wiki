# Using `Raspberry Pi imager` (V2.0.2)

All Raspberries support 32-bit images. For piTelex, this is sufficient. Furthermore, the Lite Version is recommended especially for use with smaller Raspis. Downloads and system upgrades will take significantly less time with the light version, and piTelex really only uses the "naked system" without any desktop apps.

* ## Basic settings
  * ### Select the type of Raspberry Pi or "No filter":

    <img src="img/Imager_1_select-noPi.png" align="left">

  * ### Select Other OS / Pi Os Lite 32bit

    <img src="img/Imager_2_select-OS-other.png" align="left">

    <img src="img/Imager_3_select-OS-lite.png" align="left">

  * ### Select the target SD card and click "Next" to proceed to the Preferences

    <img src="img/Imager_4_select-SDcard.png" align="left">

* ## Configure the image

  * ### set hostname 

    <img src="img/Imager_5_config-hostname.png" align="left">


  * ### configure timezone and keyboard locale

    <img src="img/Imager_6_config-locale.png" align="left">

  * ### set username (usually "pi") and password for login 

    <img src="img/Imager_7_config-userpwd.png" align="left">

  * ### configure WiFi (SSID and credentials, Country)

    <img src="img/Imager_8_config-wlan.png" align="left">


  * ### activate the ssh server

    <img src="img/Imager_9_config-ssh.png" align="left">

  * ### Deselect RPi-connect

    <img src="img/Imager_10_config-noRPi-connect.png" align="left">


* ### Write the customized image to SD card

  <img src="img/Imager_11_select-Write.png" align="left">

* ### Confirm the write command

  <img src="img/Imager_12_WriteWarn.png" align="left">

* ### Now the image will be written and verified

  <img src="img/Imager_13_Writing.png" align="left">

  <img src="img/Imager_14_verifying.png" align="left">

* ### Done! Remove the µSD Card from the card reader. 

  <img src="img/Imager_15_done.png" align="left">

