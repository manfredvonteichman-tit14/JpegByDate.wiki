# Qualitätsmodell

![Die Qualitätskriterien für Software nach ISO 9126](https://upload.wikimedia.org/wikipedia/commons/d/d8/ISO_9126_Grafik.png)

## Änderbarkeit / Wartbarkeit

### Modifizierbarkeit

    Aufwand zur Ausführung von Verbesserungen, zur Fehlerbeseitigung oder
    Anpassung an Umgebungsänderungen.

#### Modularität

Mit der **LOC per Modul** Metrik wird die Modularität des Produkts bestimmt.

#### Dokumentation

Der Dokumentationsgrad wird mit der Metrik **Comment Rate** gemessen.

### Stabilität

Wahrscheinlichkeit des Auftretens unerwarteter Wirkungen von Änderungen.

#### Tests

Tests auf externer Ebene / des Programms auf CLI-Ebene

### Prüfbarkeit / Testbarkeit

Aufwand, der zur Prüfung der geänderten Software notwendig ist.

#### Tests

Modultests

## Zuverlässigkeit

### Reife

Geringe Versagenshäufigkeit durch Fehlerzustände.

#### Tests

Externe Tests

### Fehlertoleranz

#### Tests

Externe Tests zeigen die Reaktion des Systems auf Fehlerzustände

***

## Metriken

### LOC - Lines of Code

     LOC = Anzahl an Codezeilen ohne Kommentare und Leerzeilen
     Referenzwert: n/a
     Toleranzbereich: n/a

### Lines of Comments

     CC = Anzahl an Kommentarzeilen (ohne End of Line Comments)
     Referenzwert: n/a
     Toleranzbereich: n/a

### LOCpM - LOC per Module

    LOCpM = (LOC / Anzahl der Module)
    Referenzwert: 75
    Toleranzbereich: 50 - 100

### Comment Rate

    CR = LOC / Comments
    Referenzwert: 10
    Toleranzbereich: 5 - 10

### TCSB- Test Coverage on Statement Base

    Prozentsatz der von Tests abgedeckten Code-Elemente
    Referenzwert: 100%
    Toleranzbereich: 90 - 100%

### TFRMT - Test Failure Rate per Module Test

    Zahl der fehlgeschlagenen Tests
    Referenzwert: 0
    Toleranzbereich: 0 - 5

## Metrik Generierung

Zur Erfassung der Metriken bietet die IDE GPS eine Integration des GNAT Metric-Tools.

Mittels der Zeile

`gnat metric -dd -ox %OUTPUT_DIRECTORY%\/%OUTPUT_FILE% -x -P%PROJECT_DIRECTORY%\%PROJECT_FILE% --syntax-all --lines-all --complexity-all --coupling-all`

wird ein XML-File mit den entsprechenden Metriken generiert.



