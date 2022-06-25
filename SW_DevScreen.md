# Device Module "Screen"
TODO...

## Module Information

### System

| System | Comments |
| --- | --- |
| RPi | OK
| PC Linux | OK
| PC Windows | OK
| Mac | OK

### Dependencies

Windows:
| Python<br>Module | Install | Anaconda |
| --- | --- | --- |
| colorama | pip install colorama | conda install colorama

Linux:
| Python<br>Module | Install | Anaconda |
| --- | --- | --- |
| termios | ? | ?

### Command Line Arguments

    -S
    --noscreen

Use this argument to **disable** the screen

### Config File Parameter

| Param | Default | Values | Description |
| :--- | --- | --- | :--- |
show\_BuZi|true|false / true|If true, show special characters for Bu / Zi on Screen
show\_capital|false|false / true|if true, use capital letters on screen
show\_ctrl|true|false / true|if true, show control sequences on screen
show\_info|false|false / true|if true, show additional info on screen
show\_line|true|false / true|if true, show vertical border line „\|“ on screen

## Description

#### Quick keys for console operation:

| Key | `<ESC>`-Sequence | function | description|
|-----|----------------|----------|------------|
| `<Insert>` | `<ESC>`at`<enter>` | AT | start outgoing call ("**A**nruf-**T**aste") |
| `<Del>` | `<ESC>`st`<enter>` | ST | end an (outgoing) call ("**S**chluss-**T**aste") |
| `<Home>` | `<ESC>`lt`<enter>` | LT | enter local mode ("**L**okal-**T**aste")  |
| @ | | WRU| Request answerback ("Kennungsgeber") from remote machine|
| # | | ID | Send local answerback ("Kennungsgeber") |
| _ | | ZV<br>LF| Line Feed |
| % | | Bell |
| $ | | | Expands to "The quick brown fox jumps over the lazy dog." |
| `<backspace>` | |  | Expand to "e e e" |

#### More short commands
As already described above, the following `<cmd>`s can be used, embedded between `<ESC>`and `<Enter>`:

| cmd | Description|
|-----|------------|
| ry  | print 1 row of "ryryryry...."
| fox | print "the quick brown fox jumps over the lazy dog"
| pelze | print "kaufen sie jede woche vier gute bequeme pelze xy 1234567890"
| abc | print "abc...xyz 12...90 .,-+=/()?'%"
| a1 | print "a1b2c3d4....x4y5z%"
| lorem | print 7 lines of blind text ("lorem·ipsum·dolor·sit·amet,·consectetur·adipisici·elit,..."
| logo | print piTelex logo as Baudot Art (takes 8 lines) 
| test | print 6 lines of ".-=x=-.-=x=-. ...."





## Implementation

TODO