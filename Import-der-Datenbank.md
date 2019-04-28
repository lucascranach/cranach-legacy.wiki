# Import der Cranach Archiv Datenbank

Dazu werden eine Reihe von XML Dateien geliefert. Dieser XML Export aus dem zentralen Bildarchiv ist nicht inkrementell sondern immer vollständig. Zum Importieren braucht man den kleinen Java Importer **CDA-XML-Import.jar**. Aber zunächst muss die Datenbank vorbereitet werden.

![XMl Export](images/screenshot-xml-export.jpg "XML Export")
> Bild: Beispiel ein XML Exportarchivs


## Datenbank vorbereiten

### Anmeldung

Zunächst muss sich in die administrative Datenbank-Oberfläche des Cranach-Projekts eingeloggt werden. Hierfür in einem beliebigen Internetbrowser die Url http://www.lucascranach.org/phpmyadmin eingegeben und im Login Bereich die nutzereigene Authentifizierung durchführen.

### Import Datenbank bereinigen

Nun muss die Datenbank für den Import vorbereitet werden. Als erstes wählen wir auf der linken Seite die Datenbank „cdaSqlImport“ an.

Nun gelangen wir in den Datenbankbereich hier werden sämtliche Tabellen und Strukturen dargestellt.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlImport“ befindet!

Als nächstes Klicken wir oben rechts auf löschen und bestätigen die Sicherheitsabfrage mit ok.

Als nächstes erstellen wir eine „cdaSqlImport“ Datenbank in dem wir im Pulldown-­Menü auf der linken Seite die Datenbank „cdaSql“ auswählen. 14

Im Datenbankbereich oben rechts Klicken wir auf Operationen um hier die original Datenbank-Struktur in unsere „cdaSqlImport“ Datenbank zu kopieren.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSql“ befindet!

Im Bereich „Datenbank kopieren nach:“ geben wir den Namen „cdaSqlImport“ ein, wählen „Nur Struktur“ und Klicken auf „OK“.

Die Meldung „Datenbank cdaSql wurde nach cdaSqlImport kopiert“ bestätigt dass die Struktur erfolgreich importiert wurde.

### Backup der Frontend Datenbank erstellen

Zum Erstellen des Backups hängen / kopieren wir zuerst die Datenbank „cdaSqlBackup“ um in „cdaSqlBackupNo2“. Hierfür wählen wir im Dropdown Menü auf der linken Seite die richtige Datentabelle aus. 15

Nun gelangen wir in den Datenbankbereich hier werden sämtliche Tabellen und Strukturen dargestellt.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlBackupNo2“ befindet!

Als nächstes Klicken wir oben rechts auf löschen und bestätigen die Sicherheitsabfrage mit ok.

Nun wechseln wir im Menü auf der linken Seite in die Tabelle „cdaSqlBackup“.

Im Datenbankbereich oben rechts Klicken wir auf Operationen um hier das Backup in BackupNo2 zu kopieren.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlBackup“ befindet!

Im Bereich „Datenbank kopieren nach:“ geben wir den Namen „cdaSqlBackupNo2“ ein, wählen „Struktur und Daten“ und Klicken auf „OK“.

Die Meldung „Datenbank cdaSqlBackup wurde nach cdaSqlBackupNo2 kopiert“ bestätigt dass die Tabelle erfolgreich umkopiert wurde.

Als nächstes muss die Frontend Tabelle „cdaSql“ mit exakt den selben Schritten in die Datenbank „cdaSqlBackup“ kopiert werden.

Zuerst müssen wir die Backup Datenbank bereinigen:

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlBackup“ befindet!

Als nächstes Klicken wir oben rechts auf löschen und bestätigen die Sicherheitsabfrage mit ok.

Nun wechseln wir im Menü auf der linken Seite in die Tabelle „cdaSql“.

Im Datenbankbereich oben rechts Klicken wir auf Operationen um hier die original Datenbank cdaSql in das Backup zu kopieren.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSql“ befindet!

Im Bereich „Datenbank kopieren nach:“ geben wir den Namen „cdaSqlBackup“ ein, wählen „Struktur und Daten“ und Klicken auf „OK“.

