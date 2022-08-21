## RSS File Writer

The RSS file writer tool resides in piTelex' subdirectory RSS and is part of the newsfeed functionality of piTelex. While the module [DevNews](SW_DevNews) is responsible for printing incoming messages at the teleprinter, `rssFileWriter.py` is respnsible for collecting messages from selectable RSS newsfeeds. It takes several command line parameters:

### Command Line Arguments

| Arg. <br>short | Arg. <br>long | Default | Description | 
|:--- | :----| :--- | :--- |
| -u  |--feedurl | https://www.faz.net/rss/aktuell|RSS feed URL
|-t   |--timeout| 10| timeout(seconds) between fetching feed updates
|-f   |--forget-past|false|Don't look back"
|-p   |--ouput-path|./| Output files path (where [DevNews](SW_DevNews) looks for messages)
|-n   |--visible-name|empty|Prepend this string to each heading
|-s   |--split-lines|69|Insert a linebreak after n characters

#### Example (linux):

    python3 ./rssFileWriter.py -f -s 65 -n ARD-Tagesschau  -p ./news/ -u https://www.tagesschau.de/xml/rss2

will collect messages from German TV (ARD) news magazine (Tagesschau), reformat it for TTY capabilities and store the output under ./news/.
< Hint: Remember to create the output path before calling rssFileWriter.py

The RSS subdirectory contains a small bash helper script `rss-feed` for Linux that allows you to start/stop several RSS feeds simultaneously.
It is configured by a few varaibles you will find in the first lines of code:

Var|default|Description|
|:---|:---|:---|
RSSROOT|/home/pi/piTelex/RSS-feed | base directory for the RSS news data
NEWS|$RSSROOT/news| see -p above
LOG|$NEWS/log| Directory for logfiles|
LINELENGTH|65| see -s above
CFG|$RSSROOT/newsfeeds.cfg| file which holds the information about the RSS feeds to monitor.



For every newsfeed you want to install, create an entry in the CFG file newsfeeds.cfg.
  Each entry consists of a single line which holds the short identifier (name) of the feed, 
  followed by the corresponding url, separated by whitespace.
  The identifier must not contain whitespace.
  '#' as first non-whitespace-char in a line marks it as comment.
  Empty lines are permitted.

Finally, the script can be called as follows:

|Cmd|Description |
|:---|:---|
`rss-feed start` | fire up all enabled newsfeeds or "rss-feed start {feedname}" to start a single feed listed in the config file.
`rss-feed status`| list all running newsfeeds.
`rss-feed stop`  | stop all running newsfeeds or "rss-feed stop {feedname}" to stop a single feed.
`rss-feed list`  | list all enabled newsfeeds.
`rss-feed help`  | display help 




    