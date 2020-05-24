Die lokale Platform "digitalproduction" basiert auf dem open Hup Projekt und wurde für den Einsatz in der Bewirtschaftung von Gewächsräumen optimiert. Es ist möglich die Schaltzentrale zentral in dem Betriebsnetzwerk zu betreiben oder auch dezentral im Gewächsraum zu Platzieren.

Für den dezentralen Einsatz empfiehlt sich folgende Konfiguration der Netzwerkeinstellungen:
Die Kommunikation im dezentralen Modus (Platform <-> Senoren /aktoren) folgt über wifi ausser für die Liftsteuerung & Mainboard welche direkt mit dem Raspberry verbunden sind (serial bus) . Hierfür wird auf dem Raspberry ein Wifi 2.4 Ghz Netzwerk für die oben beschriebenen Broadcast adressen eingerichtet. Wenn mehrere Roboter eingesetzt werden, wird ein mesh wifi eingerichtet. 

https://gist.github.com/christofluethi/1be3b5e6b9010a4d4bdcf2a892fedb47

Sofern die Platform Zentral eingesetzt wird muss die Netzwerkinfrastruktur entsprechend in den Gewächsräumen ausgebaut werden und der Adressraum des Netzwerkes gemäss der nachfolgenden Tabelle definiert sein:

In der mittleren Architektur werden die physikalischen Adressen nach folgendem Schema vergeben:
vorgegebenen Subnetzmaske 255.255.255.0 

Verfügbare IP-Range pro IPV4 Netzwerk: 254
Broadcast-Adresse
Adresse 0 (1):                    Router         (Client)
Adressen 1-4 (4):               Reserve  
Adressen 5-24 (20):             Sensoren     (Temperaturfühler, Schalter, Feuchtigkeitssensor, Kameras) 4 / Roboter
Adressen 25-249 (225):         Aktoren         (Lift-Steuerung, Beleuchtungs-Relais, Klima-Steuerung) 45 / Roboter
* Aufteilung des IP-Range 25-69 wie folgt : 25--> Lift Steuerung 26 - 69-> Restliche Aktoren
Adressen 250-255 (5):         digitalproduction Platform          (Raspberry Pi) 

