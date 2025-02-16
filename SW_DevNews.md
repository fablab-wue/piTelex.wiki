# Device Module "News"


## Description
The news device monitors a configurable directory for new entries and prints the content of such files at the teleprinter. 

It is useful e.g. in conjunction with the tool [rssFileWriter.py](SW_RSS-FileWriter) from the RSS subdirectory which collects and provides printable files for the news module from configurable RSS-feeds.
Be careful to specify the same `pathname` as for [rssFileWriter.py](SW_RSS-FileWriter). 

### System

| System | Comments |
| --- | --- |
| RPi | OK
| PC Linux | OK
| PC Windows | OK
| Mac | OK

### Dependencies

| Python<br>Module | Install | Anaconda |
| --- | --- | --- |
| watchdog | pip install watchdog | -

### Command Line Arguments

    -N PATH
    --news PATH

### Config File Parameter

| Param | Default | Description |
| :--- | --- | :--- |
| pathname | 'news'| Directory to be monitored for printable files

```JSON
       "news": {
            "type": "news",
            "enable": false,
            "newspath": "/home/pi/piTelex/RSS-feed/news/"
          },      
```

## Implementation

TODO