Die Meldung „Datenbank cdaSql wurde nach cdaSqlBackup kopiert“ bestätigt dass die Tabelle erfolgreich umkopiert wurde. Das Backup ist nun abgeschlossen!

## Import der XML-Dokumente

### Metadaten in die Import-Datenbank übertragen

Da sich die Metadaten nicht in den Importierten XML-Dokumenten befinden müssen diese aus der Datenbank „cdaSqlAdmin“ übertragen werden.

Im Menü auf der linken Seite die Tabelle „cdaSqlAdmin“ auswählen. 18

Nun gelangen wir in den Datenbankbereich hier werden sämtliche Tabellen und Strukturen dargestellt.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlAdmin“ befindet!

Im Datenbank-Menü muss nun die Tabelle „Metadata“ selektiert werden.

Im Datenbankbereich oben rechts Klicken wir auf Operationen um hier die Metadata-­Tabelle in cdaSqlImport zu kopieren.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlAdmin -> Tabelle Metadata“ befindet!

In der Box „Kopiere Tabelle nach“ muss die Datenbank „cdaSqlImport“ ausgewählt und im Tabellennamen „Metadata“ eingetragen werden. Weiterhin muss die Auswahl auf „Nur Daten“ stehen.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man wirklich die Datenbank „cdaSqlImport“ gewählt und der Name „Metadata“ eingetragen wurde!

Mit Klick auf „OK“ werden die Daten übertragen. Die Nachricht „Tabelle cdaSqlAdmin.Metadata wurde nach cdaSqlImport.Metadata kopiert“ bestätigt den korrekten Ablauf.

### Öffnen der Java Applikation

Die Applikation muss aufgrund der anwachsenden XML-Knoten zunächst eine große Menge an Daten in den Speicher vorladen. Aus diesem Grund darf die Software nicht einfach mit einem DoppelKlick, sondern mit Aufruf aus der Kommandozeile gestartet werden. Bei diesem Befehl werden dem Programm noch Parameter übergeben die der Software mehr Speicherplatz reservieren.

Zunächst muss das Terminal auf dem lokalen Rechner ausgeführt werden. Mit Klick auf den „Windows Start Button“ und anschließend auf „Ausführen“ öffnet sich ein kleines Suchfenster. 20

In dem Ausführen-Fenster tragen wird in der Zeile Öffnen den Befehl „cmd“ ein und Klicken auf „OK“.

In der geöffneten Konsole müssen wir nun in den Dateipfad wechseln in dem sich die zuvor erstellte JAR-Datei befindet. Der Befehl „cd <Pfad>“ wechselt in den nächsten Pfad, „cd ..“ geht ein Verzeichnis zurück.

> TIPP: Mit einem Klick auf Tab am Keyboard vervollständigt sich das Verzeichnis, ein DoppelKlick auf Tab zeigt die möglichen Verzeichnisse an.

Mit dem Befehl „dir“ wird der Inhalt des derzeitigen Verzeichnisses angezeigt.

Wenn man sich im richtigen Verzeichnis mit der erstellten JAR-Datei befindet muss zum Ausführen der CDA-XML Applikation der Befehl „java –Xms512m –Xmx512 –jar cda.jar“ eingegeben werden.

> ACHTUNG: Je nach dem wie man die JAR-Datei benannt hat kann der letzte begriff cda.jar abweichen.

Nun sollte sich die CDA-Applikation öffnen. Ist dies nicht der Fall muss überprüft werden ob auf dem Rechner Java installiert wurde.

#### Öffnen auf dem Mac

> Christian: Auf dem Mac habe ich einfach das *.jar File geöffnet, weil ich die Anwendung anders nicht starten konnte.

### XML-Dokumente einlesen

#### Identification-Report

Nun kann man mit dem einlesen der XML-Dateien beginnen. Die ersten Dokumente die importiert werden müssen sind zwingend die Datenübersichtsdaten. Diese sind in den neuen Export meist auf zwei Teile aufgeteilt. Diese müssen sukzessive eingelesen werden. Im Beispielexport sind dies folgende Dateien:
- CDA_DatenübersichtAlles_P1_20181015.xml
- CDA_DatenübersichtAlles_P2_20181015.xml

Für den Import der Datenübersicht muss in der Software die Auswahl auf „Identification-Report“ stehen. Danach wählt man über den Button „Select Xml-File“ den richtigen XML-Report aus.

