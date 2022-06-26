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

| Param | Default | Description |
| :--- | --- | :--- |
| devindex | None |
| baudrate | 50 |
| send_f0 | 500 |
| send_f1 | 700 |
| recv_f0 | 2250 |
| recv_f1 | 3150 |
| zcarrier | False |

## Description

TODO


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
