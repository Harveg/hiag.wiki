# Aufbau digital production Platform
Die lokale (client) Plattform "digitalproduction" basiert auf dem open-Hub Projekt und wurde für den Einsatz in der Bewirtschaftung von Gewächsräumen optimiert. Es ist möglich die Schaltzentrale zentral in dem Betriebsnetzwerk zu betreiben oder auch dezentral im Gewächsraum zu Platzieren.

Für den dezentralen Einsatz empfiehlt sich folgende Konfiguration der Netzwerkeinstellungen:
Die Kommunikation im dezentralen Modus (Platform <-> Senoren /aktoren) folgt über wifi ausser für die Liftsteuerung & Mainboard welche direkt mit dem Raspberry verbunden sind (serial bus) . Hierfür wird auf dem Raspberry ein Wifi 2.4 Ghz Netzwerk für die oben beschriebenen Broadcast adressen eingerichtet. Wenn mehrere Roboter eingesetzt werden, wird ein mesh wifi eingerichtet. 

https://gist.github.com/christofluethi/1be3b5e6b9010a4d4bdcf2a892fedb47

Sofern die Plattform Zentral eingesetzt wird muss die Netzwerkinfrastruktur entsprechend in den Räumen ausgebaut werden und die Einbindung in das Netzwerkes gemäss der nachfolgender Beschreibung erfolgen:


### Logischer Layer
Alle an die digitalproduction Plattform angeschlossenen Geräte sollten mittles mDNS Service angebunden werden.
Hierzu sollte die Gerätenamen alle auf XXX.local enden. Zusätzliche Infos für die Anbindung von Geräten über mDNS: siehe mDNS-Einbindung

### Physikalischer Layer
Verfügbare IP-Range pro IPV4 Netzwerk: 254
Broadcast-Adresse
* Adresse 0 (1):                    Router         (Client)
* Adressen 1-4 (4):               Reserve  
* Adressen 5-24 (20):             Sensoren     (Temperaturfühler, Schalter, Feuchtigkeitssensor, Kameras) 4 / Roboter
* Adressen 25-249 (225):         Aktoren         (Lift-Steuerung, Beleuchtungs-Relais, Klima-Steuerung) 45 / Roboter
* Adressen 250-255 (5):         digitalproduction Platform          (Raspberry Pi) 

### mDNS-Einbindung

Die mDNS-Einbindung ist im Rahmen als MDNSDiscoveryService implementiert. Um die Entwicklung zu erleichtern, müssen Binding-Entwickler lediglich einen MDNSDiscoveryParticipant implementieren. Hier muss der Entwickler nur vier einfache Methoden implementieren:

    getServiceType - Definiert den mDNS-Diensttyp : _http._tcp.local

.
getSupportedThingTypeUIDs - Gibt die Liste der Ding-Typ-UIDs zurück, die dieser Teilnehmer unterstützt. Der Suchdienst verwendet diese Methode aller registrierten Suchteilnehmer, um die Liste der derzeit unterstützten Ding-Typ-UIDs zurückzugeben.
getThingUID - Erstellt eine Thing-UID aus den mDNS-Dienstinformationen oder gibt null zurück, wenn dies nicht möglich ist. Diese Methode wird während der Ergebniserstellung vom Discovery-Dienst aufgerufen, um eine eindeutige Ding-UID für das Ergebnis bereitzustellen.
createResult - Erstellt das DiscoveryResult aus dem mDNS-Ergebnis. Diese Methode wird vom Suchdienst aufgerufen, um das eigentliche Suchergebnis zu erstellen. Sie verwendet die getThingUID-Methode, um die Ding-UID des Ergebnisses zu erstellen.
