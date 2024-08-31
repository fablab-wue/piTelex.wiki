## How to configure piTelex for receiving telexes

Starting from the minimal configuration for a send-only-station with connected telerinter, we have to add definitions for the server part of the i-Telex device. First, we need to define a tcp port where piTelex will listen for connections. The commonly agreed standard port is tcp/2342, but any other port is ok. Please take into account that ports below 1024 cannot be accessed by "normal" user processes. Depending on your local setup / your providers rules, you might have to select a different port and/or 

If you have a local-only setup without internet connection, you must enter the translation between a i-telex-number and a corresponding host ip and port in a local "phonebook" which defaults to the file `userlist.csv`in the piTelex directory. Syntax examples can be found in the file `userlist_example.csv` in the documentation subdirectory of piTelex.

If you want to be reachable by other i-telex stations worldwide, you need internet access. Consider getting a "phonebook entry" in the TNS (german: "Teilnehmerserver"). For details see [SW_DevITelex](SW_DevITelex).

> [!WARNING]
> **Do not touch the setting `tns_dynip_number: 0` in `telex.json` without authorization by the TNS admins!**
>
> Setting tns_dynip_number to anything but 0 will enable dynamic IP updates with i-Telex TNS (Teilnehmerserver, Subscriber Server).
>
> Change to your subscriber number **if and only if**
> * you've got your number approved by i-Telex administrators, and
> * you've chosen dynamic IP update and told i-Telex administrators so, and
> * you've set your `tns_pin: <11111>` properly.


```JSON
# Minimal setup for an i-Telex station with a teleprinter which can receive telexes
{
  "devices": {
    "screen": {
      "type": "screen",
      "enable": true
    },
    "i-Telex": {
      "type": "i-Telex",
      "enable": true,
      "port": 2342,             # tcp port to listen at
      "tns_dynip_number": 0,    # !!!
      "tns_pin": 12345          # !!!
    },
  "myteleprinter": {                 
    "type": "XYZ",
    "enable": true,
    .....
    }
  },
  "continue_with_no_printer": false,  
  "wru_id": "123456 dummy d",         
  "wru_replace_always": false,        
  "dial_timeout": 0                   
}
```
All other devices (logging, archiving a.s.o.) are optional, very often useful, but nevertheless not required for a basic i-Telex station.