> ACHTUNG: Bitte vor dem öffnen nochmals überprüfen ob zuerst Teil 1 ausgewählt wurde.

Nach einer kurzen Zeit sollte in der geöffneten Konsole nun das Logging beginnen. Dies zeigt an dass die XML-Daten importiert werden.

Bei Abschluss des Imports wird das Log-File in der Software angezeigt. Die nächsten Dokumente können nun ausgewählt und importiert werden.

Um sicher zu sein ob der Import-Vorgang wirklich abgeschlossen ist kann man nochmals die letzten Zeilen aus dem Log und der Software vergleichen.

#### Conservation-Report

Für den Import der Restaurierungsdokumente muss in der Software die Auswahl auf „Conservation-Report“ stehen. Danach wählt man über den Button „Select Xml-File“ den richtigen XML-Report aus. Im Beispielexport sind dies folgende Dateien:
- CDA_RestDokumente_P1_20181016.xml
- CDA_RestDokumente_P2_20181016.xml

> ACHTUNG: Bitte vor dem öffnen nochmals überprüfen ob zuerst Teil 1 ausgewählt wurde.

#### Literature-Report

Für den Import der Literaturdokumente muss in der Software die Auswahl auf „Literature-Report“ stehen. Danach wählt man über den Button „Select Xml-File“ den richtigen XML-Report aus. Im Beispielexport ist das die Datei:
- CDA_Literaturverweise_20181016.xml


#### Transcription-­Report

Für den Import der Archivalien muss in der Software die Auswahl auf „Transcription-­Report“ stehen. Danach wählt man über den Button „Select Xml-File“ den richtigen XML-Report aus. Im Beispielexport ist das die Datei:
- CDA-A_Datenübersicht_20181016.xml

#### Anpassung der UIDs

Im letzten Schritt der CDA-Applikation müssen die UID-Nummern der Metadaten auf den neuen Import angepasst werden.

Über „File“ wird der Menüpunkt „UIDConvert“ ausgewählt. Wenn im Logging-Bereich die Konvertierung nicht mehr läuft ist der Vorgang abgeschlossen.

## Import Thesaurus Dokumente

Für den Import der Thesaurus-Daten muss mit einem FTP-Client auf den Webserver zugegriffen werden.

Sollte sich auf dem lokalen Rechner keine FTP-Software befinden kann man sich beispielsweise die freie Software von Filezilla herunter laden und installieren.

In Filezilla öffnet man mit Klick auf den linken Button den „Servermanager“.

Im „Servermanager“ muss zunächst mit Klick auf „Neuer Server“ ein Zugang erstellt werden - dieser kann je nach Wunsch benannt werden. Im Allgemeinen Bereich auf der linken Seite sind nun folgende Eintragungen zu tätigen:
- Server: www.lucascranach.org
- Protokoll: FTP – File Transfer Protocol 27
- Verschlüsselung: Unverschlüsseltes FTP verwenden
- Verbindungsart: Normal
- Für Benutzer und Passwort sollte die eigene Authentifizierung ausgewählt werden.

Mit Klick auf Verbinden wird nun eine Verbindung zum Webserver hergestellt!

Nach der erfolgreichen Verbindung zum Server befindet man sich zunächst im eigenen „Home-Verzeichnis“.

Um in den Bereich des Webservers zu wechseln und direkt in den Zielordner des Thesaurus-Dokuments zu gelangen muss zunächst in der Zeile „Server:“ „/var/www/html/src/xml“ eingegeben und mit Return bestätigt werden.

Nun muss auf der linken Seite in das Verzeichnis gewechselt werden in dem sich das Thesaurus-Dokument befindet. 28

Um die XML-Datei nun auf den Webserver zu laden muss diese doppelt geKlickt werden.

Der Menüpunkt unten zeigt an ob die Übertragung erfolgreich war.

Zuerst muss die original Thesaurus-Datei umbenannt werden, somit wird diese nicht überschrieben. Für diesen Vorgang wählen wir die Datei „ThesXMLExport.xml“ mit einem Rechtsklick aus. Im Menü gehen wir auf Umbenennen.

Der Dateiname wird mit einem aktuellen Datum versehen z.B. „ThesXMLExport_26-04-­2014.xml“ (Bitte in der Benennung keine Punkte oder Umlaute verwenden).

