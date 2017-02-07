DS18B20 und Arduino

Der DS18B20 ist ein günstiger Temperatursensor. In diesem Repository befindet sich Beispielcode für die Ansteuerung des Sensors. Für die Ansteuerung werden zwei Libraries benötigt:

* **OneWire-Library** - _Verfügbar im Arduino Bibliothekenmanager_
* **Arduino-Temperature-Control-Libary** [[HIER VERFÜGBAR]](https://github.com/milesburton/Arduino-Temperature-Control-Library)

Dieses Repository enthält zwei Arduino-Sketche:

* Sketch-A: Dieser Sketch gibt im zwei-Sekunden Rythmus die Temperatur als °C in folgendem Format aus: TIME-TEMP (also z.B. 6-20 für 20°C nach 6 Sekunden). Diese Werte lassen sich dann in LibreOffice oder Excel einfügen und visualisieren

* Sketch-B: Dieser Sketch gibt ebenfalls im zwei-Sekunden Rythmus die Temperatur als °C aus. Zu jeder vollen Minute wird der Gesamt-Durchschnittswert sowie der Durchschnitt in der letzten Minute angezeigt.

*Code auf den Arduino laden:*
* 1. Arduino-IDE installieren und öffnen ([DOWNLOAD HIER](https://www.arduino.cc/en/Main/Software))
* 2. Arduino Board mit dem Computer verbinden
* 3. Arduino-IDE starten und Board einstellen 
* 4. Sketch kopieren und uploaden
* 5. Über den seriellen Monitor (Lupen-Symbol) kann die Ausgabe des Arduinos betrachtet werden

