# NFC - Near Field Communication

RFID (Radio Frequency Identification) und NFC (Near Field Communication) sind verwandte Technologien, aber sie sind nicht dasselbe. NFC basiert auf der RFID-Technologie.
RFID ist ein allgemeiner Begriff für ein System, das Funkwellen zur Identifizierung und Verfolgung von Objekten oder Personen nutzt.
NFC hingegen ist eine spezielle Untergruppe der RFID-Technologie, die in einem kürzeren Bereich (in der Regel einige Zentimeter) und mit einer höheren Frequenz (13,56 MHz) arbeitet. NFC wurde entwickelt, um die Kommunikation zwischen zwei Geräten in unmittelbarer Nähe zu ermöglichen, z. B. zwischen einem Smartphone und einem NFC-fähigen Tag oder einem anderen Smartphone. Die NFC-Technologie unterstützt sowohl das Lesen als auch das Schreiben von Daten auf NFC-Tags.

![image](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/cae0e00c-af10-4730-8988-30102d9087d9)

# Die NFC-Technologie besteht aus drei verschiedene Betriebsmodi:

## Card Emulation Mode:
In diesem Modus kann Ihr Smartphone eine kontaktlose Karte emulieren, was verschiedene Funktionen ermöglicht. Sie können Ihr Smartphone zum Beispiel für den Zugang zu Hotelzimmern oder für den Zutritt zu Ihrem Arbeitsplatz verwenden, wobei der Zeitpunkt des Zugangs aufgezeichnet wird. Ihr Smartphone kann auch als Ersatz für eine Kreditkarte dienen, so dass Sie Zahlungen vornehmen können, indem Sie Ihr Gerät einfach in die Nähe eines Zahlungsterminals halten.

## Reader/Writer Mode:
In diesem Modus kann Ihr Smartphone den Inhalt von in Gegenständen eingebetteten NFC-Chips lesen. Diese Funktion wird häufig bei Smartpostern verwendet. Wenn Sie Ihr Smartphone in die Nähe des eingebetteten Chips auf einem Plakat halten, wird automatisch eine mobile Webseite geöffnet, über die Sie direkt Konzertkarten kaufen oder Spenden tätigen können. Ihr Smartphone dient als Werkzeug, um den Inhalt des Chips in diesen Anwendungen zu lesen.

## Peer-to-Peer Mode:
In diesem Modus können zwei Smartphones oder ein Smartphone und ein Tablet eine Kommunikation miteinander aufbauen. Dies ermöglicht die Übertragung von Daten, Kontakten und Bildern zwischen mobilen Geräten. Der Peer-to-Peer-Modus ermöglicht die nahtlose gemeinsame Nutzung von Informationen und Inhalten zwischen kompatiblen Geräten

## Datenblatt:
* Die NFC-Technologie ist weltweit standardisiert und bietet ein breites Spektrum an Anwendungsmöglichkeiten - Industrie, Logistik, Marketing, Automotive etc.
* Gemäß dem internationalen Übertragungsstandard beträgt die Frequenz 13,56 MHz und basiert auf dem ISO14443-Standard oder ISO15693
* Maximale Entfernung bis zu 5 cm und schneller Übertragungsaufbau
* Jeder NFC-Chip hat eine weltweit eindeutige Identifikationsnummer. So wird jedes Produkt einzigartig, nachvollziehbar und ein Original.
* Die Daten auf dem Chip können jederzeit ergänzt, ausgelesen und geändert werden

![image](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/84a1f89b-a939-40c7-b660-2dd46ffc8699)

# Verschieden Arten von Tags
## Tag 1 Typ:
Der Tag 1-Typ basiert auf dem ISO14443A-Standard. Diese NFC-Tags können gelesen und wiederbeschrieben werden, und der Benutzer kann den Tag so konfigurieren, dass er nur gelesen werden kann. Der verfügbare Speicherplatz beträgt 96 Byte, was mehr als ausreichend ist, um eine Website-URL oder andere kleine Datenmengen zu speichern. Die Speichergröße ist jedoch auf bis zu 2 KByte erweiterbar. Die Kommunikationsgeschwindigkeit dieses NFC-Tags beträgt 106 kbit/s. Aufgrund seiner Einfachheit ist dieser Tag-Typ kostengünstig und ideal für viele NFC-Anwendungen.

## Tag 2-Typ:
Der NFC-Tag-2-Typ basiert ebenfalls auf ISO14443A. Diese NFC-Tags können gelesen und wiederbeschrieben werden, und der Benutzer kann das Tag so konfigurieren, dass es schreibgeschützt ist. Die Basisspeichergröße dieses Tag-Typs beträgt nur 48 Byte, kann aber auf 2 KByte erweitert werden. Auch hier beträgt die Kommunikationsgeschwindigkeit 106 kbit/s.

## Tag 3-Typ:
Der NFC-Tag-3-Typ basiert auf dem FeliCa-System von Sony. Er hat derzeit eine Speicherkapazität von 2 KByte und die Datenübertragungsgeschwindigkeit beträgt 212 kbit/s. Dementsprechend ist dieser NFC-Tag-Typ besser für komplexere Anwendungen geeignet, obwohl er höhere Kosten pro Tag verursacht.

## Tag 4 Typ:
er NFC-Tag-4-Typ ist so definiert, dass er mit den Normen ISO14443A und B kompatibel ist. Diese NFC-Tags werden bei der Herstellung vorkonfiguriert und können entweder gelesen/wiederbeschreibbar oder nur gelesen werden. Die Speicherkapazität kann bis zu 32 KByte betragen und die Kommunikationsgeschwindigkeit liegt zwischen 106 kbit/s und 424 kbit/s.

Aus den Definitionen der verschiedenen NFC-Tag-Typen geht hervor, dass sich die Tags vom Typ 1 und 2 stark von den Tags vom Typ 3 und 4 unterscheiden, da sie eine andere Speicherkapazität und einen anderen Aufbau haben.

Typ-1- und Typ-2-Tags sind Dual-State-Tags und können entweder lesen/schreiben oder schreibgeschützt sein. Typ 3- und Typ 4-Etiketten sind schreibgeschützt, wobei die Daten bei der Herstellung oder mit Hilfe eines speziellen Schreibgeräts eingegeben werden.