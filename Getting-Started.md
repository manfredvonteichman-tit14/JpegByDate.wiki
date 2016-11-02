## Befehlszeilenargumente
JpegByDate wird standardmäßig über die Konsole ausgeführt. Dabei können folgende Argumente mit übergeben werden:

__h, --help__

    Hilfefunktion die einen Hilfetext ausgibt.

__-d, --date__ *YYYY-MM-DD*

    Filtert die Ergebnisse nach der Datumseingabe, die im positiven Datumsformat der ISO 8061 angegeben werden muss.
    Es können bei der Angabe auch sogenannte Wildcards in Form eines '?' verwendet werden.

__-r, --recursive__

    Aktiviert die rekursive Suche, bei der alle Unterverzeichnisse mit berücksichtigt werden.

__-f, --file__ *filename*

    Eine Suche, die sich auf Dateien beschränkt, deren Namen dem angegebenen Suchmuster entsprechen.
    Das Muster muss mit Wildcards (*,?) angegeben werden.

__-p, --path__ *initial directory*

    Wird JpegByDate nicht im Suchverzeichnis ausgeführt, muss hier das gewünschte Suchverzeichnis angegeben werden.

__-c, --complete__

    Erweitert die Konsolenausgabe dahin, dass der komplette Pfad der gefundenen Dateien ausgegeben wird.

__-e, --export__

    Stellt die Ausgabe im CSV Format bereit. 

> __Beispieleingabe:__ JpegByDate -d ????-??-17 -r -f Urlaub\*.\* -p c:\tmp -c