1

Inhaltsverzeichnis

IMPORT CRANACH-­‐PROJEKT ENTWICKLUNGSUMGEBUNG ECLIPSE EINRICHTEN

ECLIPSE IDE SVN-­‐PLUGIN SUBVERSIVE

INITIALER CHECKOUT DES PROJEKTS LIBRARY PFADE ÄNDERN PROJEKT UPDATE AUSFÜHRBARE APPLIKATION ERSTELLEN (JAR) DATENBANK OPERATIONEN ANMELDUNG BACKUP DER FRONTEND DATENBANK ERSTELLEN IMPORT DER XML-­‐DOKUMENTE METADATEN IN DIE IMPORT-­‐DATENBANK ÜBERTRAGEN ÖFFNEN DER JAVA APPLIKATION XML-­‐DOKUMENTE EINLESEN IMPORT THESAURUS DOKUMENTE DATENBANK CDASQLIMPORT IN CDASQL WANDELN

Import Cranach-­‐Projekt

Entwicklungsumgebung Eclipse einrichten

Eclipse IDE

Zunächst muss Eclipse heruntergeladen und installiert werden. Am besten wäre die neueste Version, zu finden auf der offiziellen Eclipse-­‐Webseite, es sollte jedoch mindestens die Version „Kepler“ sein.

1 1 1 2 3 6 9 11 12 12 14 17 17 19 22 26 30 2

SVN-­‐Plugin Subversive

Um mit dem XML-­‐Import Tool immer auf dem neuesten Stand zu sein ist es wichtig ein Plugin für die Versionskontrolle einzurichten. In unserem Cranach-­‐Projekt ist dies Subversion (SVN).

In Eclipse wechseln wir in den Menüpunkt „Help“ und wählen hier „Install New Software“.

In dem sich öffnenden Fenster „Install“ muss der Button „Add“ gedrückt werden und die Adresse des Subversion Plugins hinzugefügt werden, der Name ist Optional. http://download.eclipse.org/technology/subversive/0.7/update-­‐site/

Die automatisch in den Installer geladenen Software-­‐Pakete müssen alle markiert werden und mit klick auf „Finish“ wird man durch die Installation geleitet.

Eclipse beendet sich nach der Installation der Pakete automatisch und startet sich neu. Nach dem Neustart öffnet sich der Eclipse-­‐Marketplace und fragt nach dem SVN-­Connector der verwendet werden soll. Hier wählen wir das SVN-­‐KIT 1.7.4 (oder neuer Falls vorhanden). 3

Sollte die Frage nach dem SVN-­‐Connector nicht automatisch kommen muss man diesen via Plugin-­‐Installation (siehe Subversion Installation) hinzufügen. http://www.svnkit.com

Um den SVN-­‐Connector zu aktivieren und / oder zur Kontrolle ob dieser automatisch aktiviert wurde, geht man in das „Eclipse“ Menü und wählt die Einstellungen.

In den Einstellungen wählen wir den Punkt „Team > SVN“ aus und gehen auf das Tab SVN Connector. Hier muss nun SVN-­‐Kit 1.7.4 oder neuer gewählt werden.

Initialer Checkout des Projekts

Damit das XML-­‐Import Software Projekt lokal und als neueste Version vorliegt muss dieses zunächst von unserem SVN-­‐Server ausgecheckt werden. 4

Hierfür klicken wir in Eclipse auf „Create a new Project“ und wählen im offenem Fenster „Project from SVN“ und klicken danach auf „Next“.

Im nächsten Fenster wählen wir „Create a new repository location“ und klicken wieder auf „Next“

Als nächstes muss der Pfad zu unserem Repository auf dem Cranach-­‐Server angelegt werden:

svn+ssh://lucascranach.org/var/local/svn/java 5

Weiterhin kann man hier – falls noch nicht vorhanden -­‐ die Nutzer-­‐Authentication hinzufügen. Danach mit „Next“ bestätigen.

Im folgenden Fenster muss nun CDA-­‐XML ausgewählt und nochmals auf „Next“ geklickt werden. 6

Im Fenster „Check Out As“ kann man den lokalen Projekt Namen wählen oder ändern. Weiterhin sollte „Check out as a project in the workspace“ vorselektiert sein.

Bei „Check out HEAD revision“ wird ein Haken gesetzten, die Tiefe („Depth“) muss voll rekursiv sein und unter „Allow unversioned obstructions“ sollte ebenfalls ein Haken gesetzt werden.

