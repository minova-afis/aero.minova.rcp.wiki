Dokumentation der standard Preferences für die Anwendung, die nicht
spezifisch zu einer der Anwendungen(SIS, DISPO, TTA, AFIS) gehören. Die
Werte der Preferences werden im Instance Scope des Workspaces
gespeichert.

# Anwendungs Tab

## Standard Workspace

Zeigt das eingestellte Standard Workspace an und ermöglicht dieses
zurückzusetzen

Das Workspace "test" wurde als standard Workspace eingestellt:

![Das ist die Bildbeschreibung](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/workspace_default_set.png)

![test](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/workspace_default_set.png)

Fall True (Default): Der eingetragene oder ausgewählte Wert wird
festgesetzt und der Benutzer springt ins erste Pflichtfeld der Maske.

Position vor dem Betätigen von ENTER:

![Position vor drücken von
ENTER](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/enter_selects_first_required_start.png)

Position nach dem Betätigen von ENTER mit EnterSelectsFirstRequired =
true:

![Position nach drücken von ENTER bei der Option
true](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/enter_selects_first_required_true.png)

Fall False: Der eingetragene oder ausgewählte Wert wird festgesetzt und
der Benutzer springt ins nächste Pflichtfeld.

Position vor dem Betätigen von ENTER:

![Position vor drücken von
ENTER](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/enter_selects_first_required_start.png)

Position nach dem Betätigen von ENTER mit EnterSelectsFirstRequired =
false:

![Position nach drücken von ENTER mit der Option
false](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/enter_selects_first_required_false.png)

Fall True (Default): Der in der LookupComboBox ausgewählte Wert wird
festgesetzt und der Benutzer springt ins nächste Pflichtfeld.

Position vor dem Betätigen von ENTER im LookupControl:

![Start](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/lookup_enter_selects_next_required_start.png)

Position nach dem Betätigen von ENTER im LookupControl mit
LookupEnterSelectsNextRequired = true:

![True](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/lookup_enter_selects_next_required_true.png)

Fall False: Der in der LookupComboBox ausgewählte Wert wird festgesetzt
und der Benutzer bleibt im Feld.

Position vor dem Betätigen von ENTER im LookupControl:

![Start](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/lookup_enter_selects_next_required_start.png)

Position nach dem Betätigen von ENTER im LookupControl mit
LookupEnterSelectsNextRequired = false:

![False](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/lookup_enter_selects_next_required_false.png)

Fall True (Default): Der Benutzer kann mit TAB in die
Controls(Speichern, Neu, …) navigieren.

Position vor dem Betätigen von TAB:

![Start](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/select_all_controls_start.png)

Position nach dem Betätigen von TAB mit SelectAllControls = true:

![True](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/select_all_controls_true.png)

Fall False: Der Benutzer kann mit TAB nicht in die Controls(Speichern,
Neu, …) navigieren.

Position vor dem Betätigen von TAB:

![Start](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/select_all_controls_start.png)

Position nach dem Betätigen von TAB mit SelectAllControls = false:

![False](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/select_all_controls_false.png)

# Landessprache

Bestimmt die Sprache der Anwendung.

Bestimmt das Land, das für das Locale genutzt wird.

Bestimmt die Zeitzone des Anwenders. Der Server arbeitet immer in der
Zeitzone UTC.

Bestimmt die Schriftgröße der Anwendung.

Schriftgröße ist auf M gesetzt:

![M](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/fontsize_M.png)

Schriftgröße ist auf L gesetzt:

![L](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/fontsize_L.png)

# Date Pattern

Das Pattern bestimmt die Formatierung des Datums. Dabei bestimmt dieses
nur die Darstellung des Datums, aber nicht die Reihenfolge von Tag,
Monat und Jahr.

**Beispiel:**

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p><strong>Pattern</strong></p></td>
<td style="text-align: left;"><p><strong>Eingabe</strong></p></td>
<td style="text-align: left;"><p><strong>Ausgabe</strong></p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>dd.MM.y</p></td>
<td style="text-align: left;"><p>120220</p></td>
<td style="text-align: left;"><p>12.02.2020</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>dd/MMM/yy</p></td>
<td style="text-align: left;"><p>120220</p></td>
<td style="text-align: left;"><p>12/Feb./20</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>MM.dd.yyyy</p></td>
<td style="text-align: left;"><p>120220</p></td>
<td style="text-align: left;"><p>12.02.2020</p></td>
</tr>
</tbody>
</table>

Die Message im Text Feld, stellt das Standard Pattern für das
ausgewählte Locale da.

# Time Pattern

Das Pattern bestimmt die Formatierung der Zeit. Dabei bestimmt die
Eingabe nicht nur die Darstellung, sondern auch, ob das 12-Stunden oder
das 24-Stunden Format verwendet wird. Bei dem Pattern mit kleinem **h**
wird das 12-Stunden Format verwendet und bei großen **H** wird das
24-Stunden Format verwendet. **Beachten: Wenn im Pattern kein a
hinzugefügt wird, wird AM/PM nicht mit dargestellt!!** Das AM/PM wird in
die entsprechende Sprache übersetzt.

