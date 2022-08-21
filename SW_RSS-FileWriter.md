## RSS File Writer

The RSS file writer tool resides in piTelex' subdirectory RSS and is part of the newsfeed functionality of piTelex. While the module [DevNews](SW_DevNews) is responsible for printing incoming messages at the teleprinter, `rssFileWriter.py` is respnsible for collecting messages from selectable RSS newsfeeds. It takes several command line parameters:

### Command Line Arguments

| Arg. short | Arg. long | Default | Description | 
|:--- | :--- | :----| :--- | :--- |
| -u  |--feedurl | https://www.faz.net/rss/aktuell|RSS feed URL
|-t   |--timeout| 10| timeout(seconds) between fetching feed updates
|-f   |--forget-past|false|Don't look back"
|-p   |--ouput-path|./| Output files path (where [DevNews](SW_DevNews) looks for messages)
|-n   |--visible-name|empty|Prepend this string to each heading
|-s   |--split-lines|69|Insert a linebreak after n characters