Nun bestätigen wir den Check out mit dem Button „Finish“ und das Projekt wird herunter geladen.

Library Pfade ändern

Da die Pfade zu den externen Bibliotheken beim ersten „Check out“ des Projekts noch nicht mit den lokalen Pfaden übereinstimmen müssen diese zunächst angepasst werden.

Hierfür muss der oberste Projektordner (CDA-­‐XML) mit der rechten Maustaste ausgewählt und der Menüpunkt „Properties“ gewählt werden. Dadurch gelangen wir in die Einstellungen des Projekts. 7

In dem sich öffnenden Fenster muss auf der linken Seite das Untermenü „Java Build Path“ gewählt werden.

Nun muss auf der rechten Seite der Menüpunkt „Libraries“ gewählt werden. Hier befinden sich alle Bibliotheken die das Projekt zur Kompilierung verwendet.

Anhand der rot ausgestrichenen Felder erkennt man nun welche Bibliothek-­‐Pfade noch angepasst werden müssen. 8

Hierfür betätigt man den Knopf „Add External Jars“.

Im Auswahlfenster muss nun der Pfad zum lokalen Projekt gewählt werden. Hier findet man auch die fehlenden Bibliotheken.

Mit diesen Schritten müssen nun alle drei nicht vorhandenen Libraries hinzugefügt werden. (jaxen.jar, jxl.jar, mysql-­‐connector-­‐java-­‐5.1.16-­‐bin.jar) 9

Nach dem man alle fehlenden Bibliotheken hinzugefügt hat kann man anschließend über auswählen der falschen Library und dem Button „Remove“ die ausgestrichenen JARs entfernen.

Projekt Update

Bevor man das XML-­‐Import Tool startet sollte zunächst ein Update vom Repository aufgerufen werden.

Zuerst muss mit der rechten Maustaste der Projekt-­‐Ordner markiert und geklickt werden.

Danach muss der Menüpunkt „Team“ gewählt und in dem weiteren Popupmenü „Update“ gewählt werden. 10

Mit diesem Schritt zieht Subversion ein aktuelles Update der Cranach-­‐Import-­‐Software. 11

Ausführbare Applikation erstellen (JAR)

Um nach einen Update die Software nutzen zu können muss zunächst aus den Quelldateien eine ausführbare Applikation erstellt werden.

Hierfür klicken wir im Menü auf File und wählen die Option Export an.

In dem geöffneten Fenster wählt man Java und dort den Punkt „Runnable Jar“ aus. 12

Falls notwendig sollte als Ausführungstyp „Java Application“ gewählt werden und in der Launch-­‐Konfiguration muss die Main Klasse des Software-­‐Pakets gewählt werden.

Weiterhin kann ein beliebiger Export-­‐Pfad -­‐ an dem sich die ausführbare Datei befinden soll -­‐ angegeben werden, der Name der Datei ist die letzte angegebene Endung in dem Pfad (im oberen Beispiel cda.jar).

ACHTUNG: Es empfiehlt sich die Datei auf dem Desktop zu speichern und in „cda.jar“ zu benennen!

Bei der Option Library Handling muss der zweite Punkt „Package required libraries into generated JAR“ markiert sein.

Mit klick auf Finish wird die JAR-­‐Datei erstellt. Sollte eine Warnmeldung generiert werden kann diese geschlossen und missachtet werden.

Datenbank Operationen

Anmeldung

Zunächst muss sich in die administrative Datenbank-­‐Oberfläche des Cranach-­‐Projekts eingeloggt werden. Hierfür in einem beliebigen Internetbrowser die Url-­‐Adresse http://www.lucascranach.org/phpmyadmin eingegeben und im Login Bereich die nutzereigene Authentifizierung durchführen. 13

Import Datenbank bereinigen

Nun muss die Datenbank für den Import vorbereitet werden. Als erstes wählen wir auf der linken Seite die Datenbank „cdaSqlImport“ an.

Nun gelangen wir in den Datenbankbereich hier werden sämtliche Tabellen und Strukturen dargestellt.

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlImport“ befindet!

Als nächstes klicken wir oben rechts auf löschen und bestätigen die Sicherheitsabfrage mit ok.

Als nächstes erstellen wir eine „cdaSqlImport“ Datenbank in dem wir im Pulldown-­Menü auf der linken Seite die Datenbank „cdaSql“ auswählen. 14

