## RSS File Writer

The RSS file writer tool resides in piTelex' subdirectory RSS and is part of the newsfeed functionality of piTelex. It collects messages from a configurable newsfeed, re-formats them according to the limits of an ITA2 teleprinter and stores the output ready for further processing by the module [News](SW_DevNews), which is responsible for printing incoming messages from `rssFileWriter.py` at the teleprinter.

### Requirements

Python<br>module|Install
|:---|:---|
html2text | pip3 install html2text
feedparser| pip3  instal feedparser

### Command Line Arguments

`rssFileWriter.py` takes several command line parameters:

| Arg. <br>short | Arg. <br>long | Default | Description | 
|:--- | :----| :--- | :--- |
| -u  |--feedurl | https://www.faz.net/rss/aktuell|RSS feed URL
|-t   |--timeout| 10| timeout(seconds) between fetching feed updates
|-f   |--forget-past|false|Don't look back"
|-p   |--ouput-path|./| Output files path (where [News](SW_DevNews) looks for messages)
|-n   |--visible-name|empty|Prepend this string to each heading
|-s   |--split-lines|69|max. # of characters per line

#### Example (linux):

    ./rssFileWriter.py -f -s 65 -n ARD-Tagesschau  -p ./news/ -u https://www.tagesschau.de/xml/rss2

will collect messages from German TV (ARD) news magazine (Tagesschau), reformat it and store the output under ./news/.
> Hint: Remember to create the output path before calling rssFileWriter.py

#### Example Printout

```
ARD-Tagesschau  22.08.2022 10:25:29

== erneute zinssenkung soll chinas wirtschaft ankurbeln ==
die people's bank of china hat ein weiteres mal zwei ihrer
leitzinssaetze gesenkt. mit den zinssenkungen versucht die
chinesische notenbank, die schwaechelnde wirtschaft im land
anzukurbeln.  
++++
```

### Helper Script

The RSS subdirectory contains also a small bash helper script `rss-feed` for Linux that allows you to start/stop several RSS feeds simultaneously.
It is configured by a few variables you will find in the first lines of code:

Var|default|Description|
|:---|:---|:---|
RSSROOT|/home/pi/piTelex/RSS-feed | base directory for the RSS news system
NEWS|$RSSROOT/news| Output files path (where [News](SW_DevNews) looks for messages)
LOG|$NEWS/log| Directory for logfiles|
LINELENGTH|65| see -s above
CFG|$RSSROOT/newsfeeds.cfg| file which holds the information about the RSS feeds to monitor.



For every newsfeed you want to install, create an entry in the CFG file newsfeeds.cfg.
*  Each entry consists of a single line which holds the short identifier (name) of the feed, 
*  followed by the corresponding url, separated by whitespace.
*  The identifier must not contain whitespace.
*  '#' as first non-whitespace-char in a line marks it as comment.
*  Empty lines are permitted.

#### Example:

```
# Name of service and URL of service
FAZ 		https://www.faz.net/rss/aktuell/

ARD-Tagesschau	https://www.tagesschau.de/xml/rss2
```

Finally, the script can be called as follows:

|Cmd|Description |
|:---|:---|
`rss-feed list`  | list all enabled newsfeeds from config file
`rss-feed start [feedname]` | fire up all or one specified newsfeed(s) in config file  
`rss-feed status`| list all running newsfeeds
`rss-feed stop [feedname]`  | stop all or one selected running newsfeed(s)
`rss-feed help`  | display help 

> Hint: if necessary, make `rss-feed`executable (`chmod +x rss-feed`)


    