## Umgebung

Für das Testen der Software wird das AUnit-Test-Framework verwendet. Zur Generierung der Testumgebung wird GNATtest verwendet.

## Harness-Generierung

Die Generierung erfolgt über die in GPS integrierte GNATtest-Funktionalität.

Tools -> GNATtest -> Generate Unit Test Setup

Einfach auf "Execute" drücken. Alle Einstellungen sollte im Projekt hinterlegt sein.

Man befindet sich nun im Harness-Projekt.

Unter test_jpegbydate/tests befinden sich nun für jedes Source-File ein \*tests.adb und ein \*test_data.adb.

tests enthält Test-Code in Form von Assertions.
test_data enthält Setup- und Teardown-Code. 

## Ordner

Die Daten werden in der Ordnerstruktur unter test/gnattest/ abgelegt.

## Interne Tests

Um einen Test zu schreiben wird dieser im \*tests.adb angelegt, und "befüttert". 
**Vor dem Ausführen des Test Drivers muss dieser jedes mal neu gebaut werden. Das Übernimmt der Execute-Button nicht!**

## Externe Tests

Externe Tests werden auf der CLI ausgeführt. Dabei wird das Programm mit spezifizierten Parametern und Test-Dateien gestartet. Um die Ausführung des Programmes zu prüfen wird hierbei eine Code-Coverage-Analyse durchgeführt.

## Coverage Analyse

Um in GPS die Code-Coverage zu analysieren, wird das Tool gcov verwendet. Dafür sind drei Optionen des Menü notwendig:

1. - Menu -> Tools -> Views -> Scenario`
   - Im Scenario Reiter (Links) den Buildmode "gcov" auswählen`
   - Daraufhin den Build durchführen, Buildparameter wurden nun verändert

2. - Build -> Run -> JpegByDate -> JpegByDate.exe
   - Parameter gemäß der Tests angeben.

3. - Tools -> Coverage -> gcov -> Compute Coverage Files

Die Abdeckung des Codes bei dieser Ausführung wird nun in Form von Balkendiagrammen dargestellt. Der oberste Balken stellt die Gesamtabdeckung dar.