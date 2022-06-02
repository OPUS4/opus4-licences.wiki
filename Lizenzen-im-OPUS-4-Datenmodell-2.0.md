# Situation in OPUS 4.7.1 (altes Datenmodell)

Bisher werden Lizenzen in der Tabelle `document_licences` gespeichert. Es können mehrere Lizenzen mit einem Dokument verknüpft werden (Tabelle `link_documents_licences`). Das ist auch gewünscht und rechtlich möglich. Lizenzen sind einsprachig. Wird eine Lizenz editiert, ändern sich die Metadaten aller verknüpften Dokumente. Das kann gewünscht sein, oder auch nicht. Dadurch, dass die ausgelieferten Lizenzen lokal angepasst werden können sind Updates der Standard-Lizenzen schwierig. Es gibt in der Administration eine Lizenzverwaltung, die das Editieren, Anlegen und Löschen von Lizenzen erlaubt. Verknüpfte Lizenzen können nicht gelöscht werden.

Die Lizenzen werden als Teil der Master-Daten in SQL ausgeliefert und bei der Initialisierung der Datenbank importiert. 

# Wie sollten Lizenzen in Zukunft gehandhabt werden?

## Anforderungen

### Nutzer

1. Standard Lizenzen in Deutsch und Englisch
1. Anzeige der Lizenzen in der WebUI Sprache (#9)
1. Lizenzen können deaktiviert werden
1. Lokale Lizenzen hinzufügen
1. Lokale Lizenzen editieren
1. Lokale Lizenzen löschen (wenn nicht mit Dokumenten verknüpft)
1. Felder von Standard-Lizenzen editieren
1. Default-Lizenz-Sprache für Export, OAI
1. Formular zum Editieren einer Lizenz in mehreren Sprachen
1. Dokumente können mit mehreren Lizenzen verknüpft werden

### Entwicklung

1. Aktualisierung der Standard-Lizenzen ohne Update-Skript
1. Standard-Lizenzen nicht als SQL ausliefern
1. Auslagerung der Standard-Lizenzen nach **opus4-licences**
1. Verhalten von `Opus\Licence` unverändert für Export, OAI
1. Namespace für Übersetzungen von Lizenzen
1. Vereinfachung der Datenbanktabelle für Lizenzen

## Probleme

### Änderung einer Lizenz in eine andere durch Editieren

Durch das Editieren der Felder einer eine Lizenz, insbesondere des Namens, kann diese inhaltlich in eine andere umgewandelt werden. Alle Dokumente, die mit diesem Lizenz-Objekt verknüpft sind, erhalten so eine neue Lizenz. Für die Korrektur von Schreibfehlern in lokalen Lizenzen ist das Editieren sinnvoll. 

Wenn eine Lizenz editiert wird, sollte das die Metadaten von Dokumenten verändern?

Können wir verhindern, dass eine Lizenz in einer andere umgewandelt wird? 

Welche Informationen sind relevant für die Metadaten von Dokumenten? Für XMetaDissPlus in OAI wird der Lange Name von Lizenzen verwendet. Links, Icon, Texte sind Informationen über eine Lizenz, identifizieren sie aber nicht. Theoretisch könnte durch Editieren ein Konflikt zwischen dem Namen einer Lizenz, der ja in der Regel eine Bedeutung außerhalb von OPUS 4 hat, und den beschreibenden Metadaten. 
Das werden wir nicht technisch lösen können.

### IDs für Lizenzen

Bislang sind Dokumente mit Lizenzen über eine Datenbank-ID verknüpft, eine Zahl, z.B. Lizenz 8. Was das für eine Lizenz ist wird erst durch die Metadaten für die Lizenz klar. Beim Import/Export und auch bei den geplanten Übersetzungen für Lizenzen ist so eine interne ID bedeutungslos. Daher brauchen die eine lesbare, eindeutige ID.

Wie könnte das für "CC BY-NC-ND 3.0" aussehen, vielleicht "CCBYNCND30"? Diese ID könnte automatisch aus dem Lizenz-Namen generiert werden, aber das funktioniert vielleicht nicht für alle Namen? Sicherer wäre es unveränderliche IDs manuell zu vergeben, die nicht editiert werden können. 

Lokal angelegt Lizenzen sollten evtl. automatisch einen Präfix bekommen, um Konflikte mit künftigen Standard-Lizenzen zu verhindern. Es könnte auch umgekehrt einen Präfix für die Standard-Lizenzen geben.