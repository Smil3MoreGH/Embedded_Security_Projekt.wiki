# NDEF-Datensätze

NDEF (NFC Data Exchange Format) ist ein Binärformat, das Daten in Nachrichten organisiert, die mehrere Datensätze enthalten können. Jeder Datensatz besteht aus einem Header mit Metadaten (z. B. Datensatztyp, Länge) und einem Payload, der den Inhalt enthält. Stellen Sie sich eine NDEF-Nachricht als einen Absatz und die Datensätze als die darin enthaltenen Sätze vor. Es wird empfohlen, eine NDEF-Nachricht mit mehreren Datensätzen zu verwenden, um einen bestimmten Gegenstand zu beschreiben, z. B. einen Adressbucheintrag.

NFC-Transaktionen sind in der Regel kurz. Jeder Austausch umfasst in der Regel eine einzige Nachricht, und jedes Tag trägt nur eine Nachricht. In Anbetracht der physischen Natur des NFC-Austauschs (Abgreifen von Geräten oder Tags) ist es am besten, die Nachrichten kurz zu halten, wie Absätze statt langer Bücher. In besonderen Fällen, in denen große Dateien gesendet werden müssen, gibt es alternative Ansätze, die später in diesem Buch besprochen werden. Betrachten Sie einen NFC-Austausch als eine NDEF-Nachricht, und stellen Sie sich jede NDEF-Nachricht als einen oder mehrere kurze Datensätze vor.

NDEF-Datensätze werden durch ein Typnamenformat (TNF) gekennzeichnet. Das TNF spezifiziert die Struktur des Typfeldwertes und gibt Hinweise zu seiner Interpretation. Es gibt sieben mögliche TNF-Werte:

* 0 - Empty: Stellt einen leeren Datensatz ohne Typ oder Nutzlast dar.
* 1 - Well-Known: Bezieht sich auf einen der vordefinierten Typen, die in der RTD-Spezifikation (Record Type Definition) des NFC-Forums angegeben sind.
* 2 - MIME media-type: Weist auf einen Internet-Medientyp hin, der in RFC 2046 definiert ist.
* 3 - Absolute URI: Stellt einen in RFC 3986 definierten URI dar.
* 4 - External: Steht für einen benutzerdefinierten Wert, der auf den in der NFC Forum Record Type Definition Spezifikation definierten Regeln basiert.
* 5 - Unknown: Gibt einen unbekannten Typ an. Die Länge des Typfeldes muss 0 sein.
* 6 - Unchanged: Gilt nur für mittlere und abschließende Datensätze von Chunked Payloads. Die Länge des Typfelds muss 0 sein.
* 7 - Reserved: Vom NFC-Forum für die zukünftige Verwendung reserviert.

![image](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/ce8c2255-351d-4a94-8951-0a77e339f142)


![image](https://github.com/Smil3MoreGH/Embedded_Security_Projekt/assets/73059580/98920e21-5a7f-46b4-ae19-f7fd8ba380e9)
