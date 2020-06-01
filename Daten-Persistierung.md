# Persistence

openHAB kann Daten über die Zeit speichern; dies wird als Persistence bezeichnet.
Die Daten können zu einem späteren Zeitpunkt abgerufen werden, z.B. um Ihr System nach dem Start wiederherzustellen oder um Diagramme für die Anzeige auf einer Benutzeroberfläche vorzubereiten.

openHAB persistiert Item-Zustände in einer Datenbank, und die meisten gängigen Datenbanken werden unterstützt.
Sie können mehr als ein Persistenz-Add-On geladen haben, und jedes davon kann unabhängig konfiguriert werden.

Konfigurationsanweisungen finden Sie in der Dokumentation [available persistence service add-on](/addons/#persistence) für das von Ihnen gewählte Persistenz-Add-on.

## Standard-Persistenzdienst

Es ist wichtig, einen Standard-Persistenzdienst auszuwählen.

Um einen Standard-Persistenzdienst auszuwählen, wählen Sie in der Paper UI Konfiguration und dann System im Seitenmenü.
Scrollen Sie nach unten zu "Persistence" und wählen Sie folgenden Standard-Persistenzdienst aus der Dropdown-Liste:
**InfluxDB (0.9 and newer) Persistence**
Beachten Sie, dass Sie zuerst ein Persistenz-Add-on installieren müssen, bevor Sie diese Auswahl treffen können.
Gehen Sie hierzu unter Addons zu InfluxDB persistance v0.9 and newer und klicken sie auf installieren. 
Stellen Sie sicher, dass Sie Ihre Wahl speichern, sobald Sie Ihren Standard-Dienst ausgewählt haben.

## Persistenz-Konfiguration

Anhand der folgenden Informationen können Sie feststellen, welche Zustände von Item persistent sind, wann sie persistent sind und wo sie gespeichert sind.

Persistenzstrategien werden in einer Datei namens `<persistenceservice>.persist` konfiguriert, die in `$OPENHAB_CONF/persistence` gespeichert ist.
 Das passiert in der Datei influxdb.cfg:

```sudo vim /etc/openhab2/services/influxdb.cfg```


### Persistenz-Trigger

Die Persistenz des Zustands eines Items kann ausgelöst werden, wenn sich der Zustand des Items ändert oder wenn das Item aktualisiert wird (auch wenn sich sein Zustand nicht geändert hat).
Persistenz kann auch durch ein zeitbezogenes Ereignis ausgelöst werden (siehe Cron Persistence Triggers weiter unten).

### Strategien

Dieser Abschnitt erlaubt es Ihnen, eine oder mehrere `Strategien` zu benennen und zu definieren und eine Standardstrategie auszuwählen.
Die Syntax lautet wie folgt:

```Java
Strategien {
  <strategyName1> : "cronexpression1"
  <strategyName2> : "cronexpression2"
  ...
  default = everyChange
  ...
}
```

Der "Standard"-Parameter weist eine Strategie zu, die zu verwenden ist, wenn eine solche nicht im Abschnitt "items" unten angegeben ist.
Der "Standard"-Parameter kann im Abschnitt "Strategien" weggelassen werden, aber nur, wenn in jeder Zeile des Abschnitts "items" eine Strategie angegeben ist.
Wenn der "Strategie"-Teil der "Item"-Liste im "Items"-Abschnitt weggelassen wird, wird die im "Strategien"-Abschnitt angegebene "Standard"-Strategie angewendet.

##### Vordefinierte Strategien

Die folgenden Strategien sind intern definiert und können anstelle von `StrategyName` oben verwendet werden:

- `everyChange`: Persistenz des Zustandes von item, wenn sich sein Zustand geändert hat.
- `everyUpdate`: Persistenz des Status eines Items immer dann, wenn sein Status aktualisiert wurde, auch wenn er sich nicht geändert hat
- `RestoreOnStartup`: Laden und Initialisieren des letzten persistenten Zustands des Items beim Start von openHAB (wenn der Zustand des Items undefiniert ist (`UNDEF`)).

##### Cron Persistence-Trigger
openHAB verwendet [Quarz] (http://www.quartz-scheduler.org/documentation/quartz-2.1.x/quick-start.html) für zeitbezogene Cron-Ereignisse.
Weitere Informationen finden Sie im [Regel-Artikel]({{{{base}}}/configuration/rules-dsl.html#time-based-trigger).

### Items

Dieser Abschnitt definiert, welche Items mit welcher Strategie persistiert werden sollen.
Die Syntax lautet wie folgt:

````Java
items {
    <Postenliste1> [-> "<alias1>"] : [Strategie = <Strategie1>, <Strategie2>, ...]
    <Postenliste2> [-> "<Alias2>"] : [Strategie = <StrategieX>, <StrategieY>, ...] : [Strategie = <StrategieX>, <StrategieY>, ...]
    ...

}
```

wobei `<itemlist>` eine durch Komma getrennte Liste ist, die aus einer oder mehreren der folgenden Optionen besteht:

- `*" - diese Zeile sollte für alle item im System gelten
- `<itemName>` ein einzelnes Item, das durch seinen Namen identifiziert wird. Dieses Item kann ein Gruppen-Item sein.  Beachten Sie jedoch, dass nur der Gruppenwert persistiert wird.  Der Wert der einzelnen Gruppenmitglieder wird bei dieser Option nicht persistent bleiben.
- `<groupName>*" - alle Mitglieder dieser Gruppe werden persistiert, aber nicht die Gruppe selbst. Wenn keine Strategien angegeben sind, werden die im ersten Abschnitt angegebenen Standardstrategien angewendet.  Optional kann ein Alias angegeben werden, wenn der Persistenzdienst besondere Namen erfordert (z.B. eine Tabelle, die in einer Datenbank verwendet werden soll, eine Feed-ID für einen IoT-Dienst usw.).
Beachten Sie, dass * in diesem Zusammenhang KEIN Platzhalterzeichen ist.

Der untenstehende Beispielabschnitt "Items" nutzt einen "Standard"-Eintrag im Abschnitt "Strategien" aus.
Angenommen, der Abschnitt `Strategien` enthält die Zeile:


## Unten finden Sie eine vollständige Beispielkonfigurationsdatei für Persistence:

// persistence strategies have a name and definition and are referred to in the "Items" section
Strategies {
        everyHour : "0 0 * * * ?"
        everyDay  : "0 0 0 * * ?"

        // if no strategy is specified for an Item entry below, the default list will be used
       default = everyChange
}

/*
 * Each line in this section defines for which Item(s) which strategy(ies) should be applied.
 * You can list single items, use "*" for all items or "groupitem*" for all members of a group
 * Item (excl. the group Item itself).
 */
Items {
        // persist the Item state of Heating_Mode and Notifications_Active on every change and restore them from the db at startup
        Heating_Mode, Notifications_Active: strategy = everyChange, restoreOnStartup

        // additionally, persist all temperature and weather values every hour
        Temperature*, Weather* : strategy = everyHour
}

## Standart-Konfiguration:
***


`// persistence strategies have a name and definition and are referred to in the "Items" section

Strategies {

        everyHour : "0 0 * * * ?"

        everyDay  : "0 0 0 * * ?"

        //restoreOnStartup = initialize last value at startup

        // if no strategy is specified for an Item entry below, the default list will be used

       default = everyChange

}



/*

 * Each line in this section defines for which Item(s) which strategy(ies) should be applied.

 * You can list single items, use "*" for all items or "groupitem*" for all members of a group

 * Item (excl. the group Item itself).

 */

Items {

        // persist the Item state of Heating_Mode and Notifications_Active on every change and restore them from the db at startup

        Light*, Notifications_Active: strategy = everyChange, restoreOnStartup

        Fan*, Notifications_Active: strategy = everyChange, restoreOnStartup



        // additionally, persist all shelly things by every change            

        Shelly*, Notifications_Active: strategy = everyChange
}
`