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

## Tests

Um einen Test zu schreiben wird dieser im \*tests.adb angelegt, und "befüttert". 
**Vor dem Ausführen des Test Drivers muss dieser jedes mal neu gebaut werden. Das Übernimmt der Execute-Button nicht!**
