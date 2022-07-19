## Debugging and Logging Options

If something doesn't work as expected, there are a few options that can help to identify the problem.
ErrorLog / ErrLogLevel
Transcript file
Screen info

Module|Parameter|Default|Type or range|Comment
------|---------|-------|-------------|-------
||||
(Global)|debug|3|1 .... 5|Debug level (will be deprecated soon)
(Global)|errorlog_path|error_log|string|Directory path for Error log

#### debug:
Really useless, in fact. No more function nowhere in the program code. Should be removed ASAP :-)

#### errorlog_path:
Useful for debugging. Can be configured by parameter `errorlog_path`. Specifies the directory where piTelex will put its logging output.
Verbosity can be enlarged by editing the main file `telex.py` and changing the value of `ERRLOG_LEVEL` e.g. from `INFO` to `DEBUG` by uncommenting the relevant line:

    ```python
    # Default log level for all modules
    ERRLOG_LEVEL = logging.INFO
    #ERRLOG_LEVEL = logging.DEBUG
   ```

Bzgl. der Logtiefe, hier gibt's drei Informationsquellen:

    Zur Fehlersuche ist der schon gezeigte Error-Log gut. Die Module, an denen ich meine Finger hatte, haben i.d.R. eine gute Logtiefe und aus der Meldung kann man auf die Codestelle rückschließen, die dort wichtigen Parameter sollten in der Meldung eingebettet sein. Wenn man's genauer wissen will, kann man folgendes tun: In telex.py den Abschnitt

    Code: [Alles auswählen](https://www.telexforum.de/viewtopic.php?t=1813&start=200#)

    # Default log level for all modules
    ERRLOG_LEVEL = logging.INFO
    #ERRLOG_LEVEL = logging.DEBUG

    suchen und das Doppelkreuz am Anfang der logging.DEBUG-Zeile entfernen. Achtung, der Error-Log kann dann je nach verwendeten Modulen relativ schnell wachsen.
    Die Trace-Datei mit dem Log-Modul aktivieren, also in telex.json den Abschnitt mit "type": "log" finden und aktivieren ("enable" = true). Die Trace-Datei enthält alle Daten und Kommandos (ESC-*), die durch die zentrale Schleife laufen, in der richtigen Reihenfolge. Insbesondere lässt sich hier der Zeitablauf des FS-Anlaufs nachvollziehen.
    Bei ED1000-Problemen lässt sich [recv_debug.log](https://github.com/fablab-wue/piTelex/wiki/SW_DevED1000) aktivieren, dort werden die erkannten Signalpegel mitgeschrieben (die man dann auswerten kann, siehe Unterverzeichnis ED1000). Achtung, Datei wächst sehr schnell, nur zur Fehlersuche!
    Auf Netzwerkebene lässt sich mit Wireshark gut arbeiten, Hilfsskripte dazu sind im Verzeichnis tshark (textbasierte Variante für Ferneinsatz, die erzeugten Dateien lassen sich mit der GUI anzeigen). Da ist auch ein Skript dabei, um alles 24/7 aufzuzeichnen.