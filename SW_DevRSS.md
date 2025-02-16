# Device Module "RSS"


## Description
The news device monitors configurable URLs of RSS services for new entries and prints new entries at the teleprinter. 

It is useful e.g. in conjunction with the tool [rssFileWriter.py](SW_RSS-FileWriter) from the RSS subdirectory which collects and provides printable files for the news module from configurable RSS-feeds.
Be careful to specify the same `pathname` as for [rssFileWriter.py](SW_RSS-FileWriter). 

### System

| System | Comments |
| --- | --- |
| RPi |  beta
| PC Linux | beta
| PC Windows | beta
| Mac | beta

### Dependencies

| Python<br>Module | Install | Anaconda |
| --- | --- | --- |
| feedparser | pip install feedparser | -

### Command Line Arguments
none

### Config File Parameter

| Param | Default | Description |
| :--- | --- | :--- |
| urls | ''| URLs to be monitored, one per line
| format | '' | Formatting rules, see feedparser docomentation

```JSON
    "rss" : {
      "type" : "rss",
      "urls" : [
        "http://rss.cnn.com/rss/edition.rss",
        "http://another.rss.site/"
      ],
      "format" : "{title}\r\n\r\n{description}\r\n{pubDate}\r\n{guid}\r\r---\r\n",
      "enable" : true
    }
```

## Implementation

TODO: Better formatting of messages (lineup...)