Über die openHAB [REST API] (https://en.wikipedia.org/wiki/REST_API) kann auf die meisten Aspekte des openHAB-Systems problemlos von anderen Programmen zugegriffen werden.  
Dazu gehört zum Beispiel der Zugriff auf alle Daten, die sich auf Elemente, Things und Bindings beziehen, sowie die Möglichkeit, Aktionen aufzurufen, die den Zustand von Elementen ändern oder das Verhalten anderer Elemente von openHAB beeinflussen können. 
Interaktionen mit der REST-API basieren auf dem http-Protokoll. 
Der Zugriff über das Internet auf die REST-API ist möglich, stellt jedoch ein erhebliches Sicherheitsrisiko dar. 
Den Benutzern wird empfohlen, [sichere und gesicherte Verbindungen zu gewährleisten] (http://docs.openhab.org/installation/security.html). 
Beachten Sie, dass die Dokumentation der REST-API möglicherweise nicht automatisch installiert wird, aber nach der Installation ist sie über das openHAB-Dashboard zugänglich. 

## Beispiele für die REST-API

- Abrufen von openHAB-Daten aus externen Anwendungen
- Injizieren von Daten und Auslösen von Ereignissen in openHAB aus externen Anwendungen (z.B. einige Bewegungsmelder oder Überwachungskameras)
- Untersuchen Sie openHAB-Bindings/Things oder Items, informieren Sie sich über aktuelle Zustände, Parameter oder Probleme
- Interagieren mit openHAB von anderen Programmen aus; viele Programmiersprachen und Automatisierungstools können die REST-API problemlos nutzen
- Verwendung von Software von Drittanbietern auf Mobiltelefonen, wie z.B. Tasker, um [Ihr Garagentor zu öffnen] (https://community.openhab.org/t/triggering-items-using-openhab-2s-rest-api-from-tasker/14027)

Die openHAB REST API ist hervorragend dokumentiert und mit detaillierten Gebrauchsanweisungen versehen.
Es würde diesen Platz bei weitem überschreiten, alle möglichen Beispiele zu präsentieren.
Dennoch finden Sie hier einige Beispiele unter Verwendung von [curl](https://en.wikipedia.org/wiki/CURL), einem für viele Plattformen verfügbaren allgemeinen Kommandozeilenwerkzeug:
- Ausschalten von ```Mein_Posten``` durch Ausgabe einer http [POST](https://en.wikipedia.org/wiki/POST_(HTTP))-Anfrage: 

````Java
curl -X POST --Überschrift "Content-Type: text/plain" --Überschrift "Accept: application/json" -d "OFF" "http://{openHAB_IP}:8080/rest/items/My_Item" -d "OFF" "http://{openHAB_IP}:8080/rest/items/My_Item
``` 

- Setzen eines Kontaktpunktes ```Mein_Posten``` auf GESCHLOSSEN, indem eine http PUT-Anfrage an ```Mein_Posten/Zustand``` gestellt wird: 

````Java
curl -X PUT --Überschrift "Content-Type: text/plain" --Überschrift "Accept: application/json" -d "CLOSED" "http://{openHAB_IP}:8080/rest/items/My_Item/state" -d "CLOSED" "http://{openHAB_IP}:8080/rest/items/My_Item/state
``` 

- Abrufen einer Liste aller Elemente und Gruppen durch Ausgabe einer GET-Anfrage: 

```java
curl -X GET --header "Annehmen: application/json" "http://{openHAB_IP}:8080/rest/items?recursive=false"
``` 

- Abrufen einer Liste aller Sitemaps durch Ausgabe einer GET-Anfrage:

```java
curl -X GET --header "Annehmen: application/json" "http://{openHAB_IP}:8080/rest/sitemaps" "http://{openHAB_IP}:8080/rest/sitemaps
```

- Abonnement für Veranstaltungen:

````java
// ThingStatusInfoChangedEvent - Der Status einer Sache hat sich geändert.
curl "http://{openHAB_IP}:8080/rest/Ereignisse?topics=smarthome/Dinge/{thingUID}/verändert"

// ChannelTriggeredEvent - Ein Kanal wurde ausgelöst.
curl "http://{openHAB_IP}:8080/rest/events?topics=smarthome/channels/{channelUID}/getriggert".
```

Die obigen Befehle wurden zur Veranschaulichung aus der REST-API-Dokumentation kopiert. 

## REST-API-Dokumentation

Die REST-API-Dokumentation ist auf Ihrer openHAB-Installation als benutzerdefinierte Benutzerschnittstelle verfügbar.

Sie können sie hinzufügen, indem Sie die PaperUI-Oberfläche öffnen, auf "Add-ons" klicken und "USER INTERFACES" auswählen.
Sie sehen dann ein Addon namens "REST Documentation", das einfach installiert werden kann.

Auf dem Begrüßungsbildschirm von openHAB sehen Sie nun eine neue Schnittstelle namens "REST API", wo Sie die Dokumentation der REST API leicht einsehen und testen können!

Alle verfügbaren Befehle werden in der REST-API-Dokumentation als Antwort auf die Schaltfläche "Try me out" angezeigt (möglicherweise sind einige Benutzereingaben für Pflichtfelder erforderlich).  


## Zusätzliche Erwägungen

Die REST-API unterstützt auch Server-Push-Abonnements mit Änderungsbenachrichtigung für bestimmte Ressourcen.

Eine letzte Bemerkung - wenn auf die REST-API von openHAB von einer anderen Domain aus zugegriffen wird, kann der folgende Fehler auftreten: Auf der angeforderten Ressource ist kein 'Access-Control-Allow-Origin'-Header vorhanden](https://community.openhab.org/t/cors-problem-at-rest-api/3712/10). 
In diesem Fall kann es notwendig sein, die Zeile `org.eclipse.smarthome.cors:enable=true` in der Datei `services/runtime.cfg` hinzuzufügen.

## Exec Binding
Dieses binding integriert die Möglichkeit, beliebige Shell-Befehle auszuführen.

Unterstützte Dinge
Gegenwärtig unterstützt das binding einen einzigen Typ von Thing, nämlich den Befehl Thing welcher wie folgt aussieht:
/usr/bin/python3@@/etc/openhab2/scripts/API.py@@%2$s

Konfiguration des Binding
Aus Sicherheitsgründen müssen alle Befehle auf der Whitelist geführt werden. Erlaubte Befehle müssen der Datei misc/exec.whitelist im Konfigurationsverzeichnis hinzugefügt werden. Jeder Befehl muss in einer eigenen Zeile stehen.
* intervall: Ein Intervall, in Sekunden, in dem der Befehl wiederholt ausgeführt wird. Die Standardeinstellung ist 60 Sekunden, die auf 0 gesetzt wird, um eine automatische Wiederholung zu vermeiden.
* timeout: Ein Time-out, in Sekunden, die Ausführung des Befehls, und schliesslich ein Time-out
* autorun: Ein boolescher Parameter, der bewirkt, dass der Befehl jedes Mal sofort ausgeführt wird, wenn dem Eingangskanal ein anderer thing-Befehl gesendet wird. Wenn Sie Autorun wählen, möchten Sie vielleicht auch Intervall=0 setzen. Beachten Sie, dass das erneute Senden desselben Befehls keine Ausführung auslöst.
