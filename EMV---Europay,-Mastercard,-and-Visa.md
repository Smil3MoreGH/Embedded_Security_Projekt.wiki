# EMV - Europay, Mastercard, and Visa

EMV bezieht sich auf den globalen Standard für sichere Zahlungstransaktionen mit Chipkarten. Es verbessert die Sicherheit von Transaktionen an physischen Verkaufsstellen. EMV nutzt den eingebetteten Mikroprozessor-Chip in der Karte zur Generierung dynamischer Transaktionsdaten, zur Kartenauthentifizierung und sicheren Transaktionsverarbeitung. EMV-Karten können kontaktbasierte und kontaktlose Schnittstellen nutzen.

NFC hingegen ist eine drahtlose Kommunikationstechnologie, die kontaktlose Interaktionen zwischen Geräten ermöglicht. NFC basiert auf elektromagnetischer Induktion und ermöglicht die Kommunikation zwischen NFC-fähigen Karten, Tags oder Geräten und Smartphones. NFC-fähige Zahlungskarten, auch bekannt als kontaktlose oder "Tap-and-Go"-Karten, ermöglichen bequeme und sichere Zahlungen durch einfaches Antippen an NFC-fähigen Terminals. Diese Transaktionen entsprechen den EMV-Standards für sichere Kommunikation und Authentifizierung.

Obwohl EMV-Chipkarten NFC unterstützen können, besitzen nicht alle EMV-Karten NFC-Funktionen. EMV und NFC sind miteinander verbundene, aber unterschiedliche Technologien, die zusammenarbeiten, um sichere und bequeme Zahlungen zu ermöglichen.

# Transaktionsablauf EMV
Die EMV-Norm wird ständig weiterentwickelt und umfasst neue Sicherheitsmechanismen wie die dynamische Datenauthentifizierung (DDA).

Sie basiert auf der Public-Key-Kryptografie, in der Regel der RSA-Kryptografie. Jede EMV-Chipkarte enthält ein eindeutiges öffentliches und privates Schlüsselpaar, das bei der Authentifizierung verwendet wird.

Nach Aufforderung durch das Terminal verwendet die Karte einen Schlüssel, um einen gültigen kryptografischen Code zu erzeugen, der an das Terminal zurückgesendet wird.

Dieser Code ist einzigartig für diese Transaktion und beweist, dass die Karte echt ist. Das Terminal verwendet den zweiten Schlüssel, um den von der Karte zurückgesendeten Code zu validieren.

![image](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/eaff8815-3683-4106-8c6b-b5da6028f33a)

# Kreditkarten "Skimming"

Die notwendigen Transaktionsdaten werden sicher und verschlüsselt auf dem Chip gespeichert. Auf diese Daten kann nur durch Eingabe der PIN zugegriffen werden, ansonsten bleiben sie unzugänglich. Das bedeutet, dass gängige Betrugsmethoden wie "Skimming", bei dem Betrüger Kopien der Karte erstellen, unwirksam sind. Außerdem reicht das einfache Ausspähen der PIN nicht aus, um Zugang zum Konto zu erhalten.

Es ist jedoch wichtig zu wissen, dass der EMV-Chip zwar eine hohe Sicherheit bietet, Kartenbetrug und -missbrauch jedoch nicht völlig ausgeschlossen werden können. Kreditkarten sind nur eine Komponente des Transaktionsprozesses, und Zahlungsterminals, insbesondere in Einzelhandelsgeschäften, können immer noch anfällig für betrügerische Aktivitäten sein. Diese Terminals erzeugen einen Sicherheitscode und übermitteln ihn an die für das Konto zuständige Bank. Wenn es Betrügern gelingt, diesen Code abzufangen, kann es zu nicht genehmigten Transaktionen kommen. Dennoch hat die Umstellung auf EMV die Zahl der Betrugsfälle deutlich verringert.

