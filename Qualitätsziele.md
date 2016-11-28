# Qualitätsmodell

![Die Qualitätskriterien für Software nach ISO 9126](https://upload.wikimedia.org/wikipedia/commons/d/d8/ISO_9126_Grafik.png)

## Änderbarkeit / Wartbarkeit

### Modifizierbarkeit

    Aufwand zur Ausführung von Verbesserungen, zur Fehlerbeseitigung oder
    Anpassung an Umgebungsänderungen.

#### Modularität

Mit der **LOC per Modul** Metrik wird die Modularität des Produkts bestimmt.

#### Dokumentation

Die Dokumentationsrate wird mit der Metrik **Lack of Documentation** gezeigt.

### Stabilität

    Wahrscheinlichkeit des Auftretens unerwarteter Wirkungen von Änderungen.

#### Tests / statement coverage

_tbd: Tests auf externer Ebene_

### Prüfbarkeit / Testbarkeit

    Aufwand, der zur Prüfung der geänderten Software notwendig ist.

#### Tests / statement coverage

_tbd: Tests auf interner Ebene_

## Zuverlässigkeit

### Reife

    Geringe Versagenshäufigkeit durch Fehlerzustände.

### Fehlertoleranz

    Spezifiziertes Leistungsniveau bei Software-Fehlern oder Nicht-Einhaltung
    ihrer spezifizierten Schnittstelle zu bewahren.

### Wiederherstellbarkeit

    Das Leistungsniveau wiederherzustellen und die direkt betroffenen Daten wiedergewinnen.
    Zu berücksichtigen sind die dafür benötigte Zeit und der benötigte Aufwand.

***

## Metriken

### LOC - Lines of Code

     LOC = Anzahl an Codezeilen ohne Kommentare und Leerzeilen
     Referenzwert: -
     Toleranzbereich: -

### LOCpM - LOC per Module

    LOCpM = (LOC / Anzahl der Module)
    Referenzwert: -
    Toleranzbereich: -

### LOD - Lack of Documentation

    LOD = 1.0 - (dokumentierte code elemente / alle code elemente)
    Referenzwert: -
    Toleranzbereich: -

### TCSB- Test Coverage on Statement Base

_tbd_

### TFRMT - Test Failure Rate per Module Test

_tbd_


## Metrik Generierung ##

Zur Erfassung der Metriken bietet die IDE GPS eine Integration des GNAT Metric-Tools.

Mittels der Zeile

`gnat metric -dd -ox D:\Users\Andi\Documents\GitHub\JpegByDate\bin\/metrix.xml -x -PD:\Users\Andi\Documents\GitHub\JpegByDate\src\jpegbydate.gpr --declarations --statements --lines --lines-code --lines-comment --lines-blank --lines-average --lines-eol-comment`

wird ein XML-File mit den entsprechenden Metriken generiert.



