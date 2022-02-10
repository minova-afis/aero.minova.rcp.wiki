# aero.minova.rcp

Der Standard RCP Fatclient von MINOVA

link:/REMARKS.adoc[Notizen]

## Funktionsumfang

Ich möchte diese Anwendung entsprechend erweitern.
Aktuell ist es das nackte RCP-Projekt mit einem Bespiel Part und einem weiteren Beispiel Plugin.

Als nächstes möchte ich die NatTable und JSON integrieren.
Dazu habe ich eine interessante Seite gefunden (https://www.vogella.com/tutorials/NatTableDataSources/article.html)

## Workspace

Diese Anwendung soll eine Anwendung sein, die dann mehrfach geöffnet werden kann. 
Dabei hat jede Instanz seinen eigenen link:bundles/aero.minova.rcp.workspace/README.adoc[Workspace]
In den Workspaces werden auch zusätzliche Plug-ins gespeichert, die die Anwendung bereichern.

## Masken

Wir wollen in dieser Anwendung auch Masken verwenden, ähnlich den heutigen Masken in TTA.
Dazu müssen wir wieder ein Schema definieren, dass es erlaubt entsprechende Masken zu definieren.
Das Schema ist link:bundles/aero.minova.rcp.form.model/README.adoc[hier] beschrieben.

## Felder

Auf den Masken gibt es die unterschiedlichen Felder.
Die Datentypen sollen entsprechend behandelt werden.

Für link:bundles/aero.minova.rcp.rcp/README.adoc[Datum-/Zeit-Felder] gibt es eine eigene Dokumentation.

