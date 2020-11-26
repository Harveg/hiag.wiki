## Influx DB Installation und Konfiguration
Die automatisierte Konfiguration der InfluxDB wird hier nicht beschrieben. Es wird jedoch auf die alternative manuelle Konfiguration eingegangen:
`curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -`
`echo "deb https://repos.influxdata.com/debian stretch stable" | sudo tee /etc/apt/sources.list.d/influxdb.list`
`sudo apt update`
`sudo apt install influxdb`
`sudo systemctl enable influxdb`
`sudo systemctl start influxdb`

### InfluxDB einrichten

Damit wäre InfluxDB schon installiert. Bringt uns natürlich nichts, wenn wir keine Datenbank eingerichtet haben. Als nächstes legen wir die Datenbank openhab_db und 3 Benutzer an. admin, openhab, grafana… wobei openhab Schreibrechte und grafana nur Leserechte auf die Datenbank bekommt. Nacheinander folgendes eingeben:

`influx`
`CREATE DATABASE openhab_db`
`CREATE USER admin WITH PASSWORD 'admin' WITH ALL PRIVILEGES`
`CREATE USER openhab WITH PASSWORD 'openhab'`
`CREATE USER grafana WITH PASSWORD 'grafana'`
`GRANT ALL ON openhab_db TO openhab`
`GRANT READ ON openhab_db TO grafana`
`Exit`

Nun läuft InfluxDB und eine Datenbank ist angelegt. Als nächstes müssen wir eine Influxdb-Config Datei bearbeiten:

In der Paper UI geht ihr auf Add-ons (1), Persistence (2) und installiert Influx DB (3).
![PaperUI](https://smarthome-training.com/wp-content/uploads/2019/02/openHAB_InfluxDB_PaperUI_Installation.png)
Mit der openHAB_InfluxDB_PaperUI_Installation werden auch die Konfigurationsfiles gleich entsprechend konfiguriert. Das Conf-file muss nun noch entsprechend angepasst werden.

`sudo nano /etc/influxdb/influxdb.conf`

_Unter bind address used by HTTP service_
`0.0.0.0:8086`

`sudo systemctl restart influxdb`

Anschliessend kann die Persistierung der openHAB items konfiguriert werden hierzu mehr unter: [Daten Persistierung](https://github.com/Harveg/hiag/wiki/Daten-Persistierung)

## Grafana Datasource einrichten
Wenn Grafana installiert ist und läuft muss eine InfluxDb Datasource eingerichtet werden um Zugriff auf auf unsere Gicom Daten zu erhalten. Dazu müssen wir eine neue Datasource für InfluxDB anlegen. Dazu klickt man auf das Grafana Logo und dann auf “Datasources”.

Nun werden die Verbindungsparameter eingegeben. Der Name ist frei wählbar. Sinnvoll ist z.B. “InfluxDB". Type ist logischerweise “InfluxDB”. Unter “URL” muss die Verbindung zum http-Connector der InfluxDB angegeben werden(http://localhost:8086). Unter “Access” hat man die Auswahl zwischen “Proxy” und “Direct”. Proxy bedeutet dass der Grafana SERVER sich zu der InfluxDB verbindet und Daten abholt. Direct hingegen bedeutet dass sich eurer Browser – also der Client – sich zur Datenbank verbindet. Wenn der Grafana Server sich Richtung InfluxDB verbinden kann sollte man dort Proxy wählen. Unter “HTTP Auth” müsst Ihr einen Haken bei “Basic Auth” setzen da wir uns am InfluxDB Listener authentifizieren müssen. Unter “Basic Auth Details” gebt Ihr nun den User an den Ihr oben eingerichtet habt. Um bei diesem Beispiel zu bleiben wäre das “grafana” und als Passwort “mein_geheimes_grafana_password”. Unter “InfluxDB Details” tragt Ihr nun den Namen der Datenbank ein (z.B. “gicom_db”). User ist im Beispiel wieder “grafana” mit entsprechendem Passwort. Nun kann man die Datasource speichern indem man auf “Save & Test” klickt.