Das vorliegende Benutzerhandbuch beschreibt einige Aspekte, die für die Benutzung des entwickelten Plugins wichtig sind.

## Inhaltsverzeichnis
1. [Projekt zum Aufzeichnen von PSP-Daten nutzen](#projekt-zum-aufzeichnen-von-psp-daten-nutzen)
2. [Editor](#editor)
3. [Ressource Summary](#ressource-summary)
4. [Task Overview](#task-overview)
5. [Tasks](#tasks)
6. [Defekte](#defekte)
7. [Time Records manuell hinzufügen](#time-records-manuell-hinzufügen)
8. [Diagramme](#diagramme)
9. [Daten exportieren](#daten-exportieren) 

### Projekt zum Aufzeichnen von PSP-Daten nutzen
* Um Daten für den persönlichen Softwareprozess erfassen zu können, muss ein Projekt eine psp.csv Datei besitzen, wie in <a href="#fig1">Abbildung 1</a> gezeigt wird.

<p align="center">
<figure>
<img name="fig1" src="https://github.com/stummk/psp-eclipse/blob/master/doc/img/pspCsv.PNG" />
<br>
<figcaption >Abbildung 1: Die PSP-Datei in einem Projekt.</figcaption>
</figure>
<br>
</p>

* Einem Projekt kann eine psp.csv Datei über den Menüpunkt _New_ -> _PSP_ oder über den Kontextmenüpunkt _Configure_ eines Projektes hinzugefügt werden.
* Beim Hinzufügen einer Datei kann man neben dem Projekt, zu dem die psp.csv Datei hinzugefügt wird, noch andere Projekte auswählen. Deren Werte fließen in die Berechnung der To-Date Werte ein. Die <a href="#fig2">Abbildung 2</a> zeigt das Dialogfenster zum Hinzufügen einer psp.csv Datei zu einem Projekt.

<p align="center">
<figure>
<img name="fig2" src="https://github.com/stummk/psp-eclipse/blob/master/doc/img/projektZumAusfzeichnen.PNG" />
<br>
<figcaption>Abbildung 2: Dialogfenster zum Hinzufügen einer PSP-Datei zu einem Projekt.</figcaption>
</figure>
<br>
</p>

### Editor
* Der PSP-Editor eines Projektes kann über einen Doppelklick auf die psp.csv Datei geöffnet werden
* Der Editor besitzt die in PSP verwendeten Formulare.
* <a href="#fig3">Abbildung 3</a> zeigt einen Ausschnitt aus dem PSP-Editor.
* Einträge in Tabellen in einem Editor können über das Kontextmenü oder den dazugehörigen Button hinzugefügt und gelöscht werden. Bearbeiten kann man Einträge über das Kontextmenü oder über einen Doppelklick.

<p align="center">
<figure>
<img name="fig3" src="https://github.com/stummk/psp-eclipse/blob/master/doc/img/editor.PNG" />
<br>
<figcaption>Abbildung 3: Der PSP-Editor.</figcaption>
</figure>
<br>
</p>

### Ressource Summary
* Die Ressource Summary, gezeigt in <a href="#fig4">Abbildung 4</a>, zeigt Informationen zu einer im Package-Explorer ausgewählten Ressource.
* Hier werden die Anzahl der eingefügten und entfernten Defekte pro Phase, sowie die Anzahl der geschriebenen Codezeilen zu einer ausgewählten Ressource angezeigt.
* Um zum Beispiel die Daten zu einer Klasse in einem Java-Projekt anzuzeigen kann man diese in dem Package-Explorer auswählen und die Daten zu der Klasse werden in der Ressource Summary angezeigt.

<p align="center">
<figure>
<img name="fig4" src="https://github.com/stummk/psp-eclipse/blob/master/doc/img/ressourceSummary.PNG" />
<br>
<figcaption>Abbildung 4: Die Ressource Summary.</figcaption>
</figure>
<br>
</p>

### Task Overview
* In der Task Overview, gezeigt in <a href="#fig5">Abbildung 5</a>, können Tasks verwaltet werden. Die Task Overview bietet eine Übersicht über alle Aufgaben in einem Projekt.
* Hier können die Priorität, der Status und das letzte Änderungsdatum einer Task angezeigt werden.
* Es werden immer die Tasks zu einem Projekt hier angezeigt. Will man die Tasks zu einem anderen Projekt anzeigen, muss man dieses in dem Package-Explorer auswählen.
* Man kann die Tasks filtern. Es lassen sich abgeschlossene Tasks ausblenden, nur bestimmte Phasen oder auch nur bestimmte Spalten anzeigen.

<p align="center">
<figure>
<img name="fig5" src="https://github.com/stummk/psp-eclipse/blob/master/doc/img/tasks.PNG" />
<br>
<figcaption>Abbildung 5: Übersicht über alle Tasks.</figcaption>
</figure>
<br>
</p>

### Tasks
* Tasks können über drei Arten hinzugefügt werden:
  1. Über den Button zum Hinzufügen in dem Formular Task Plan im PSP-Editor.
  2. Über das Kontextmenü eines Projektes, wie in <a href="#fig8">Abbildung 8</a> gezeigt.
  3. Über die Task Overview, gezeigt in <a href="#fig5">Abbildung 5</a>. Hier können Tasks über den Button oder über das Kontextmenü hinzugefügt oder gelöscht werden. Bearbeitet können die Tasks über das Kontextmenü oder über einen Doppelklick auf die entsprechende Task in der Task Overview.
* Bei Hinzufügen muss ein Name, eine Phase und das geschätzte Enddatum für eine Task angegeben werden. Außerdem können hier optional Schätzungen zu den geschriebenen Zeilen Code, den eingefügten und entfernten Defekten beim Ausführen dieser Task angegeben werden. Das Dialogfenster ist in <a href="#fig6">Abbildung 6</a> abgebildet.

<p align="center">
<figure>
<img name="fig6" src ="https://github.com/stummk/psp-eclipse/blob/master/doc/img/addTask.PNG" />
<br>
<figcaption>Abbildung 6: Dialog zum Hinzufügen einer Task.</figcaption>
</figure>
<br>
</p>

* Um eine automatische Zeitaufzeichnung zu einer Task zu starten, kann man dies über das Kontextmenü einer Task, zu sehen in <a href="#fig5">Abbildung 5</a>, oder über die Toolbar (grünes Wiedergabesymbol) der Task Overview machen. Eine gerade ausgeführte Task wird in der Task Overview, wie in <a href="#fig7">Abbildung 7</a> gezeigt, dargestellt. Die Zeitaufzeichnung pausieren, stoppen oder eine Task als abgeschlossen markieren kann man ebenfalls über das Kontextmenü oder über die Toolbar der Task Overview.

<p align="center">
<figure>
<img name="fig7" src ="https://github.com/stummk/psp-eclipse/blob/master/doc/img/runningTask.PNG" />
<br>
<figcaption>Abbildung 7: Anzeige einer laufenden Task.</figcaption>
</figure>
<br>
</p>

### Defekte
* Defekte können zu einem Projekt, zu einem Paket bzw. Ordner in einem Projekt oder zu einer Datei z.B. einer Klasse in einem Java-Projekt hinzugefügt werden. Dazu kann man eine Ressource, zu der man ein Defekt hinzufügen will, in dem Package-Explorer auswählen und über den Kontextmenüpunkt PSP hinzufügen, wie in <a href="#fig8">Abbildung 8</a> gezeigt.

<p align="center">
<figure>
<img name="fig8" src ="https://github.com/stummk/psp-eclipse/blob/master/doc/img/contextmenu.PNG" />
<br>
<figcaption>Abbildung 8: Kontextmenü zum manuellen Hinzufügen der PSP-Daten.</figcaption>
</figure>
<br>
</p>

* Die Anzahl der Defekte zu einer Ressource können in der Resource Summary angezeigt werden. Die Defekte kann man in der Defect Record Log in dem PSP-Editor anzeigen. Dabei werden nur die Defekte zu einer ausgewählten Ressource angezeigt.
* <a href="#fig9">Abbildung 9</a> zeigt das Dialogfenster zum Hinzufügen eines Defektes. Es kann hier ein Defekttyp, eine Phase wann der Defekt hinzugefügt wurde auswählen. Wurde der Defekt bereits entfernt kann eine Phase,wann der Defekt entfernt wurde auswählen.Wählt man hier keine Phase aus gilt der Defekt als noch nicht entfernt.
* Zu einem Defekt, wie <a href="#fig9">Abbildung 9</a> zeigt, kann man manuell eine Zeit angeben, die man zum Entfernen des Defektes gebraucht hat (Checkbox Fix Manual). Wird keine Zeit angegeben, wird eine Task für den Defekt angelegt, mit der man die Zeit beim Entfernen des Defektes automatisch messen kann.

<p align="center">
<figure>
<img name="fig9" src ="https://github.com/stummk/psp-eclipse/blob/master/doc/img/addDefect.PNG" />
<br>
<figcaption>Abbildung 9: Dialog zum Hinzufügen eines Defektes.</figcaption>
</figure>
<br>
</p>

### Time Records manuell hinzufügen
* Man kann neben der automatischen Aufzeichnung der Zeit auch manuell Zeiteinträge zu einem Projekt hinzufügen.
* Dies kann auf drei Arten passieren:
  1. Über den Button zum Hinzufügen in dem Formular _Time Record Log_ im PSP-Editor.
  2. Über das Kontextmenü eines Projektes, wie in <a href="#fig8">Abbildung 8</a> gezeigt.
  3. Direkt zu einer Task, wie in <a href="#fig5">Abbildung 5</a> zu sehen ist.
* Zu einem Zeiteintrag kann man das Start- und Enddatum, die Start- und Endzeit, sowie die Unterbrechungszeit in Minuten und ein Kommentar hinzufügen. Die <a href="#fig10">Abbildung 10</a> zeigt das Dialogfenster, mit dem ein manueller Zeiteintrag hinzugefügt wird.

<p align="center">
<figure>
<img name="fig10" src ="https://github.com/stummk/psp-eclipse/blob/master/doc/img/addTimeRecord.PNG" />
<br>
<figcaption>Abbildung 10: Dialog zum manuellen Hinzufügen eines Time Records.</figcaption>
</figure>
<br>
</p>

### Diagramme
* Man kann sich verschiedene Diagramme zu dem Verlauf eines Projektes anzeigen lassen. Dies kann über das dazugehörige Menü in der Toolbar eines PSP-Editors machen. Die <a href="#fig11">Abbildung 11</a> zeigt das Menü.

<p align="center">
<figure>
<img name="fig11" src ="https://github.com/stummk/psp-eclipse/blob/master/doc/img/Diagramme.PNG" />
<br>
<figcaption>Abbildung 11: Menü zum Anzeigen der Diagramme</figcaption>
</figure>
<br>
</p>

### Daten exportieren
* Die aufgezeichneten Daten zu einem Projekt werden zur Laufzeit in einer Datenbank zwischengespeichert.
* Um die Daten in die psp.csv Datei, gezeigt in <a href="#fig1">Abbildung 1</a>, zu exportieren, muss man diese manuell exportieren. Dies kann man über die Toolbar eines PSP-Editors tun. Die <a href="#fig12">Abbildung 12</a>zeigt den dafür vorgesehenen Button.

<p align="center">
<figure>
<img name="fig12" src="https://github.com/stummk/psp-eclipse/blob/master/doc/img/exportData.PNG" />
<br>
<figcaption>Abbildung 12: Button zum Exportieren der Daten.</figcaption>
</figure>
<br>
</p>
