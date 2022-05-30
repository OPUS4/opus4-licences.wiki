# Lizenzen im OPUS 4 Datenmodell 2.0

## Situation in OPUS 4.7.1 (altes Datenmodell)

Bisher werden Lizenzen in der Tabelle `document_licences` gespeichert. Es können mehrere Lizenzen mit einem Dokument verknüpft werden (Tabelle `link_documents_licences`). Das ist auch gewünscht und rechtlich möglich. Lizenzen sind einsprachig. Wird eine Lizenz editiert, ändern sich die Metadaten aller verknüpften Dokumente. Das kann gewünscht sein, oder auch nicht. Dadurch, dass die ausgelieferten Lizenzen lokal angepasst werden können sind Updates der Standard-Lizenzen schwierig. Es gibt in der Administration eine Lizenzverwaltung, die das Editieren, Anlegen und Löschen von Lizenzen erlaubt. Verknüpfte Lizenzen können nicht gelöscht werden.

Die Lizenzen werden als Teil der Master-Daten in SQL ausgeliefert und bei der Initialisierung der Datenbank importiert. 

## Wie sollte Lizenzen in Zukunft gehandhabt werden?
