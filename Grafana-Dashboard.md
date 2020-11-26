Das Dashboard dient zur Visualisierung aller Daten rund um die Produktion und zur Analyse von Ereignissen. 
Alle zuvor persistierten Items können in einem Panel mit einer Query (Datenbank) Abfrage angezeigt werden. Hierfür ist es wichtig die Persisiterung zuvor korrekt zu konfigurieren siehe [Daten Persistierung](https://github.com/Harveg/hiag/wiki/Daten-Persistierung) Prozess: Item --> Persistierung Y/N --> InfluxDB --> Grafana Query Abfrage
Neben den Daten welche zuvor persistiert wurden, können auch weitere Daten mittels  [InfluxCB client](https://github.com/influxdata/influxdb-python) direkt in die Datenbank abgelegt werden. Hierfür wird eine zusätzlicher Dienst auf dem Gerät wo sich die Daten befinden benötigt, welcher das Auslesen und verarbeiten der Rohdaten übernimmt. Dieser Dienst wurde im gesonderten repositorie [hiag_watchdog_win](https://github.com/Davideee/hiag_watchdog_win) dokumentiert.

## Grafana Datasource einrichten
Wenn Grafana installiert ist und läuft muss eine InfluxDb Datasource eingerichtet werden um Zugriff auf auf unsere Gicom Daten zu erhalten. Dazu müssen wir eine neue Datasource für InfluxDB anlegen. Dazu klickt man auf das Grafana Logo und dann auf “Datasources”.

Nun werden die Verbindungsparameter eingegeben. Der Name ist frei wählbar. Sinnvoll ist z.B. “InfluxDB". Type ist logischerweise “InfluxDB”. Unter “URL” muss die Verbindung zum http-Connector der InfluxDB angegeben werden(http://localhost:8086). Unter “Access” hat man die Auswahl zwischen “Proxy” und “Direct”. Proxy bedeutet dass der Grafana SERVER sich zu der InfluxDB verbindet und Daten abholt. Direct hingegen bedeutet dass sich eurer Browser – also der Client – sich zur Datenbank verbindet. Wenn der Grafana Server sich Richtung InfluxDB verbinden kann sollte man dort Proxy wählen. Unter “HTTP Auth” müsst Ihr einen Haken bei “Basic Auth” setzen da wir uns am InfluxDB Listener authentifizieren müssen. Unter “Basic Auth Details” gebt Ihr nun den User an den Ihr oben eingerichtet habt. Um bei diesem Beispiel zu bleiben wäre das “grafana” und als Passwort “mein_geheimes_grafana_password”. Unter “InfluxDB Details” tragt Ihr nun den Namen der Datenbank ein (z.B. “gicom_db”). User ist im Beispiel wieder “grafana” mit entsprechendem Passwort. Nun kann man die Datasource speichern indem man auf “Save & Test” klickt.

## Grafana Dashboard

### Übersicht
Ein Dashboard innerhalb von Grafana stellt eine zusammenfassende Einheit für die Organisation von Diagrammen bzw. Panels dar. Innerhalb eines Dashboards wird beispielsweise die Zeitspanne definiert und alle untergeordneten Diagramme/Panels teilen sich dann den eingestellten Datumsbereich.

### Das Benutzerinterface erklärt
Im folgenden Screenshot siehst du ein einfaches Grafana Dashboard mit einem simplen Graph Panel und der Darstellung der Werte für die Temperatur und die Luftfeuchtigkeit:

![Panel overview](https://www.lxlogger.de/wp-content/uploads/2020/10/lxlogger-grafana-dashboard-ui-1-1024x452.png)

1. Der Titel des Dashboards. Dieser kann in den Einstellungen zum Dashboard (Punkt 6) verändert werden oder wenn das Dashboard gespeichert wird
2. Favorisieren. Hier kannst du dein Dashboard als Favorit markieren. Favorisierte Dashboards werden auf der Startseite von Grafana an erster Stelle angezeigt
3. Sharing, Snapshot und Export Funktionen
4. Panel hinzufügen
5. Dashboard speichern
6. Dashboard Einstellungen wie Name, Ordner- Zugehörigkeit und der Konfiguration der Zeiten für die automatische Aktualisierung
7. Verändern der Ansichtsmethode. Hier können andere Komponenten wie beispielsweise die Seitenleiste ausgeblendet werden
8. Zeitauswahl DropDown. Hier kann eine relative oder absolute Zeitspanne eingestellt werden
9. Zoom
10. Manuelles Aktualisieren des Dashboards
11. Festlegen des Intervalls für die automatische Aktualisierung des Dashboards

### Sharing, Snapshot und Export
Mit der Sharing Funktion kannst du weiteren Personen einfach den Link deines Dashboards senden. Beachte jedoch, dass dafür ein Login für Grafana benötigt wird.

### Snapshot
Durch einen Snapshot eines Grafana Dashboards kann eine interaktive Version eines Dashboards öffentlich geteilt werden. Hierbei werden sensible Daten entfernt und es bleiben nur die Kernelemente, die für das Betrachten des Dashboards benötigt werden, erhalten. Vorsicht: Jeder mit dem Link kann die Daten des Dashboards betrachten!

Hier kann der Name, ein Verfallsdatum und eine Zeitüberschreitung für das Laden der Daten festgelegt werden.

### Export
Mit der Exportfunktion kannst du einfach und schnell fertig konfigurierte Dashboards exportieren. Diese können dann später beim Erstellen eines neuen Dashboards als Grundlage verwendet werden.

Hast du also zum Beispiel ein Dashboard für die Überwachung der Jalousien im Raum A angelegt, kannst du die Einstellungen und Panels einfach für Raum B in deinem Loxone Smarthome übernehmen. Hierbei müssen lediglich die Diagramme bzw. Panels an die korrekten Sensordaten angepasst werden.

### Einstellen der Zeitspanne eines Dashboards
Wie unter Punkt 8 zu sehen kann global auf einem Dashboard die Zeitspanne für die zu betrachtenden Diagramme definiert werden. Hier können sowohl relative als auch absolute Werte angegeben werden. Die folgenden Einheiten werden dabei unterstützt: s (Sekunden), m (Minuten), h (Stunden), d (Tage), w (Wochen), M (Monate), y (Jahre) und now (Jetzt).

Mit einem Minus kann in der Zeit zurückgesprungen und mit einem Plus, die Zeit in die Zukunft bewegt werden:

**BEISPIEL RELATIVE ZEITSPANNE______VON:_____BIS:**


Letzte 5 Minuten______________________now-5m______now

Aktueller Tag_________________________now/d_______now

Diese Woche__________________________now/w_______now

Letzter Monat________________________now-1M/M____now-1M/M

Außerdem erlaubt das DropDown für die Zeitauswahl auch vordefinierte Zeitspannen. Diese können mit einem einfachen Klick ausgewählt und aktiviert werden.

Für die Definition einer absoluten Zeitspanne, müssen einfach die Felder Von (From) und Bis (To) mit einem Wert gefüllt werden. Durch anklicken eines der beiden Felder öffnet sich ein Fenster für die Auswahl des jeweiligen Datum:

![Timeselector](https://www.lxlogger.de/wp-content/uploads/2020/10/lxlogger-grafana-dashboard-timepicker.png)


## Grafana Panels einrichten
Zu guter Letzt fügt man nun ein Panel (Graphen) zu unserem Dashboard hinzu. Hier gibt es sehr unterschiedliche Varianten. Um z.B. einen Temperaturverlauf darzustellen, wird das Element “Graph” eingefügt und klicken dazu auf gleichnamiges Icon. Um den aktuell leeren Graph mit Leben zu füllen klickt man einmal in der Mitte auf den Titel bzw. “Panel Title”.
![](https://www.homeintelligence.de/wp-content/uploads/2018/03/edit.png)
[Panels Schritt für Schritt Anleitung](https://www.lxlogger.de/lxlogger-und-grafana-panels-im-fokus/)

Dadurch öffnet sich ein Menü. Hier klickt man nun auf “Edit”. Im Tab “Metrics” sollte man nun in der Lage sein die Items auszuwählen die man in der ifluxdb.persist Konfiguration hinterlegt hat.
![](https://www.homeintelligence.de/wp-content/uploads/2018/03/metrics.png)

Die Abfrage- und Aggregierungsmethoden in InfluxDB sind sehr komplex und werden hier nicht weiter behandelt.  Standartmässig belassen wir alle voreingestellten Parameter wie sie sind und wählen lediglich die Metrik/Item die wir im Graph sehen möchten aus. Im Beispiel Bild unten ist das die “Carport Temperatur”. Danach speichert man das Dashboard durch einen Click auf die kleine Diskette ganz oben(“save Dashboard”) und gibt dem Dashboard einen Namen (z.B. Temperaturen). In dieses Dashboard kann man dann später auch noch weitere Elemente hinzufügen. Nachdem man das Dashboard gespeichert hat sieht man die Graphen mit den vorhandenen Datenpunketen. Für den Fall dass man allerdings keine Werte/Linien sieht probiert bitte folgendes aus: Editiert den Graphen durch einen Klick auf den Titel und dann “Edit”. Wählt das Tab “Display” aus, setzt für die Einstellung “Null value” den Wert “connected” und speichert das Ganze. Jetzt sollte man einen Wert sehen.
![](https://www.homeintelligence.de/wp-content/uploads/2018/03/aussentemperatur.png)

## Filter mit Variablen
Um die Anzeige der Graphen auf die jeweiligen Räume respektive Batches einzustellen werden sogennante Variablen ergänzt welche als Filter für Räume oder der LOT-NR dienen. Diese Filter Einstellung lässt sich oben Links am Dashboard anpassen und es werden nur die jeweils die Daten der ausgewählten Räume bzw. LOT-NR angezeigt. Um den Filter zurückzusetzen muss ALL gewählt werden. Es ist auch möglich eine Mehrfachauswahl der gewünschten Variablen zu treffen, einfach die Räume resp. LOT-NR nacheinander auswählen.
Verfügbare Filter:

***

**Room** **LotNr** **measurement_T** **measurement_H**
> **WICHTIG: Filter sind nur für die Daten welche zuvor vom Dienst aufbereitet wurden aktiv, die Shellys können nicht gefiltert werden**

## Auswertungszeiträume
In der Dashboard Ansicht sieht man ganz oben rechts den aktuellen Auswertungszeitraum(z.B. “last 3 hours”). Durch einen Click darauf öffnet sich ein Auswahlmenü. Hier kann man z.B. direkt die letzten 30 Tage als Zeitraum wählen. 
Die Zeitzone entspricht UTC, da für alle Daten Quellen (Rohdaten) die selbe Zeitzone definiert werden muss, sind Änderungen der Zeitzone im Grafana Dashboard zu vermeiden. 
Die Aktualisierung des Dashboards kann oben rechts (neben refresh button) festgelegt werden. Standartmässig 15min

## Alerts einrichten

## Channels einrichten
https://community.openhab.org/t/tutorial-grafana-rendering-on-raspberry-pi/71777