Im Datenbankbereich oben rechts klicken wir auf Operationen um hier die original Datenbank-­‐Struktur in unsere „cdaSqlImport“ Datenbank zu kopieren.

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSql“ befindet!

Im Bereich „Datenbank kopieren nach:“ geben wir den Namen „cdaSqlImport“ ein, wählen „Nur Struktur“ und klicken auf „OK“.

Die Meldung „Datenbank cdaSql wurde nach cdaSqlImport kopiert“ bestätigt dass die Struktur erfolgreich importiert wurde.

Backup der Frontend Datenbank erstellen

Zum erstellen des Backups hängen / kopieren wir zuerst die Datenbank „cdaSqlBackup“ um in „cdaSqlBackupNo2“. Hierfür wählen wir im Dropdown Menü auf der linken Seite die richtige Datentabelle aus. 15

Nun gelangen wir in den Datenbankbereich hier werden sämtliche Tabellen und Strukturen dargestellt.

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlBackupNo2“ befindet!

Als nächstes klicken wir oben rechts auf löschen und bestätigen die Sicherheitsabfrage mit ok.

Nun wechseln wir im Menü auf der linken Seite in die Tabelle „cdaSqlBackup“.

Im Datenbankbereich oben rechts klicken wir auf Operationen um hier das Backup in BackupNo2 zu kopieren. 16

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlBackup“ befindet!

Im Bereich „Datenbank kopieren nach:“ geben wir den Namen „cdaSqlBackupNo2“ ein, wählen „Struktur und Daten“ und klicken auf „OK“.

Die Meldung „Datenbank cdaSqlBackup wurde nach cdaSqlBackupNo2 kopiert“ bestätigt dass die Tabelle erfolgreich umkopiert wurde.

Als nächstes muss die Frontend Tabelle „cdaSql“ mit exakt den selben Schritten in die Datenbank „cdaSqlBackup“ kopiert werden.

Zuerst müssen wir die Backup Datenbank bereinigen:

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlBackup“ befindet!

Als nächstes klicken wir oben rechts auf löschen und bestätigen die Sicherheitsabfrage mit ok.

Nun wechseln wir im Menü auf der linken Seite in die Tabelle „cdaSql“.

Im Datenbankbereich oben rechts klicken wir auf Operationen um hier die original Datenbank cdaSql in das Backup zu kopieren. 17

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSql“ befindet!

Im Bereich „Datenbank kopieren nach:“ geben wir den Namen „cdaSqlBackup“ ein, wählen „Struktur und Daten“ und klicken auf „OK“.

Die Meldung „Datenbank cdaSql wurde nach cdaSqlBackup kopiert“ bestätigt dass die Tabelle erfolgreich umkopiert wurde. Das Backup ist nun abgeschlossen!

Import der XML-­‐Dokumente

Metadaten in die Import-­‐Datenbank übertragen

Da sich die Metadaten nicht in den Importierten XML-­‐Dokumenten befinden müssen diese aus der Datenbank „cdaSqlAdmin“ übertragen werden.

Im Menü auf der linken Seite die Tabelle „cdaSqlAdmin“ auswählen. 18

Nun gelangen wir in den Datenbankbereich hier werden sämtliche Tabellen und Strukturen dargestellt.

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlAdmin“ befindet!

Im Datenbank-­‐Menü muss nun die Tabelle „Metadata“ selektiert werden.

Im Datenbankbereich oben rechts klicken wir auf Operationen um hier die Metadata-­Tabelle in cdaSqlImport zu kopieren.

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlAdmin -­‐> Tabelle Metadata“ befindet! 19

In der Box „Kopiere Tabelle nach“ muss die Datenbank „cdaSqlImport“ ausgewählt und im Tabellennamen „Metadata“ eingetragen werden. Weiterhin muss die Auswahl auf „Nur Daten“ stehen.

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man wirklich die Datenbank „cdaSqlImport“ gewählt und der Name „Metadata“ eingetragen wurde!

Mit klick auf „OK“ werden die Daten übertragen. Die Nachricht „Tabelle cdaSqlAdmin.Metadata wurde nach cdaSqlImport.Metadata kopiert“ bestätigt den korrekten Ablauf.

Öffnen der Java Applikation

Die Applikation muss aufgrund der anwachsenden XML-­‐Knoten zunächst eine große Menge an Daten in den Speicher vorladen. Aus diesem Grund darf die Software nicht einfach mit einem Doppelklick, sondern mit Aufruf aus der Kommandozeile gestartet werden. Bei diesem Befehl werden dem Programm noch Parameter übergeben die der Software mehr Speicherplatz reservieren.

