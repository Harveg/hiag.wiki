Das Dashboard dient zur Visuallisierung aller Daten rund um die Produktion und zur Analyse von Ereignissen. 
Alle zuvor persistierten Items können in einem Panel mit einer Query Abfrage angezeigt werden. Hierfür ist es wichtig die Persisiterung zuvor korrekt zu konfigurieren siehe [Daten Persistierung](https://github.com/Harveg/hiag/wiki/Daten-Persistierung) Prozess: Item --> Persistierung Y/N --> InfluxDB --> Grafana Query Abfrage
Neben den Daten welche zuvor persistiert wurden, können auch weitere Daten mittels  [InfluxCB client](https://github.com/influxdata/influxdb-python) direkt in die Datenbank abgelegt werden. Hierfür wird eine zusätzlicher Dienst auf dem Gerät wo sich die Daten befinden benötigt, welcher das Auslesen und verarbeiten der Rohdaten übernimmt. Dieser Dienst wurde im gesonderten repositorie [hiag_watchdog_win](https://github.com/Davideee/hiag_watchdog_win) dokumentiert.

## Grafana Datasource einrichten
Wenn Grafana installiert ist und läuft muss eine InfluxDb Datasource eingerichtet werden um Zugriff auf auf unsere digital-production Daten zu erhalten. Dazu müssen wir eine neue Datasource für InfluxDB anlegen. Dazu klickt man auf das Grafana Logo und dann auf “Datasources”.

Nun werden die Verbindungsparameter eingegeben. Der Name ist frei wählbar. Sinnvoll ist z.B. “openhab”. Type ist logischerweise “InfluxDB”. Unter “URL” muss die Verbindung zum http-Connector der InfluxDB angegeben werden(also z.B. http://localhost:8086). Unter “Access” hat man die Auswahl zwischen “Proxy” und “Direct”. Proxy bedeutet dass der Grafana SERVER sich zu der InfluxDB verbindet und Daten abholt. Direct hingegen bedeutet dass sich eurer Browser – also der Client – sich zur Datenbank verbindet. Wenn der Grafana Server sich Richtung InfluxDB verbinden kann sollte man dort Proxy wählen. Unter “HTTP Auth” müsst Ihr einen Haken bei “Basic Auth” setzen da wir uns am InfluxDB Listener authentifizieren müssen. Unter “Basic Auth Details” gebt Ihr nun den User an den Ihr oben eingerichtet habt. Um bei diesem Beispiel zu bleiben wäre das “grafana” und als Passwort “mein_geheimes_grafana_password”. Unter “InfluxDB Details” tragt Ihr nun den Namen der Datenbank ein (z.B. “openhab_db”). User ist im Beispiel wieder “grafana” mit entsprechendem Passwort. Nun kann amn die Datasource speichern indem man auf “Save & Test” klickt.

Man sollte jetzt folgende Fehlermeldung sehen:
![](https://www.homeintelligence.de/wp-content/uploads/2018/03/error.png)
Dieser Fehler besagt dass wir mit dem User “grafana” keine Rechte haben uns alle existierenden Datenbanken anzeigen zu lassen. Dies ist o.k. und kann ignoriert werden, da wir den Namen unser Datenbank kennen und dem User grafana nicht unbedingt Schreibrechte auf die Datenbank geben möchten.

## Grafana Dashboard einrichten
Als nächstes richten wir uns ein neues Dashboard für unsere Graphen ein. Ein Dashboard ist eine Übersicht in der verschiedene Graphen zusammengefasst werden. Dazu klicken wir wieder auf das Grafana-Logo und dann Dashboard -> New. Jetzt solltet ihr ein leeres Dashboard sehen in das wir neue Komponenten einfügen können.

## Grafana Graphen einrichten
Zu guter Letzt fügt man nun ein Darstellungselement zu unserem Dashboard hinzu. Hier gibt es sehr unterschiedliche Varianten. Um z.B. einen Temperaturverlauf darzustellen, wird das Element “Graph” eingefügt und klicken dazu auf gleichnamiges Icon. Um den aktuell leeren Graph mit Leben zu füllen klickt man einmal in der Mitte auf den Titel bzw. “Panel Title”.
![](https://www.homeintelligence.de/wp-content/uploads/2018/03/edit.png)


Dadurch öffnet sich ein Menü. Hier klickt man nun auf “Edit”. Im Tab “Metrics” sollte man nun in der Lage sein die Items auszuwählen die man in der ifluxdb.persist Konfiguration hinterlegt hat.
![](https://www.homeintelligence.de/wp-content/uploads/2018/03/metrics.png)

Die Abfrage- und Aggregierungsmethoden in InfluxDB sind sehr komplex und werden hier nicht weiter behandelt.  Standartmässig belassen wir alle voreingestellten Parameter wie sie sind und wählen lediglich die Metrik/Item die wir im Graph sehen möchten aus. Im Beispiel Bild unten ist das die “Carport Temperatur”. Danach speichert man das Dashboard durch einen Click auf die kleine Diskette ganz oben(“save Dashboard”) und gibt dem Dashboard einen Namen (z.B. Temperaturen). In dieses Dashboard kann man dann später auch noch weitere Elemente hinzufügen. Nachdem man das Dashboard gespeichert hat sieht man die Graphen mit den vorhandenen Datenpunketen. Für den Fall dass man allerdings keine Werte/Linien sieht probiert bitte folgendes aus: Editiert den Graphen durch einen Klick auf den Titel und dann “Edit”. Wählt das Tab “Display” aus, setzt für die Einstellung “Null value” den Wert “connected” und speichert das Ganze. Jetzt sollte man einen Wert sehen.
![](https://www.homeintelligence.de/wp-content/uploads/2018/03/aussentemperatur.png)

## Filter mit Variablen
Um die Anzeige der Graphen auf die jeweiligen Räume respektive Batches einzustellen werden sogennante Variablen ergänzt welche als Filter für Räume oder der LOT-NR dienen. Diese Filter Einstellung lässt sich oben Links am Dashboard anpassen und es werden nur die jeweils die Daten der ausgewählten Räume bzw. LOT-NR angezeigt. Um den Filter zurückzusetzen muss ALL gewählt werden. Es ist auch möglich eine Mehrfachauswahl der gewünschten Variablen zu treffen, einfach die Räume resp. LOT-NR nacheinander auswählen.
> **WICHTIG: Filter sind nur für die Daten welche zuvor vom Dienst aufbereitet wurden aktiv, die Shellys können nicht gefiltert werden**

## Auswertungszeiträume
In der Dashboard Ansicht sieht man ganz oben rechts den aktuellen Auswertungszeitraum(z.B. “last 3 hours”). Durch einen Click darauf öffnet sich ein Auswahlmenü. Hier kann man z.B. direkt die letzten 30 Tage als Zeitraum wählen. 
Die Zeitzone entspricht UTC, da für alle Daten Quellen (Rohdaten) die selbe Zeitzone definiert werden muss, sind Änderungen der Zeitzone im Grafana Dashboard zu vermeiden. 
Die Aktualisierung des Dashboards kann oben rechts (neben refresh button) festgelegt werden. Standartmässig 15min

## Alerts einrichten

## Channels einrichten
https://community.openhab.org/t/tutorial-grafana-rendering-on-raspberry-pi/71777