**Beispiel:**

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p><strong>Pattern</strong></p></td>
<td style="text-align: left;"><p><strong>Eingabe</strong></p></td>
<td style="text-align: left;"><p><strong>Ausgabe</strong></p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>hh:mm</p></td>
<td style="text-align: left;"><p>2345</p></td>
<td style="text-align: left;"><p>11:45</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>hh:mm a</p></td>
<td style="text-align: left;"><p>2345</p></td>
<td style="text-align: left;"><p>11:45 PM</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>HH:mm</p></td>
<td style="text-align: left;"><p>2345</p></td>
<td style="text-align: left;"><p>23:45</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>H:mm</p></td>
<td style="text-align: left;"><p>726</p></td>
<td style="text-align: left;"><p>7:26</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>HH:mm</p></td>
<td style="text-align: left;"><p>726</p></td>
<td style="text-align: left;"><p>07:26</p></td>
</tr>
</tbody>
</table>

Die Message im Text Feld, stellt das Standard Pattern für das
ausgewählte Locale da.

# Experten Modus - Zeige versteckte Abschnitte an

Manche Abschnitte sind nur sichtbar, wenn diese Option gewählt ist. Das
ein-/ausblenden wird über die Helper der einzelnen Masken geregelt.
Ersatz für Teil des SuperUser Modus von Version 11.

# Erweitert Tab

## Index beim Öffnen der Maske automatisch laden

Die Daten im Index werden beim Öffnen der Maske automatisch geladen.

Der Index wird nach dem Speichern automatisch aktualisiert.

Das Meldungsfenster für Fehler wird an die Menüleiste angebunden.

Blendet den Text von Schaltflächen in den Toolbars ein.

Schaltflächen in den Toolbars mit ShowButtonText = false:

![false](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/show_button_text_false.png)

Schaltflächen in den Toolbars mit ShowButtonText = true:

![true](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/show_button_text_true.png)

## TODO: Masken Puffer benutzen

## Nachricht bei ungespeicherten Änderungen anzeigen

Zeigt eine Nachricht an, wenn ungespeicherte Änderungen durch das Laden
eines Datensatzes im Index verworfen werden.

## Bestätigungsdialog vor Löschen

Zeigt einen Bestätigungsdialog an, bevor ein Datensatz gelöscht wird.
Der Default-Wert für diese Einstellung wird aus der XBS ausgelesen
(ShowDeleteDialog). Die Entscheidung der Nutzer übertrifft aber die
XBS-Einstellung.

Bestimmt die Zeit, die die Anwendung wartet bevor sie den Detail Bereich
aktualisiert .

Bestimmt den Puffer in dem die Anwendung Zwischenänderungen sichtbar
macht, während der Anzeige-Puffer noch nicht abgelaufen ist.

Bestimmt die Dauer, die bei einer Auswahl gewartet wird, bevor das Event
gesendet wird. Zum Beispiel, wenn man mit den Pfeiltasten durch die
Tabelle geht, wird nicht bei jeder Auswahl das Event gesendet, sondern
nur, wenn in dem angegebenen Zeitraum die Auswahl nicht geändert wurde.

Bestimmt die Dauer bevor eine Anfrage an den Server als nicht
erfolgreich angesehen wird.

## Zeit vor "Warten auf Daten" Hinweise \[s\]

Bestimmt die Dauer, bevor eine Meldung angezeigt wird, dass gerade Daten
geladen werden.

# Drucken Tab

## XML + XSL erstellen

Erstellt beim Drucken neben einem PDF auch eine eine XML und XSL Datei
im gleichen Ordner.

Bestimmt die Schriftart des Inhaltsverzeichnisses beim Drucken.

Optimiert die Breiten der Spalten beim Drucken.

Druckvorschau im Index mit OptimizeWidth = true:

![True](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/optimize_width_true.png)

Druckvorschau im Index mit OptimizeWidth = false:

![False](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/optimize_width_false.png)

Verbirgt beim Drucken die leeren Spalten.

Druckvorschau im Index mit HideEmptyCols = true:

![True](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/hide_empty_cols_true.png)

Druckvorschau im Index mit HideEmptyCols = false:

![False](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/hide_empty_cols_false.png)

Verbirgt beim Drucken die Spalten, die die Gruppen bilden.

Druckvorschau im Index mit HideGroupCols = true:

![True](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/hide_group_cols_true.png)

Druckvorschau im Index mit HideGroupCols = false:

![False](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/hide_group_cols_false.png)

Verbirgt beim Drucken die Suchkriterien.

Druckvorschau im Index mit HideSearchCriterias = true:

![True](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/hide_search_criterias_true.png)

Druckvorschau im Index mit HideSearchCriterias = false:

![False](https://github.com/minova-afis/aero.minova.rcp/tree/master/doc/images/hide_search_criterias_false.png)

Deaktiviert die interne Druckvorschau.

# Max . Zeichen

Bestimmt die maximal Anzahl an Zeichen in der Konsole. Die ältesten
Einträge werden abgeschnitten.
