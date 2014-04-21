Wenn du eine Schule hinzufügen möchtest, gibt es zwei mögliche Szenarien:
* Deine Schule nutzt eine [unterstützte Vertretungsplan-Software](#unterst%C3%BCtzte-vertretungspl%C3%A4ne)
* Die Vertretungsplan-Software oder das Layout deiner Schule wird [noch nicht unterstützt](#neue-systeme-hinzuf%C3%BCgen)

## Unterstützte Vertretungspläne
Wenn dein Vertretungsplan schon unterstützt wird, ist es wahrscheinlich sehr leicht, ihn in die App einzubinden. Normalerweise musst du nur eine JSON-Datei mit Informationen über die Schule erstellen. Wie diese Datei aussehen muss, unterscheidet sich je nach System und ist unten aufgelistet.

Die App unterstützt im Moment folgende Vertretungsplan-Softwares und -Layouts:
* [GP Untis](http://www.grupet.at/de/produkte/untis/uebersicht_untis.php) Info-Stundenplan (nicht WebUntis!)
    * Info-Stundenplan (Beispiel: [AKG Bensheim](http://www.akg-bensheim.de/akgweb2011/content/Vertretung/default.htm))
    * Monitor-Stundenplan (Beispiel: [Lornsenschule Schleswig](http://vertretung.lornsenschule.de/schueler/subst_001.htm))

### Allgemeine Inhalte in der JSON-Datei
```
{
    "name": "Lornsenschule",    <- Name der Schule
    "city": "Schleswig",        <- Stadt
    "api": "untis-monitor",     <- Art des Stundenplans
    "data": {
                                <- Der Inhalt hier unterscheidet sich je nach Vertretungsplan (siehe unten)
    },
    "additional_info": [
        "winter-sh"             <- Zusätzlich anzuzeigende Informationen (hier: Winter-Schulausfall in Schleswig-Holstein)
    ]
}
```

### Untis Info-Stundenplan (`untis-info`)
```
"data": {
    "encoding": "ISO-8859-1",      <- Kodierung der Seite
    "baseurl":                     <- Basis-URL (Start-Adresse des Vertretungsplans, ohne "default.htm")
        "http://www.akg-bensheim.de/akgweb2011/content/Vertretung"
    "stand_links": true,           <- Bei einigen Vertretungsplänen ist der Stand nicht rechts (unter dem Schulnamen), sondern
                                       direkt über dem Vertretungsplan angegeben (optional, Standardwert: false)
    "columns": [                   <- Spaltenreihenfolge in der Tabelle
        "class", "ignore", "lesson", "type", "previousSubject", "subject", "previousRoom", "room", "desc" ],
    "class_in_extra_line": true,   <- Ob die Klasse in einer extra Zeile steht oder bei jeder Vertretung mit in der Zeile (optional, Standardwert: false)
    "classes_separated": false,    <- Ob die Klassen durch Kommata getrennt sind ("5a, 5b, 5c" oder "5abc") (optional, Standardwert: true)
}
```

### Untis Monitor-Stundenplan (`untis-monitor`)
```
"data": {
    "encoding": "ISO-8859-1",     <- Kodierung der Seite
    "urls": [
        {
	    "url":                <- Adresse des Vertretungsplans
                 "http://vertretung.lornsenschule.de/schueler/f1/subst_001.htm",
	    "following": false    <- Auf true setzen, wenn weitere Seiten automatisch angezeigt werden
        },
        {
	    "url": "http://...",  <- es können auch mehrere Adressen eingefügt werden
	    "following": false
        }
    ],
    "stand_links": true,          <- Bei einigen Vertretungsplänen ist der Stand nicht rechts (unter dem Schulnamen), sondern
                                  direkt über dem Vertretungsplan angegeben (optional, Standardwert: false)
    "columns": [                  <- Spaltenreihenfolge in der Tabelle
        "lesson", "type", "subject", "previousSubject", "room", "desc" ],
    "class_in_extra_line": true,  <- Ob die Klasse in einer extra Zeile steht oder bei jeder Vertretung mit in der Zeile (optional, Standardwert: false)
    "classes_separated": false,   <- Ob die Klassen durch Kommata getrennt sind ("5a, 5b, 5c" oder "5abc") (optional, Standardwert: true)
    "classes": [                  <- Liste aller Klassen für diese Schule (kann nicht automatisch ermittelt werden)
        "05a", "05b", ... ] 
}
```

## Neue Systeme hinzufügen
Hierzu musst du eine neue Klasse erstellen, die den `BaseParser` erweitert. Dabei kannst du dich wahrscheinlich an den bereits vorhandenen Klassen `UntisInfoParser` und `UntisMonitorParser` orientieren.
Außerdem muss in der Methode `getInstance` des `BaseParser` auf deine neue Klasse verwiesen werden. Dort werden die Attribute definiert, die im Feld `api` der JSON-Dateien angegeben werden müssen. Bei Fragen hierzu kannst du mich gern kontaktieren (johan.forstner@gmail.com).