Zunächst muss das Terminal auf dem lokalen Rechner ausgeführt werden. Mit klick auf den „Windows Start Button“ und anschließend auf „Ausführen“ öffnet sich ein kleines Suchfenster. 20

In dem Ausführen-­‐Fenster tragen wird in der Zeile Öffnen den Befehl „cmd“ ein und klicken auf „OK“.

In der geöffneten Konsole müssen wir nun in den Dateipfad wechseln in dem sich die zuvor erstellte JAR-­‐Datei befindet. Der Befehl „cd <Pfad>“ wechselt in den nächsten Pfad, „cd ..“ geht ein Verzeichnis zurück.

TIPP: Mit einem Klick auf Tab am Keyboard vervollständigt sich das Verzeichnis, ein Doppelklick auf Tab zeigt die möglichen Verzeichnisse an. 21

Mit dem Befehl „dir“ wird der Inhalt des derzeitigen Verzeichnisses angezeigt.

Wenn man sich im richtigen Verzeichnis mit der erstellten JAR-­‐Datei befindet muss zum Ausführen der CDA-­‐XML Applikation der Befehl „java –Xms512m –Xmx512 –jar cda.jar“ eingegeben werden.

ACHTUNG: Je nach dem wie man die JAR-­‐Datei benannt hat kann der letzte begriff cda.jar abweichen.

Nun sollte sich die CDA-­‐Applikation öffnen. Ist dies nicht der Fall muss überprüft werden ob auf dem Rechner Java installiert wurde. 22

XML-­‐Dokumente einlesen

Nun kann man mit dem einlesen der XML-­‐Dateien beginnen. Die ersten Dokumente die importiert werden müssen sind zwingend die Datenübersichtsdaten. Diese sind in den neuen Export meist auf zwei Teile aufgeteilt. Diese müssen sukzessive eingelesen werden.

Für den Import der Datenübersicht muss in der Software die Auswahl auf „Identification-­‐Report“ stehen. Danach wählt man über den Button „Select Xml-­‐File“ den richtigen XML-­‐Report aus.

ACHTUNG: Bitte vor dem öffnen nochmals überprüfen ob zuerst Teil 1 ausgewählt wurde. 23

Nach einer kurzen Zeit sollte in der geöffneten Konsole nun das Logging beginnen. Dies zeigt an dass die XML-­‐Daten importiert werden.

Bei Abschluss des Imports wird das Log-­‐File in der Software angezeigt. Die nächsten Dokumente können nun ausgewählt und importiert werden.

Um sicher zu sein ob der Import-­‐Vorgang wirklich abgeschlossen ist kann man nochmals die letzten Zeilen aus dem Log und der Software vergleichen. 24

Für den Import der Restaurierungsdokumente muss in der Software die Auswahl auf „Conservation-­‐Report“ stehen. Danach wählt man über den Button „Select Xml-­‐File“ den richtigen XML-­‐Report aus.

ACHTUNG: Bitte vor dem öffnen nochmals überprüfen ob zuerst Teil 1 ausgewählt wurde.

Für den Import der Literaturdokumente muss in der Software die Auswahl auf „Literature-­‐Report“ stehen. Danach wählt man über den Button „Select Xml-­‐File“ den richtigen XML-­‐Report aus. 25

Für den Import der Archivalien muss in der Software die Auswahl auf „Transcription-­Report“ stehen. Danach wählt man über den Button „Select Xml-­‐File“ den richtigen XML-­‐Report aus.

Im letzten Schritt der CDA-­‐Applikation müssen die UID-­‐Nummern der Metadaten auf den neuen Import angepasst werden.

Über „File“ wird der Menüpunkt „UIDConvert“ ausgewählt. Wenn im Logging-­‐Bereich die Konvertierung nicht mehr läuft ist der Vorgang abgeschlossen. 26

Import Thesaurus Dokumente

Für den Import der Thesaurus-­‐Daten muss mit einem FTP-­‐Client auf den Webserver zugegriffen werden.

Sollte sich auf dem lokalen Rechner keine FTP-­‐Software befinden kann man sich beispielsweise die freie Software von Filezilla herunter laden und installieren.

In Filezilla öffnet man mit klick auf den linken Button den „Servermanager“.

