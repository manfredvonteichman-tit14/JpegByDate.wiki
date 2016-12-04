## Umgebung

Für das Testen der Software wird das AUnit-Test-Framework verwendet. Zur Generierung der Testumgebung wird GNATtest verwendet.

## Harness-Generierung

Die Generierung erfolgt über die in GPS integrierte GNATtest-Funktionalität.

Tools -> GNATtest -> Generate Unit Test Setup

Einfach auf "Execute" drücken. Alle Einstellungen sollte im Projekt hinterlegt sein.

Man befindet sich nun im Harness-Projekt.

Unter test_jpegbydate/tests befinden sich nun für jedes Source-File ein *tests.adb und ein *test_data.adb.

tests enthält Test-Code in Form von Assertions.
test_data enthält Setup- und Teardown-Code. 

## Ordner

Die Daten werden in der Ordnerstruktur unter test/gnattest/ abgelegt.
