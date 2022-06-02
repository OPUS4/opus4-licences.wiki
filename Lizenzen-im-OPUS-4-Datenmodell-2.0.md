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