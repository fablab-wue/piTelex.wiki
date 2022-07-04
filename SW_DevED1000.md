# Device Module "DevED1000"

TODO...

## Module Information

### System

| System | Comments |
| --- | --- |
| RPi | unknown
| PC Linux | unknown
| PC Windows | BETA working
| Mac | unknown

### Dependencies

| Python<br>Module | Install | Anaconda |
| --- | --- | --- |
| pyaudio | pip install pyaudio | conda install pyaudio
| numpy | ? | -included-
| scipy | ? | -included-

### Command Line Arguments

    -E
    --ED1000

### Config File Parameter
| Param | Default | Range / Type | Description|
|-------|---------|--------------|------------|
|recv\_squelch|100|positive integer|Defines the power threshold below which the filter output for A/Z level is ignored; if needed, can be determined experimentally using helper script ED1000/squelch\_check.py (see docstring inside).
|recv\_debug|false|false / true|If true, output recv\_debug.log file inside which the repective filter power output levels for every sample are recorded. Use only for debugging (file will grow quickly).
|send\_WB\_pulse|false|false / true|If true, send pulse to signal ready-to-dial condition like with the current interface.
|unres\_threshold|100|positive integer|Duration in ms that piTelex waits for the teleprinter, after it started sending Z level, until the teleprinter returns the Z level to signal readiness state. Raise if the teleprinter needs more time to start up for special setups, e.g. when switching mains using ESC-TP0/TP1 commands.
|recv\_f0|2250|number|RX frequency 0 in Hz (A level)
|recv\_f1|3150|number|RX frequency 1 in Hz (Z level)
|devindex|null|null or positive integer (0 included)|pyaudio‘s device index for the intended audio device; use ED1000/audiotest.py to list currently available devices.
|baudrate|50|50, 75, 100|Baud rate
|send\_f0|500|number|TX frequency 0 in Hz (A level)
|send\_f1|700|number|TX frequency 1 in Hz (Z level)
|zcarrier|false|false / true|If true, piTelex will send continous A level in idle state. Most teleprinters don‘t need this.

## Description

TODO
   * Detect your soundcard (must be plugged in...):

        sudo python3 ~/piTelex/ED1000/audiotest.py

     should yield the ID of the soundcard. 
      
      * Enable ED1000 module in the config file and set the appropriate `device_id` of your soundcard

#### Hints (from Björn):

Bei ED1000 am PC muss ggf. noch die richtige Audioquelle ermittelt und konfiguriert werden. Dazu gibt es das Hilfsskript `ED1000/audiotest.py`, damit kann man ermitteln, ob pyaudio funktioniert und man bekommt eine Liste aller für pyaudio sichtbaren Audiogeräte. 
Weiterhin wichtig ist, dass das Gerät im Mixer laut genug eingestellt ist (z.B. mit alsamixer, F6 zum Auswählen des Geräts) und als Aufnahmequelle der entsprechende Kanal ausgewählt und laut genug ist. Automatischer Krimskrams wie "auto gain control" sollten aus sein. Meist funktioniert es dann direkt, falls nicht gibt es noch ein Hilfsskript, mit dem man gute Werte für die Rauschunterdrückung (recv_squelch) schätzen kann.
Dann gibt es noch unres_threshold -- das ist die Reaktionszeit der Hardware auf den Online-Befehl. Das muss typischerweise dann erhöht werden, wenn du eine "Sparschaltung" benutzt. Am PC wohl eher unwahrscheinlich.
Dann gibt's noch eine Möglichkeit, ALSA zum beidseitigen Mithören des Audiosignals bei laufendem piTelex aufzusetzen. Ggf. auch gut zur Fehlersuche.

## Implementation

<img src="img/ED1000FSK2.png" width="780px">

For sending a character the transmitter switches between the corresponding frequency with the giver baud rate.

> In development:
> 
<img src="img/ED1000FSK3.png" width="441px">

TODO

### Using IIR-Filter

<img src="img/ED1000IIR.png" width="300px">

 * Slice samples in 5ms pieces
 * Filter each slice for 2250HZ and 3150Hz:

       filter_bp = signal.iirfilter(4, [f/1.05, f*1.05], rs=40, btype='band',
                    analog=False, ftype='butter', fs=sample_f, output='sos')

 * Get average of abs() per slice per frequency
 * Compare values of both frequencies to get bit value (0/1)

 ### Using FFT...

See also [Frequency Shift Keying (FSK)](P_ED1000_FSK)


 ...