Im „Servermanager“ muss zunächst mit klick auf „Neuer Server“ ein Zugang erstellt werden -­‐ dieser kann je nach Wunsch benannt werden. Im Allgemeinen Bereich auf der linken Seite sind nun folgende Eintragungen zu tätigen:

• Server: www.lucascranach.org

• Protokoll: FTP – File Transfer Protocol 27

• Verschlüsselung: Unverschlüsseltes FTP verwenden

• Verbindungsart: Normal

• Für Benutzer und Passwort sollte die eigene Authentifizierung ausgewählt werden.

Mit klick auf Verbinden wird nun eine Verbindung zum Webserver hergestellt!

Nach der erfolgreichen Verbindung zum Server befindet man sich zunächst im eigenen „Home-­‐Verzeichnis“.

Um in den Bereich des Webservers zu wechseln und direkt in den Zielordner des Thesaurus-­‐Dokuments zu gelangen muss zunächst in der Zeile „Server:“ „/srv/www/elements/xml“ eingegeben und mit Return bestätigt werden.

Nun muss auf der linken Seite in das Verzeichnis gewechselt werden in dem sich das Thesaurus-­‐Dokument befindet. 28

Um die XML-­‐Datei nun auf den Webserver zu laden muss diese doppelt geklickt werden.

Der Menüpunkt unten zeigt an ob die Übertragung erfolgreich war.

Zuerst muss die original Thesaurus-­‐Datei umbenannt werden, somit wird diese nicht überschrieben. Für diesen Vorgang wählen wir die Datei „ThesXMLExport.xml“ mit einem rechtsklick aus. Im Menü gehen wir auf Umbenennen.

Der Dateiname wird mit einem aktuellen Datum versehen z.B. „ThesXMLExport_26-­‐04-­2014.xml“ (Bitte in der Benennung keine Punkte oder Umlaute verwenden). 29

Im nächsten Schritt wird die neu auf den Webserver hochgeladene XML-­‐Datei mit einem rechtsklick ausgewählt und die Dateiberechtigungen angepasst.

Mit klick auf „Dateiberechtigungen“ öffnet sich ein Fenster – hier muss unter „Numerischer Wert:“ der Wert „775“ eingegeben und mit klick auf „OK“ bestätigt werden. 30

Abschließend muss die neu auf den Webserver geladene XML-­‐Datei mit einem rechtsklick selektiert werden.

Die ausgewählte Datei wird in „ThesXMLExport.xml“ umbenannt.

Datenbank cdaSqlImport in cdaSql wandeln

Der letzte Schritt ist nun die Datenbank „cdaSqlImport“ in „cdaSql“ umzubenennen und somit das Update livezuschalten.

Zunächst muss man sich nochmals in die administrative Datenbank-­‐Oberfläche des Cranach-­‐Projekts einloggen http://www.lucascranach.org/phpmyadmin.

Nun wechseln wir im Menü auf der linken Seite in die Tabelle „cdaSql“.

Zuerst müssen wir die Live Datenbank „cdaSql“ umkopieren:

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSql“ befindet! 31

Im Datenbankbereich oben rechts klicken wir auf Operationen um hier die Datenbank cdaSql in cdaSqlTmp umzubenennen.

Nach dem die Umbenennung erfolgreich abgeschlossen wurde, wählen wir auf der linken Seite die Datenbank „cdaSqlImport“ an.

Wir gelangen in den Datenbankbereich hier werden sämtliche Tabellen und Strukturen dargestellt.

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlImport“ befindet!

Im Datenbankbereich oben rechts klicken wir auf Operationen um hier die cdaSqlImport zu kopieren.

Im Bereich „Datenbank kopieren nach:“ geben wir den Namen „cdaSql“ ein, wählen „Struktur und Daten“ und klicken auf „OK“. 32

Die Meldung „Datenbank cdaSqlImport wurde nach cdaSql kopiert“ bestätigt dass die Tabelle erfolgreich umkopiert wurde.

Abschließend sollte man die temporäre Datenbank „cdaSqlTmp“ löschen.

Hierfür auf der linken Seite die Datenbank „cdaSqlTmp“ auswählen.

ACHTUNG: Bitte zuerst nochmals Kontrollieren ob man sich wirklich im Datenbankbereich „cdaSqlTmp“ befindet!

Als nächstes klicken wir oben rechts auf löschen und bestätigen die Sicherheitsabfrage mit ok.

Der Importvorgang ist nun abgeschlossen!