# Hauptmerkmale von RFID-Systemen

Elektronische Identifizierung: Eindeutige Identifizierung von Objekten durch elektronisch gespeicherte Daten.
Kontaktlose Datenübertragung: Drahtloses Auslesen von Daten über Funkfrequenz zur Objektidentifikation.
Senden auf Abruf: Gekennzeichnete Objekte senden Daten, wenn sie von einem bestimmten Lesegerät aufgerufen werden.
Überschrift 2: Komponenten eines RFID-Systems

## Transponder (Tag):

Datenträger: Wird an Objekten angebracht oder in diese integriert und ermöglicht das kontaktlose Lesen und Schreiben per Funk.
Integrierte Schaltung: Speichert die Identifikationsnummer und andere Daten, die sich auf den Transponder oder das angeschlossene Objekt beziehen.
Funkfrequenzmodul: Ermöglicht die drahtlose Kommunikation mit dem Lesegerät.

## Lesegerät:

Lese- oder Lese-/Schreibeinheit: Entnimmt Daten aus dem Transponder und kann Daten auf ihn schreiben.
Antenne: Ermöglicht die Kommunikation mit dem Transponder über Funkwellen.
Datenübertragung: Gewährleistet die Datenqualität und bildet häufig Schnittstellen zu anderen Systemen für die weitere Verarbeitung.

![image](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/0d2a6999-9c72-4c36-b995-5f55691897b1)

## Verschlüsselung und Authentifizierung:

**Verschlüsselung:** RFID-Systeme verwenden kryptografische Algorithmen (z. B. AES, RSA), um die zwischen Tags und Lesegeräten übertragenen Daten zu verschlüsseln. Dadurch wird sichergestellt, dass die Daten geschützt sind und nur von autorisierten Stellen mit den entsprechenden Entschlüsselungsschlüsseln abgerufen werden können.
**Authentifizierung:** RFID-Systeme setzen Authentifizierungsprotokolle ein, um die Echtheit von Tags und Lesegeräten zu überprüfen. Dabei kann es sich um Challenge-Response-Mechanismen handeln, bei denen das Lesegerät eine Aufforderung an das Tag sendet, das daraufhin mit einer korrekten Antwort auf der Grundlage gemeinsamer geheimer Schlüssel oder kryptografischer Berechnungen antwortet. Auf diese Weise kann verhindert werden, dass nicht autorisierte Tags oder Lesegeräte auf das System zugreifen.

## Sichere Schlüsselverwaltung:
**Schlüsselverteilung:** Sichere Schlüsselverteilungsprotokolle werden verwendet, um kryptografische Schlüssel zwischen autorisierten Einheiten (Tags, Lesegeräte, Backend-Systeme) sicher auszutauschen. Dadurch wird sichergestellt, dass die Schlüssel sicher ausgetauscht werden und nicht für potenzielle Angreifer zugänglich sind.
**Schlüsselgenerierung:** Sichere Schlüsselgenerierungstechniken werden eingesetzt, um starke kryptografische Schlüssel zu erzeugen, die gegen Brute-Force-Angriffe resistent sind. Zur Generierung dieser Schlüssel werden Zufallszahlengeneratoren oder kryptografische Algorithmen verwendet.
**Schlüsselwiderruf:** Schlüsselwiderrufsmechanismen werden implementiert, um kompromittierte oder verlorene Schlüssel für ungültig zu erklären. Wenn ein Schlüssel kompromittiert ist, kann er widerrufen werden, wodurch er für die künftige Kommunikation unbrauchbar wird und die Sicherheit des Systems gewährleistet ist.

## Schutz der Privatsphäre:
**Pseudonymisierung:** Persönlich identifizierbare Informationen (PII) können pseudonymisiert werden, d. h. identifizierbare Daten werden durch temporäre Identifikatoren ersetzt. Dies trägt zum Schutz der Privatsphäre des Einzelnen bei, da eine direkte Identifizierung verhindert wird.
**Randomisierung:** Mit Hilfe von Randomisierungstechniken können übertragene Daten mit Rauschen oder Zufallsdaten versehen werden, so dass es für Unbefugte schwieriger wird, die Aktivitäten von Personen zuzuordnen oder zu verfolgen.
**Tokenisierung:** Bei der Tokenisierung werden sensible Daten durch eindeutige Token ersetzt, die keine sinnvolle Korrelation zu den ursprünglichen Informationen aufweisen. Auf diese Weise können sensible Daten wie Kreditkartennummern oder persönliche Kennungen vor unbefugtem Zugriff oder Diebstahl geschützt werden.

## Sichere Kommunikationskanäle:
**SSL/TLS:** Secure Sockets Layer (SSL) und sein Nachfolger Transport Layer Security (TLS) sind weit verbreitete Protokolle zum Aufbau sicherer Kommunikationskanäle über Netzwerke. Sie bieten Verschlüsselung, Authentifizierung und Datenintegrität, um die zwischen Tags, Lesegeräten und Backend-Systemen übertragenen Daten vor Abhören oder Manipulationen zu schützen.

## Prüfung und Protokollierung:
**Überprüfungen:** RFID-Systeme implementieren Audit-Mechanismen zur Verfolgung und Überwachung von Systemaktivitäten, einschließlich Zugriffsversuchen, Datenübertragungen und Konfigurationsänderungen. Auf diese Weise wird ein Prüfprotokoll für die Sicherheitsanalyse erstellt, das dazu beitragen kann, nicht autorisierte oder verdächtige Aktivitäten zu erkennen.
**Protokollierung:** In den Systemprotokollen werden relevante Ereignisse und Aktivitäten im RFID-System aufgezeichnet. Dazu gehört die Erfassung von Details wie Datum, Uhrzeit, Ereignistyp und beteiligte Stellen. Die Protokolle können für forensische Analysen, die Reaktion auf Vorfälle und die Einhaltung von Vorschriften verwendet werden, um potenzielle Sicherheitsverletzungen oder Anomalien zu erkennen.