Im nächsten Schritt wird die neu auf den Webserver hochgeladene XML-Datei mit einem Rechtsklick ausgewählt und die Dateiberechtigungen angepasst.

Mit Klick auf „Dateiberechtigungen“ öffnet sich ein Fenster – hier muss unter „Numerischer Wert:“ der Wert „775“ eingegeben und mit Klick auf „OK“ bestätigt werden.

Abschließend muss die neu auf den Webserver geladene XML-Datei mit einem Rechtsklick selektiert werden.

Die ausgewählte Datei wird in „ThesXMLExport.xml“ umbenannt.

## Datenbank cdaSqlImport in cdaSqlAdmin wandeln

Der vorletzte Schritt ist nun die Datenbank „cdaSqlImport“ in „cdaSqlAdmin“ umzubenennen und somit dem Cranach Team zur inhaltlichen Kontrolle bereit zu stellen.

Zunächst muss man sich nochmals in die administrative Datenbank-Oberfläche des Cranach-Projekts einloggen http://www.lucascranach.org/phpmyadmin.

Nun wechseln wir im Menü auf der linken Seite in die Tabelle „cdaSqlAdmin“.

Zuerst müssen wir die Admin Datenbank „cdaSqlAdmin“ umkopieren:

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlAdmin“ befindet!

Im Datenbankbereich oben rechts Klicken wir auf Operationen um hier die Datenbank cdaSqlAdmin in cdaSqlAdminTmp umzubenennen.

Nach dem die Umbenennung erfolgreich abgeschlossen wurde, wählen wir auf der linken Seite die Datenbank „cdaSqlImport“ an.

Wir gelangen in den Datenbankbereich hier werden sämtliche Tabellen und Strukturen dargestellt.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlImport“ befindet!

Im Datenbankbereich oben rechts Klicken wir auf Operationen um hier die cdaSqlImport zu kopieren.

Im Bereich „Datenbank kopieren nach:“ geben wir den Namen „cdaSqlAdmin“ ein, wählen „Struktur und Daten“ und Klicken auf „OK“.

Die Meldung „Datenbank cdaSqlImport wurde nach cdaSqlAdmin kopiert“ bestätigt dass die Tabelle erfolgreich umkopiert wurde.

Der Import kann jetzt vom Team unter der URL [http://lucascranach.org/admin](http://lucascranach.org/admin) überprüft werden.

## Import live schalten

Der letzte Schritt ist nun die Datenbank „cdaSqlAdmin“ in „cdaSql“ umzubenennen und somit das Update livezuschalten.

Zunächst muss man sich nochmals in die administrative Datenbank-Oberfläche des Cranach-Projekts einloggen http://www.lucascranach.org/phpmyadmin.

Nun wechseln wir im Menü auf der linken Seite in die Tabelle „cdaSql“.

Zuerst müssen wir die Live Datenbank „cdaSql“ umkopieren:

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSql“ befindet!

Im Datenbankbereich oben rechts Klicken wir auf Operationen um hier die Datenbank cdaSql in cdaSqlTmp umzubenennen.

Nach dem die Umbenennung erfolgreich abgeschlossen wurde, wählen wir auf der linken Seite die Datenbank „cdaSqlAdmin“ an.

Wir gelangen in den Datenbankbereich hier werden sämtliche Tabellen und Strukturen dargestellt.

> ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlAdmin“ befindet!

Im Datenbankbereich oben rechts Klicken wir auf Operationen um hier die cdaSqlAdmin zu kopieren.

Im Bereich „Datenbank kopieren nach:“ geben wir den Namen „cdaSql“ ein, wählen „Struktur und Daten“ und Klicken auf „OK“.

Die Meldung „Datenbank cdaSqlAdmin wurde nach cdaSql kopiert“ bestätigt dass die Tabelle erfolgreich umkopiert wurde.

## Aufbau der Overview Tabelle

Für die Dev Version muss noch eine zusätzliche Tabelle in der DB aufgebaut werden. Das notwendige SQL Statement befindet sich unter:

`/home/mkpacc/SCRIPTS/sql-scripts/objectIndex.sql`

**Der Importvorgang ist nun abgeschlossen.**