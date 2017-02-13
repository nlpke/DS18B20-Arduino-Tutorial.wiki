# DS18B20 Arduino Tutorial

The DS18B20 is a cheap temperatur sensor. As the DS18B20 uses an OneWire Protocol you'll have to install the following libraries (they can be found in the library manager):
 * OneWire Library
 * DallasTemperature

In this repository you'll find two sketches:

Every sketch returns the values via the serial monitor at a baud-rate of 9600.

* Sketch A: This sketch returns the current temperature (in °C) and time (seconds since the beginning of the sketch) every two seconds. You may copy&paste these values into LibreOffice or Excel for visualization purposes.

* Sketch B: This sketch returns the current temperature (in °C) every two seconds. Every sixty seconds, the sketch returns the average value of all measurements and the average of the measurements in the last sixy seconds.