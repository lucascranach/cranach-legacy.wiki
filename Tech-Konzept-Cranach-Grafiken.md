Für die Grafiken müssen wir bis Ende Juni einen daten-gestützten Prototypen vorweisen. Insgesamt möchte ich das komplette Cranach Projekt aufräumen, inkl. DevOps/ Deployment. Wie wir das zeitlich machen, weiß ich noch nicht. Ich würde die Grafiken jetzt mal als erste Annäherung an das Thema betrachten.

## Datenimport & Datenhaltung
Hier müssen wir einen neuen Importer entwickeln. Ich hatte schon mal angefangen, aber hier sollte Jorge mal einen schöneren Aufschlag machen, der dann in Zusammenarbeit mit Sebastian komplettiert werden sollte. 

**Datenhaltung (Prio 1) **
Da wir im Grunde keine Daten zum Bestand hinzufügen und die Daten in einer anderen Datenbank außerhalb unseres Hoheits- und Verantwortungsbereichs liegen, würde ich vorschlagen die Datenstruktur für das Onlinearchiv so zu optimieren, dass wir sie schnell und einfach abfragen können. Somit würde ich die Daten gerne auf möglichst wenige Tabellen verteilen. Falls jemand hierzu eine andere Meinung hat: bitte melden :) Als Datenbank hätte ich keinen Kummer damit, wenn wir auf MySQL bleiben. Andere Vorschläge sind auch willkommen, denn ggf. wäre eine auch dokumentenbasierte Datenbank durchaus sinnvoll. Dies würde allerdings Anpassungen der Serverinfrastruktur erfordern.  

**Importer (Prio 1) **
Einen ersten [Quick&Dirty Aufschlag](https://github.com/th-koeln/cranach/tree/importer) hab ich gemacht. Praktisch wäre es, wenn dieser nicht nur ein Ausgabeformat, z.B. SQL, sondern mehrere. Im aktuellen Fall schreibt er JSON und eine Verzeichnisstruktur mit Markdown Files.

## Datenschnittstelle-/ Datenzugriff (Prio 2)
Hier würde ich bevorzugt GraphQL verwenden, um damit mal im Rahmen dieses Projekts warm zu werden und GQL mal in einem produktiven Kontext zu nutzen. Die Serverseite würde ich hier gern mit PHP oder NodeJS bedienen.

## Clientseite (Prio 2)
Den Client würde ich bevorzugt mit Vue.js versorgen. Andere JS-SPA Frameworks wären aber auch fein. Hier bin ich recht emotionslos. Da wir bis Ende Juni eine erste Version brauchen, wäre es vermutlich aus Velocity-Gründen praktisch hier etwas zu benutzen, was wir (hüstl, Jorge) schon kennen/ können.

## JAMStack
Insgesamt würde ich gerne den JAMStack Ansatz hier mal in einem anderen Kontext verproben, so dass alle Basisdaten via Static Page Generator bereit gestellt werden und alles weitere via JS hinzugefügt wird. Meine erste Wahl wäre hier Hugo CMS, weil es schnell ist und ich hier schon eine Codebase habe. Den Ansatz können wir grundsätzlich noch mal diskutieren, für den Prototypen würde ich ihn auf jeden Fall einsetzen.

## Mockup/ Prototyp Cranach Grafiken (Prio 1)
Diesen brauchen wir bis Ende Juni 2019. Dazu würde ich auf Basis von Hugo CMS angereichert einen wirklichen sehr basalen Prototyp aufbauen, den wir mit ein paar Vue.js Funktionen verfeinern. Ich lege hier vor. JS müsste von Jorge kommen.

## Deployment/ DevOps
Hier können wir zum Start keine großen Dinge machen/ erwarten, denn der Provider ist bislang eher träge. Mittelfristig würde ich da schon ganz gerne eine zeitgemäße Architektur mit Docker & Co fahren. Das wäre aber auch ein schönes Thema für eine Abschlussarbeit.
 
## Alternativen und Ergänzungen 

**KirbyCMS **
Tja, das neue Kirby fixt mich schon an und es wäre definitiv eine Alternative zu Hugo. Der Vorteil wäre, dass wir damit relativ leicht zusätzlichen, redaktionellen Content verfügbar machen könnten. Das wäre manchmal schon praktisch. Außerdem gibt es ein paar Features, die wirklich gut zum Cranach Projekt passen: REST API & Headless CMS, Virtual pages & external data sources, Asynchronous media API. Damit wäre GraphQL allerdings raus.

**Elastic Search **
Es gibt einige Suchen, für die ES durchaus sinnvoll sein könnte. Auch die Facettierung könnte uns helfen, ebenso wie die Fuzzy Search und vermutlich noch ein paar andere Features.

mehr fällt mir gerade nicht ein.