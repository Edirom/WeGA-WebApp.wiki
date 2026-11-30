## Participants

Steffen, Christian, Peter

## Agenda

### Reports 

* HenDI release 7.0.0 – congrats! Next HenDI release 7.1.0 scheduled for January; will not update data (maybe minor corrections) but update the WebApp to the latest WeGA-WebApp

### Update on PRs

* [contributing docs and agents.md](https://github.com/Edirom/WeGA-WebApp/pull/775)
* [add docs folder scaffold](https://github.com/Edirom/WeGA-WebApp/pull/776) 
* [introduce timeline for var documents](https://github.com/Edirom/WeGA-WebApp/pull/799)

### Proposals by Dennis

#### 1. Ein einheitliches Anpassungsmodul `my-util`

**Ist-Zustand**
- Jedes Projekt hat ein eigenes Util-Modul (`WeGA-util`, `Hendi-util` usw.).

**Vorschlag**
- Diese Module einheitlich in `my-util` umbenennen.
- Code, der bei jeder Nachnutzung angepasst werden muss, gezielt in dieses Modul auslagern.

**Nutzen**
- Es gibt genau ein Modul, das ein Projekt anpasst.
- Keine Namensänderung, keine Namespace-Anpassung/-Probleme.
- Das Modul ist fest in die Infrastruktur eingebunden und muss nicht für jedes Projekt neu verdrahtet werden.


#### 2. Icons über eine Namenskonvention einbinden

**Vorschlag**
- Eine feste Namenskonvention für Icons einführen, z. B. `icon-person`, `icon-<typ>`.
- Alle Icons in einem gemeinsamen Verzeichnis ablegen.
- Die verfügbaren Icontypen in der `options.xml` festlegen.
- In `img.xqm` genügt dann eine einzige Funktion: Sie fragt den Icontyp ab und baut den Pfad selbst zusammen.

**Nutzen**
- Neue oder geänderte Icons erfordern keine Codeänderung mehr, nur eine Datei und einen Eintrag in der `options.xml`.

--> https://github.com/Edirom/WeGA-WebApp/issues/809

#### 3. Dokumenttypen zentral definieren

**Vorschlag**
- Nach demselben Prinzip wie bei den Icons eine zentrale, abfragbare Liste der Dokumenttypen anlegen.
- Diese Liste nutzen alle Stellen, die Dokumenttypen kennen müssen, z. B. `wdt`, `api`, `facets`ten`.
- Die Definitionen könnten in `my-util.xqm` liegen (siehe Punkt 1). Die API ruft das Modul auf und liest zusammen mit der `options.xml` aus, welche Typen es gibt und wie sie spezifiziert sind.

**Nutzen**
- Für neue Dokumenttypen müssen keine neuen Validierungsfunktionen in `api.xqm` geschrieben werden.
- Die API führt nur noch aus, die Inhalte kommen von außen. Das erleichtert Erweiterungen.

**Zu klären**
- Lässt sich das tatsächlich vereinfachen, oder wird der Aufwand dadurch nur verlagert?

--> wird durch das `wdt` Modul geleistet

#### 4. Generalisieren der  `subversionHistory.xml`

Ziel: SVN und Git sollen beide unterstützt werden --> https://github.com/Edirom/WeGA-WebApp/issues/808

Frage: Soll das `@rev` Attribut aus der `subversionHistory.xml` etwas generischer benannt werden, z.B. `@vcsID`? 

### Next meeting


