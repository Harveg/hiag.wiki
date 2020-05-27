## Wichtigste Schnittstellenelemente und Funktionen

### Das Hauptmenü

Das Hauptmenü ist die Startseite von HABPanel. Es enthält Kacheln, die mit den Dashboards des Panels verlinkt sind, und ein Symbol zum Umschalten zwischen dem Ausführungsmodus und dem Bearbeitungsmodus (falls verfügbar).

Hauptmenü - Ausführungsmodus

Verwenden Sie das Zahnradsymbol in der oberen rechten Ecke, um zwischen den beiden Modi zu wechseln.

Hauptmenü - Bearbeitungsmodus

Wenn Sie sich im Bearbeitungsmodus befinden, sind mehrere Funktionen verfügbar:

* Fügen Sie ein neues leeres Dashboard mit dem Link Neues Dashboard hinzufügen hinzu;
* Gehen Sie zum Einstellungsbildschirm (z.B. um vom lokalen Speicher zu einer server-verwalteten Panel-Konfiguration zu wechseln), indem Sie auf den Link Erweiterte Einstellungen klicken;
* Stellen Sie die Anzahl der Spalten für das Raster der Hauptmenükacheln mit dem Schieberegler von 1 (Standardeinstellung) bis 6 ein;
* Ziehen Sie die Pfeilsymbole in der oberen linken Ecke jeder Kachel, um sie zu verschieben;
* Ändern Sie die Größe der Kacheln mit dem Chevron (Dreieck) in der rechten unteren Ecke jeder Kachel;
* Konfigurieren Sie die Kacheln und das Dashboard selbst mit den Zahnradsymbolen in der oberen rechten Ecke jeder Kachel;
* Rufen Sie den Dashboard-Designer auf, indem Sie in eine Kachel klicken.

Der Konfigurationsdialog beim Klicken auf das Zahnradsymbol einer Kachel enthält die folgenden Einstellungen:
* Einstellung Beschreibung
* Name Der Name des Dashboards, der auch auf der Kachel angezeigt wird
* Hintergrund-URL Die URL eines Hintergrundbildes für die Hauptmenü-Kachel
* Hintergrund-Icon Iconset und Icon, das auf der Kachel als Hintergrund angezeigt wird
* Hintergrund horizontal zentrieren Wenn dieses Kontrollkästchen nicht aktiviert ist, wird der Hintergrund rechts von der Kachel ausgerichtet; wenn es aktiviert ist, wird er zentriert.
* Symbol Mit dem Dashboard verbundenes Symbol, derzeit nur in der Seitenschublade verwendet
* Größe (Symbol) (derzeit unbenutzt)
* * Titel Textfarbe Farbe für den Namen des Dashboards auf der Kachel
* Registerkarte Erweitert Enthält derzeit instabile oder nicht unterstützte Einstellungen, nur für fortgeschrittene Benutzer
* Registerkarte "Benutzerdefinierte Widgets" Diese experimentelle Funktion ermöglicht es, bestimmte Teile eines Dashboards durch ein benutzerdefiniertes Widget zu ersetzen (siehe Benutzerdefinierte Widgets weiter unten): die Hauptmenü-Kachel, das Schubladenmenü und das Dashboard item - mit Vorsicht verwenden

Es enthält auch eine Schaltfläche "Löschen", die das gesamte Dashboard und seinen Inhalt löscht - dies geschieht sofort und kann nicht rückgängig gemacht werden!


### Seitenschublade

Die Seitenschublade kann von jedem Bildschirm aus durch Streichen oder Ziehen nach rechts (bei den meisten Elementen, bei denen es keinen Konflikt mit dieser Geste gibt) oder mit dem "Hamburger-Symbol" ☰ in der oberen linken Ecke aufgerufen werden.

Es besteht aus drei Teilen:

* Eine Kopfzeile - wenn Sie darauf klicken, kehren Sie zum Hauptmenü zurück. Hinweis: Falls definiert, wird der Titel des Panels anstelle der Standardbeschriftung "HABPanel" angezeigt, er wird in den Einstellungen konfiguriert (siehe unten);
* Eine Liste von Dashboards für den schnellen Wechsel zwischen den Dashboards, ohne zum Hauptmenü zurückzukehren - sie werden in der Reihenfolge des Menüs angezeigt (sortiert nach Zeile, dann nach Spalte);
* Eine Fußzeile, die das aktuelle Datum und die aktuelle Uhrzeit anzeigt und einen Link zum Einstellungsbildschirm enthält (falls verfügbar).


### Designer des Dashboards

Der Dashboard-Designer ist der Ort, an dem Widgets hinzugefügt, positioniert, in der Größe verändert und konfiguriert werden können. Platzhalter werden dort angezeigt, wo sich die Widgets auf dem laufenden Dashboard befinden würden.

Um ein Widget hinzuzufügen, verwenden Sie die Schaltfläche Add widget und wählen Sie aus der Liste der Standardwidgets oder eventueller benutzerdefinierter Widgets in der Panel-Konfiguration. Siehe unten für eine Beschreibung der Standard-Widgets.

Menü "Widget hinzufügen

Verwenden Sie die Kopfzeile eines Widget-Platzhalters (mit dem Vier-Pfeil-Symbol und dem Widgettyp), um das Widget zu verschieben. Das Verschieben eines Widgets über andere Widgets schiebt diese nicht weg, um Platz zu schaffen (im Gegensatz zu den Kacheln des Hauptmenüs), stellen Sie also sicher, dass genügend Platz für Ihr Widget vorhanden ist, bevor Sie es verschieben.

Funktionen der Widget-Platzhalter

Wenn Sie mit der Maus über einen Platzhalter fahren (oder in diesen tippen, wenn Sie sich auf einer Touch-Oberfläche befinden), erscheint in der unteren rechten Ecke ein Chevron, mit dem Sie die Größe des Platzhalters ändern können.

Verwenden Sie das Ellipsen-Symbol ⁝, um das Kontextmenü des Widgets aufzurufen, das folgende Optionen bietet

* Bearbeiten....: Zeigt den Konfigurationsdialog für das Widget an. Die im Dialog verfügbaren Optionen hängen vom Typ des Widgets ab und werden im Abschnitt Widgets detailliert beschrieben;
* Kopieren/Verschieben nach....: Zeigt einen Dialog an, der es ermöglicht, das Widget mit seiner Konfiguration in das aktuelle oder ein anderes Dashboard zu klonen oder es in ein anderes Dashboard zu verschieben (das Ziel-Widget behält die Größe des Quell-Widgets bei, wird aber dort platziert, wo Platz vorhanden ist; verwenden Sie den Designer des Ziel-Dashboards, um es zu finden und neu zu positionieren);
* Löschen: Löscht das Widget.

Änderungen am Dashboard werden nicht automatisch gespeichert. Verwenden Sie die Schaltfläche Speichern in der Kopfzeile, um die Änderungen an die Panel-Konfiguration (oder den lokalen Speicher) zu übertragen. Mit der Schaltfläche Ausführen wird das Dashboard ebenfalls gespeichert und dann ausgeführt.

### Laufende Dashboards

Wenn ein Dashboard läuft, kann mit Widgets interagiert werden, und vom Server gesendete Ereignisse werden empfangen, wenn der Status von Items aktualisiert wird, so dass die Widgets in HABPanel automatisch aktualisiert werden.

Die Symbole in der oberen rechten Ecke haben folgende Funktionen:

die Sprechblase aktiviert die Spracherkennungsfunktion und sendet das Ergebnis