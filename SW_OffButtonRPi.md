## OFF-button on Raspberry Pi

If you plan to use a Raspberry Pi of any kind and plan not to power it up all the time, it is heavily recommended to use this option, to ensure to not mess up your SD-card, your linux-installation and last but not least your Pi. A power off button allows to shutdown the Rpi properly before cutting the power

> IMPORTANT: For using this functionality, it is important, to enable the "secure power off" feature of the Raspberry Pi on first startup.

First, navigate to `/boot/config.txt`, then insert the code-lines below in section "[all]" right at the bottom of the document:

```
# Shutdown-button
dtoverlay=gpio-shutdown,gpio_pin=21
```
The value '21' represents the GPIO number. GPIO-21 is connected to pin 40 at RPi-connector

