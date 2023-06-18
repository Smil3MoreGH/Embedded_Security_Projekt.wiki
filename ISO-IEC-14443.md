# ISO/IEC 14443

ISO/IEC 14443 ist eine Reihe von Normen, die von der Internationalen Organisation für Normung (ISO) und der Internationalen Elektrotechnischen Kommission (IEC) entwickelt wurden. Sie definiert die Anforderungen für Proximity-Karten, auch bekannt als kontaktlose Chipkarten oder RFID-Karten, die für verschiedene Anwendungen wie Zugangskontrolle, Zahlungssysteme und öffentliche Verkehrsmittel verwendet werden können.
## Karten Beispiel:
![image](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/1e39e3a0-8a5f-460e-8709-315848fc57a1)

## Physikalische Eigenschaften:
Die Norm umreißt die physikalischen Eigenschaften von Proximity-Karten, einschließlich ihrer Größe, Form und elektrischen Spezifikationen. Sie definiert die Betriebsfrequenz von 13,56 MHz, die für die kontaktlose Kommunikation weit verbreitet ist.

## Typen von Karten:
Die Karten vom Typ A und B unterscheiden sich zwar in ihren Modulationsverfahren und Kommunikationsprotokollen, aber beide Typen entsprechen der Norm ISO/IEC 14443 und können in verschiedenen Anwendungen wie Zugangskontroll-, Fahrkarten- und Zahlungssystemen eingesetzt werden.

### Typ A (ISO/IEC 14443-1):
Kommunikationsprotokoll definiert in ISO/IEC 14443-2
Datenübertragungsraten von 106 kbps oder 212 kbps
Betriebsabstand von bis zu 10 cm
Antikollisionsmechanismus: "Antikollision und selektive Abfrage".

### Typ B (ISO/IEC 14443-3):
Gleiche Datenübertragungsraten wie bei Typ A: 106 kbps oder 212 kbps
Betriebsabstand von bis zu 10 cm
Antikollisionsmechanismus: "Slot-Zuweisung".

# Sicherheitsmechanismen:
Einzelheiten zu den in ISO/IEC 14443 spezifizierten Sicherheitsmerkmalen.

## Authentifizierung:
ISO/IEC 14443 legt Authentifizierungsprotokolle fest, um die Identität von Proximity-Karten durch den Kartenleser zu überprüfen. Dadurch wird sichergestellt, dass nur autorisierte Karten auf bestimmte Funktionen oder Daten zugreifen können. Die Authentifizierung beinhaltet in der Regel einen Challenge-Response-Mechanismus, bei dem verschlüsselte Nachrichten zwischen der Karte und dem Lesegerät ausgetauscht werden, um ihre Identitäten zu bestätigen.

## Verschlüsselung:
Um die Vertraulichkeit von Daten während der Kommunikation zu schützen, definiert ISO/IEC 14443 Verschlüsselungsmethoden. Die Norm unterstützt verschiedene Verschlüsselungsalgorithmen wie DES (Data Encryption Standard) und AES (Advanced Encryption Standard), die weit verbreitete kryptografische Verfahren sind. Die Verschlüsselung gewährleistet, dass die zwischen Karte und Lesegerät übertragenen Daten nicht ohne Autorisierung abgefangen oder von Unbefugten verstanden werden können.

## Datenintegrität:
ISO/IEC 14443 enthält Mechanismen zur Gewährleistung der Datenintegrität während der Kommunikation. Integritätsprüfungen wie CRC (Cyclic Redundancy Check) oder Nachrichtenauthentifizierungscodes werden verwendet, um sicherzustellen, dass die übertragenen Daten nicht verändert oder manipuliert wurden. Dadurch können unbefugte Änderungen oder Datenverfälschungen erkannt werden.

## Sichere Speicherung:
Proximity-Karten, die der Norm ISO/IEC 14443 entsprechen, verfügen über einen integrierten Speicher zur sicheren Datenhaltung. Die genauen Speichermechanismen werden nicht festgelegt, aber die Norm stellt sicher, dass die Karten Mechanismen für die sichere Speicherung sensibler Informationen bereitstellen. Die Implementierung der sicheren Speicherung kann Techniken wie Verschlüsselung, Zugangskontrollmechanismen und physischen Schutz vor Manipulationen umfassen.

## Schlüsselverwaltung:
ISO/IEC 14443 betont die Bedeutung einer sicheren Schlüsselverwaltung. Die Norm gibt Richtlinien für die Generierung, Verteilung und sichere Speicherung kryptografischer Schlüssel auf der Proximity-Karte und dem Lesegerät vor. Eine effektive Schlüsselverwaltung ist entscheidend, um die Vertraulichkeit und Integrität der Kommunikation zwischen Karte und Lesegerät zu gewährleisten.

## Maßnahmen gegen Klonen:
ISO/IEC 14443 behandelt das Problem des Kartenklonens, bei dem unbefugt Kartendaten kopiert werden, um gefälschte Karten herzustellen. Die Norm enthält Maßnahmen, um das Klonen von Karten zu erschweren, z. B. die Verwendung eindeutiger Identifikatoren und sicherer Authentifizierungsprotokolle. Diese Maßnahmen tragen dazu bei, das unbefugte Kopieren von Karten zu verhindern und die Authentizität von Proximity-Karten zu gewährleisten.

Die Norm definiert sichere Authentifizierungsprotokolle, die während der Kommunikation zwischen Karte und Lesegerät verwendet werden. Diese Protokolle beinhalten den Austausch verschlüsselter Nachrichten und Challenge-Response-Mechanismen, die sicherstellen, dass sich nur echte Karten erfolgreich authentifizieren können. Durch die Implementierung starker Authentifizierungsmethoden wird das Risiko, dass geklonte Karten vom System akzeptiert werden, minimiert.