# Arduino Projektaufbau

![RFID drawio (1)](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/4d6c241a-8e7b-4d81-bc3f-d3ce6b881d5c)

## Arduino IDE

-   [Arduino IDE 1.8.19](https://www.arduino.cc/en/software)

### Arduino Libraries

`#include <Wire.h>`
`#include <PN532_I2C.h>`
`#include <PN532.h>`
`#include <NfcAdapter.h>`

-   ["Wire.h"](https://github.com/esp8266/Arduino/blob/master/libraries/Wire/Wire.h)
-   ["PN532_I2C.h"](https://github.com/nurun/arduino_NFC/blob/master/PN532_I2C.h)
-   ["PN532.h"](https://github.com/nurun/arduino_NFC/blob/master/PN532_I2C.h)
-   ["NfcAdapter.h"](https://github.com/don/NDEF/blob/master/NfcAdapter.h)

## Hardware

-   HW01: Arduino Uno Rev3 SMD.
-   HW02: PN532


### HW01: Arduino Uno

![A000073_00 front_643x483](https://user-images.githubusercontent.com/73059580/172916459-9e59e526-422c-4f23-bdc3-c4eb3f3992be.png)

#### Übersicht
Der Arduino Uno Rev3 SMD ist ein Mikrocontroller-Board auf Basis des ATmega328.
Es verfügt über 14 digitale Eingangs-/Ausgangs-Pins (von denen 6 als PWM-Ausgänge verwendet werden können), 6 analoge Eingänge,
einen 16-MHz-Keramikresonator (CSTCE16M0V53-R0), einen USB-Anschluss, eine Stromversorgungsbuchse, einen ICSP-Header und eine Reset-Taste.

#### Programmierung
Der Arduino Uno kann mit der (Arduino Software (IDE)) programmiert werden.
Der ATmega328 auf dem Arduino Uno ist mit einem Bootloader vorprogrammiert, mit dem der Code auf das Board geladen werden kann, ohne einen externen Hardware-Programmierer verwenden zu müssen. Er kommuniziert mit dem ursprünglichen STK500-Protokoll (Referenz, C-Header-Dateien).

Der Quellcode der ATmega16U2 Firmware ist im Arduino Repository verfügbar.


### HW02: PN532

![image](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/6f22dca2-330f-4f55-9611-d040f422814a)

#### Übersicht
PN532 ist ein hochintegriertes Transceivermodul für die kontaktlose Kommunikation bei 13,56 MHz, das auf dem Mikrocontrollerkern 80C51 basiert und verschiedene Karten- und Lese-/Schreibbetriebsarten unterstützt.

Datasheet PN532: https://www.nxp.com/docs/en/nxp/data-sheets/PN532_C1.pdf

#### Merkmale
* 80C51-Mikrocontroller-Kern mit 40 KB ROM und 1 KB RAM
* Unterstützt ISO/IEC 14443A/MIFARE
* Unterstützt ISO/IEC 14443B (nur Lese-/Schreibmodus)
* Bis zu 50 mm Betriebsabstand im Reader/Writer-Modus
* Bis zu 50 mm Reichweite im NFCIP-1-Modus, abhängig von Antennengröße, -abstimmung und -stromversorgung
* Ungefähr 100 mm Reichweite im ISO/IEC 14443A/MIFARE- oder FeliCa-Kartenemulationsmodus
* Möglichkeit der Kommunikation auf der RF-Schnittstelle über 424 kbit/s unter Verwendung externer analoger Komponenten
* Betriebsbereich 2,7 bis 5,5 V Spannungsversorgung

