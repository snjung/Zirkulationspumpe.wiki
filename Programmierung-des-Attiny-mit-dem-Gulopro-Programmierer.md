Der Guloprog verfügt zum Anschluss des Mikropozessors über 6 Kabel, die Zurdnung ist wie folgt:

|Farbe|Anschluss|Attiny 85 PIN|
|:--------|:--------:|--------:|
|Rot|VCC|8|
|Schwarz|GND|4|
|Grün|MOSI|5|
|Weiss|MISO|6|
|Blau|SCK|7|
|Gelb|RESET|1|

Pinlayout:\
<pre>
Reset -> 1| U |8 <- 5V
A3 D3 -> 2|   |7 <- D2 A1 SCK
A2 D4 -> 3|   |6 <- D1 PWM MISO
GND ->   4|___|5 <- D0 PWM MOSI
</pre>

**Programmierung des Attiny85 mit Guloprog**


**Windows-Treiber Installieren**
* [Treiber](https://zadig.akeo.ie/) herunterladen und installieren
* Der Guloprog sollte im Gerätemanager nun unter USB-Geräte als USBasp aufgeführt sein


**Einrichten der Arduino IDE**
* Zunächst muss die Attiny-Unterstützung in der Arduino-IDE installiert werden. Gute Anleitung unter [kollino.de](https://www.kollino.de/arduino/attiny-support-unter-arduino-1-6-installieren/)
* Eintrag ergänzen unter Datei -> Voreinstellungen -> Zusätzliche Boardverwalter-URLs\
http://drazzy.com/package_drazzy.com_index.json
* IDE neustarten
* Unter Werkzeuge -> Board -> Boardverwalter AttinyCore installieren
* Unter Werkzeuge -> Board **ATtiny** auswählen
* ATtiny85 als Prozessor auswählen (ohne Bootloader)
* Als Clock 1MHz auswählen (warum genau?)
* Als Programmer **USBasp** wählen
* Korrekten COM-Port auswählen
* Skech *hochladen mit Programmer*
* Hochladen wird abgeschlossen trotz Fehlermeldung *avrdude: set SCK frequency to 187500 Hz*. Diese kann man anscheinend ignorieren.
