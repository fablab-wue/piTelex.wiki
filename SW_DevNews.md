# Device Module "News"

## Module Information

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

## Description
The news device monitors a configurable directory for new entries and prints the content of such files at the teleprinter. 
It is only useful in conjunction with the tool [rssFileWriter.py](SW_RSS-FileWriter) from the RSS subdirectory which collects and provides printable files for the news module from configurable RSS-feeds.
Be careful to specify the same `pathname` as for [rssFileWriter.py](SW_RSS-FileWriter)

### News HOWTO

Setting up a couple of newsfeeds requires the following steps:

* identify the URLs of the newsfeed you want to monitor
* in subdirectory `RS-feed`, edit `newsfeeds.cfg` to reflect your newsfeeds (details see [rssFileWriter.py](SW_RSS-FileWriter))
* in `telex.json` 
    * enable device News
    * specify `pathname` corresponding to the configuration of [rssFileWriter.py](SW_RSS-FileWriter)
* restart piTelex to reflect the changes to `telex.json`
* start the newsfeed reader with `RSS-feed/rss-feed start`
* wait for your first news to be printed :-)

The newsfeed reader and the device News run independently fom each other. [rssFileWriter.py](SW_RSS-FileWriter) just monitors the feed(s) and writes the messages to the configured directory. Device News monitors this directory (if configured correctly) for new entries and prints them. To stop the printing of RSSfeeds, it is sufficient to stop [rssFileWriter.py](SW_RSS-FileWriter) e.g. with

    RSS-feed/rss-feed stop

Device News may remain enabled, so that no restart of piTelex is required.
## Implementation

TODO