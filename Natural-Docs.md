## Einrichtung

* Natural Docs Version [1.52](http://www.naturaldocs.org/download.html) herunterladen und extrahieren
* Perl [5.24.0](http://www.activestate.com/activeperl/downloads) oder ähnliches Installationspaket herunterladen und installieren

> __HINWEIS:__ Vergewissern Sie sich, dass Sie den Perl Interpreter von der Kommandozeile starten können.

> Unter Windows muss der Pfad zur ausführbaren Perl Datei der Umgebungsvariable 'PATH' hinzugefügt sein.

### Ausführung

Navigieren Sie innerhalb einer Konsole in das Verzeichnis von Natural Docs und führen Sie NaturalDocs mit den erforderlichen Parametern aus.

#### Erforderliche Parameter

__-i,--input, --source__ *input_dir*

    Angabe des Code-Verzeichnisses.
    Die Dokumentation wird anhand der Dateien in diesem
    Verzeichnis und alle seiner Unterverzeichnisse erstellt.

__-o,--output__ *format output_dir*

    Das Ausgabeformat und das Ausgabe-Verzeichnis.
    In diesem wird die erstellte Dokumentation abgelegt.

__-p,--project__ *project_dir*

    Das Projektverzeichnis.
    In diesem speichert Natrual Docs Konfigurationsdateien
    und weitere benötigte Daten. Für jedes Softwareprojekt
    muss ein einzigartiges Verzeichnis erstellt werden.

> __Beispiel:__ NaturalDocs.bat --input C:\JpegByDate\src --output html C:\JpegByDate\naturaldocs\output --project C:\JpegByDate\naturaldocs\project

## Code Dokumentation

> __HINWEIS:__ Natural Docs bietet nur den '[Basic Language Support](http://www.naturaldocs.org/languages.html)' für Ada.

Die Code Dokumentation erfolgt mit formatierten Kommentarvorlagen, die von Natural Docs ausgewertet werden können.

> __Natural Docs Vorlage für ein Kommentarblock einer Funktion:__
>```ada
>--  ---------------------------------------------------------------------------
>--   Function: foobar
>--
>--   This description describes foobar. It simply does foo and bar.
>--
>--   Parameters:
>--
>--      foo - describe foo here
>--      bar - bar is described here
>--
>--   Returns:
>--
>--      Describe what foobar returns if it is not 42.
>--
>--  ---------------------------------------------------------------------------
>```

## Erweiterte Kommentare

> __HINWEIS:__ Derzeit sind keine erweiterten Kommentarvorlagen definiert.

* [Keywords, Topics, and Scope](http://www.naturaldocs.org/documenting/reference.html#KeywordsTopicsAndScope)
* Natural Docs [Keywords](http://www.naturaldocs.org/keywords.html)