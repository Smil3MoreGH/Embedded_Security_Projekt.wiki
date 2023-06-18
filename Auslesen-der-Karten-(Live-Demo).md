# Serial Ausgabe:

Bei meinem Code wird folgendes ausgegeben wenn ich versuche eine EMV Karte zu lesen.

![image](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/fa75ef2e-9409-4f3c-87a2-5105b066a885)

# Karte gehackt?

Das Auslesen des UID-Wertes (Unique Identifier) und des Blocks 4 einer EMV-Kreditkarte mit einem gewöhnlichen NFC-Lesegerät reicht nicht aus, um die Karte zu klonen oder nicht autorisierte Transaktionen durchzuführen. Hier ist der Grund dafür:

## UID-Wert:
Die UID ist eine eindeutige Kennung, die jeder kontaktlosen Karte bei der Herstellung zugewiesen wird. Sie dient als Mittel zur Unterscheidung einer Karte von einer anderen. Die UID allein liefert jedoch keine sensiblen Informationen über den Karteninhaber oder die kryptografischen Schlüssel der Karte. Es ist nicht möglich, eine komplette EMV-Kreditkarte zu klonen oder Transaktionen allein auf der Grundlage der UID durchzuführen.

## Block 4:
In Block 4 einer Mifare Classic-Karte (auf der einige EMV-Karten basieren) werden in der Regel nicht sensible Daten wie Kartenseriennummern oder anwendungsbezogene Informationen gespeichert. Er enthält nicht die kritischen Informationen, die zum Klonen oder zur Durchführung nicht autorisierter Transaktionen mit einer EMV-Karte erforderlich sind.

EMV-Kreditkarten verwenden fortschrittliche kryptografische Protokolle und in den Chip eingebettete Sicherheitselemente, um die Sicherheit der Transaktionen zu gewährleisten. Diese Chips sind so konzipiert, dass sie Manipulationen widerstehen, sensible Daten schützen und eine sichere Authentifizierung mit der Infrastruktur des Kartenausstellers durchführen.

Um eine EMV-Kreditkarte zu klonen, müsste ein Angreifer die kryptografischen Schlüssel der Karte extrahieren, die sicher im Chip der Karte gespeichert sind. Dies ist eine hochkomplexe und schwierige Aufgabe, die physischen Zugang zur Karte und fortgeschrittene Kenntnisse in Reverse Engineering und Kryptografie erfordert.

Zusammenfassend lässt sich sagen, dass das Auslesen der UID und nicht sensibler Daten von einer EMV-Kreditkarte mit einem herkömmlichen NFC-Lesegerät zwar möglich ist, aber kein wesentliches Risiko für die Sicherheit des Karteninhabers darstellt. Die kritischen Sicherheitsmerkmale von EMV-Karten, wie die kryptografischen Schlüssel und die sicheren Authentifizierungsmechanismen, bleiben im sicheren Chip geschützt und sind durch solche einfachen Lesevorgänge nicht zugänglich.