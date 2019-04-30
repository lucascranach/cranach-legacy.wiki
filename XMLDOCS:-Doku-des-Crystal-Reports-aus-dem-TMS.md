## Höchste Ebene:
![hoechste-ebene](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/h_ebene.png "hoechste-ebene")

## Group Level 1 Ebene:
![Group Level 1](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/g_lv1.png)

> Die Anzahl der „Details Level 2“ variiert.
Achtung: Details wurden ausgegliedert!

## Group Header Ebene:
![Group Header Ebene](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/g_header.png)

> Die Anzahl der „Sektionsnummern“ ist immer 35.

## Auflistung der Sektionen:
### Section 0:
Leer / nicht benötigt

### Section 1:
![Section 1](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s1.png)

Der Inhalt der Sektion ist umschlossen mit einem weiteren Tag „Subreport1“. Darin 
befinden sich Report"Header und Footer die für unsere Anwendung unwichtig sind. 
Außerdem enthält die Sektion zwei Gruppen mit Inhalt unterteilt in Deutsch (Gruppe 1) 
und Englisch (Gruppe 2).

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s1_1.png)

In den jeweiligen Gruppen sind mehrere Details aufgelistet, welche Zuordnungen 
weiterer Künstler die mit dem Kunstwerk in Verbindung gebracht werden beinhalten.

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s1_2.png)

Details 1, 2, 3 und weitere:

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s1_3.png)

Im ersten Detail Tag befinden sich bis zu 4 weitere Sektionen. Sektion 0, 1, 2 und 5 sind 
immer vorhanden, weitere sind optional.
* „SectionNumber=0“: **Anzeige Reihenfolge**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[0].Field.Value)_
* „SectionNumber=1“: **Funktion**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[1].Field.Value)_
* „SectionNumber=2“: **Künstler Name**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[2].Field.Value)_
* „SectionNumber=3“: **Prefix**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[3].Field.Value)_
* „SectionNumber=4“: **Suffix**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[4].Field.Value)_

***

> Achtung! NUR falls Person Unbekannt ist werden die Felder 5, 6, 7 und 8 eingebunden und 
überschreiben die vorhergehenden!

* „SectionNumber=5“: **Anzeige Reihenfolge**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[5].Field.Value)_
* „SectionNumber=6“: **Funktion**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[6].Field.Value)_
* „SectionNumber=7“: **Prefix**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[7].Field.Value)_
* „SectionNumber=8“: **Suffix**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[8].Field.Value)_

***

* „SectionNumber=9“: **Nametype**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[9].Field.Value)_
* „SectionNumber=10“: **Anderer Name**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[10].Field.Value)_
* „SectionNumber=11“: **Remarks**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[11].Field.Value)_
* „SectionNumber=12“: **Display Date**
_(Pfad:rootElement.Group[0].GroupHeader.Section[1].Subreport.Group[0].Details[x].Section[12].Field.Value)_

### Section 2:
![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s2.png)

Der Inhalt der Sektion ist umschlossen mit einem weiteren Tag „Subreport6“

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s2_1.png)

Im Subreport"Verzeichnis befinden sich Unterbäume mit dem Tag „Details Level=1“ 
welche entweder eine oder zwei weitere Untersektionen beinhalten.

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s2_2.png)

* „SectionNumber=0“: **Anzeige Reihenfolge**
_(Pfad:rootElement.Group[0].GroupHeader.Section[2].Subreport.Details[x].Section[0].Field.Value)_
* „SectionNumber=1“: **Titeltyp**
_(Pfad:rootElement.Group[0].GroupHeader.Section[2].Subreport.Details[x].Section[1].Field.Value)_
* „SectionNumber=2“: **Sprache**
_(Pfad:rootElement.Group[0].GroupHeader.Section[2].Subreport.Details[x].Section[2].Field.Value)_
* „SectionNumber=3“: **Titel**
_(Pfad:rootElement.Group[0].GroupHeader.Section[2].Subreport.Details[x].Section[3].Field.Value)_
* „SectionNumber=4“: **Remarks**
_(Pfad:rootElement.Group[0].GroupHeader.Section[2].Subreport.Details[x].Section[4].Field.Value)_

#### **Allgemeines Bild eines Default1Aufbaus der obersten Sektionsebene:**

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/sX.png)

### Section 3: _(Default Aufbau)_

* „Inhalt “: **Klassifizierung**
_(Pfad:rootElement.Group[0].GroupHeader.Section[3].Field.Value)_

### Section 4: _(Default Aufbau)_

* „Inhalt “: **Objektbezeichnung**
_(Pfad:rootElement.Group[0].GroupHeader.Section[4].Field.Value)_

### Section 5: _(Default Aufbau)_

* „Inhalt “: **Inventarnummer (Object Number)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[5].Field.Value)_

### Section 6: _(Default Aufbau)_

* „Inhalt “: **ObjectID (not used!)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[6].Field.Value)_

### Section 7: _(Default Aufbau)_

* „Inhalt “: **Maße**
_(Pfad:rootElement.Group[0].GroupHeader.Section[7].Field.Value)_

> Achtung! Deutsch Englisch mit # im Feld getrennt!!

### Section 8: _(Default Aufbau)_

* „Inhalt “: **Datierung**
_(Pfad:rootElement.Group[0].GroupHeader.Section[8].Field.Value)_

> Achtung! Deutsch Englisch mit # im Feld getrennt!!

### Section 9: _(Default Aufbau)_

* „Inhalt “: **Anfangsdatum**
_(Pfad:rootElement.Group[0].GroupHeader.Section[9].Field.FormattedValue )_

> Achtung! FormattedValue Tag verwenden wegen Nachkommastellen!

### Section 10: _(Default Aufbau)_

* „Inhalt “: **Enddatum**
_(Pfad:rootElement.Group[0].GroupHeader.Section[10].Field.FormattedValue)_

> Achtung! FormattedValue Tag verwenden wegen Nachkommastellen!

### Section 11: _(Default Aufbau)_

* „Inhalt “: **Datierung (Bemerkung)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[11].Field.Value)_

### Section 12:
„Inhalt “: Historische Daten

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s12.png)

Der Inhalt der Sektion ist umschlossen mit einem weiteren Tag „Subreport9“.
Im Subreport"Verzeichnis befinden sich Unterbäume mit dem Tag „Details Level=1“ 
welche fünf weitere Untersektionen beinhalten.

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s12_1.png)

* „SectionNumber=0“: **Event Type**
_(Pfad:rootElement.Group[0].GroupHeader.Section[12].Subreport.Details[x].Section[0].Field.Value)_
* „SectionNumber=1“: **Datum**
_(Pfad:rootElement.Group[0].GroupHeader.Section[12].Subreport.Details[x].Section[1].Field.Value)_
* „SectionNumber=2“: **Anfangsdatum**
_(Pfad:rootElement.Group[0].GroupHeader.Section[12].Subreport.Details[x].Section[2].Field.Value)_
* „SectionNumber=3“: **Enddatum**
_(Pfad:rootElement.Group[0].GroupHeader.Section[12].Subreport.Details[x].Section[3].Field.Value)_
* „SectionNumber=4“: **Remarks**
_(Pfad:rootElement.Group[0].GroupHeader.Section[12].Subreport.Details[x].Section[4].Field.Value)_

### Section 13: _(Default Aufbau)_

* „Inhalt “: **Beschreibung**
_(Pfad:rootElement.Group[0].GroupHeader.Section[13].Field.Value)_

### Section 14: _(Default Aufbau)_

* „Inhalt “: **Beschreibung (engl.)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[14].Field.Value)_

### Section 15: _(Default Aufbau)_

* „Inhalt “: **Provenienz**
_(Pfad:rootElement.Group[0].GroupHeader.Section[15].Field.Value)_

### Section 16: _(Default Aufbau)_

* „Inhalt “: **Provenienz (engl.)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[16].Field.Value)_

### Section 17: _(Default Aufbau)_

* „Inhalt “: **Material/Technik**
_(Pfad:rootElement.Group[0].GroupHeader.Section[17].Field.Value)_

### Section 18: _(Default Aufbau)_

* „Inhalt “: **Material/Technik (engl.)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[18].Field.Value)_

### Section 19: _(Default Aufbau)_

* „Inhalt “: **Datierung / Künstlersignatur / Unterzeichner**
_(Pfad:rootElement.Group[0].GroupHeader.Section[19].Field.Value)_

### Section 20: _(Default Aufbau)_

* „Inhalt “: **Datierung / Künstlersignatur / Unterzeichner (engl.)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[20].Field.Value)_

### Section 21: _(Default Aufbau)_

* „Inhalt “: **Beschriftung**
_(Pfad:rootElement.Group[0].GroupHeader.Section[21].Field.Value)_

### Section 22: _(Default Aufbau)_

* „Inhalt “: **Beschriftung (engl.)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[22].Field.Value)_

### Section 23: _(Default Aufbau)_

* „Inhalt “: **Stempel / Zeichen**
_(Pfad:rootElement.Group[0].GroupHeader.Section[23].Field.Value)_

### Section 24: _(Default Aufbau)_

* „Inhalt “: **Stempel / Zeichen (engl.)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[24].Field.Value)_

### Section 25: _(Default Aufbau)_

* „Inhalt “: **Verwandte Arbeiten**
_(Pfad:rootElement.Group[0].GroupHeader.Section[25].Field.Value)_

### Section 26: _(Default Aufbau)_

* „Inhalt “: **Verwandte Arbeiten (engl.)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[26].Field.Value)_

### Section 27: _(Default Aufbau)_

* „Inhalt “: **Ausstellungsgeschichte**
_(Pfad:rootElement.Group[0].GroupHeader.Section[27].Field.Value)_

### Section 28: _(Default Aufbau)_

* „Inhalt “: **Ausstellungsgeschichte (engl.)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[28].Field.Value)_

### Section 29: _(Default Aufbau)_

* „Inhalt “: **Literatur / Quellen**
_(Pfad:rootElement.Group[0].GroupHeader.Section[29].Field.Value)_

### Section 30: _(Default Aufbau)_

* „Inhalt “: **Linked! Verbindung mit anderen Objekten**
_(Pfad:rootElement.Group[0].GroupHeader.Section[30].Field.Value)_

> Derzeitig noch nicht richtig Dargestellt! 

### Section 31: _(Default Aufbau)_

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s31.png)

Der Inhalt der Sektion ist umschlossen mit einem weiteren Tag „Subreport8“. Im Subreport "Verzeichnis befinden sich Bäume mit dem Tag „Details“. Diese unterteilen den Inhalt in Deutsch und Englisch.  

Die Details sind nochmals in mehrere Sektionen unterteilt:

* „SectionNumber=0“: **Beschreibung / Interpretation / Kommentare**
_(Pfad:rootElement.Group[0].GroupHeader.Section[31].Subreport.Details[0].Section[0].Text.TextValue)_
* „SectionNumber=1“: **Texteintrag**
_(Pfad:rootElement.Group[0].GroupHeader.Section[31].Subreport.Details[0].Section[1].Field.Value)_
* „SectionNumber=2“: **Unbekannt (!)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[31].Subreport.Details[0].Section[2].Text.TextValue)_
* „SectionNumber=3“: **Autor / Datum**
_(Pfad:rootElement.Group[0].GroupHeader.Section[31].Subreport.Details[0].Section[3].Field.Value)_
* „SectionNumber=4“: **Unbekannt (!)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[31].Subreport.Details[0].Section[4].Field.Value)_

### Section 32:

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s32.png)

Der Inhalt der Sektion ist umschlossen mit einem weiteren Tag „Subreport10“. Im 
Subreport "Verzeichnis befinden sich Bäume mit dem Tag „Details“. 

In Details ist in einer Sektion aufgeführt:

* „SectionNumber=0“: **Literatur**
_(Pfad:rootElement.Group[0].GroupHeader.Section[32].Subreport.Details[0].Section[1].Text.TextValue)_

### Section 33:

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s33.png)

Der Inhalt der Sektion ist umschlossen mit einem weiteren Tag „Subreport2“. Im 
Subreport-Verzeichnis befindet sich ein Baum mit dem Tag „Details“. 
Dieser wieder rum ist unterteilt in zwei Sektionen.

* „SectionNumber=0“: **Standort Beschreibung (unnötig!)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[33].Subreport.Details[0].Section[0].Text.TextValue)_
* „SectionNumber=1“: **Schlagwort oder Standort Cranach Objekt (!)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[33].Subreport.Details[0].Section[1].Field.Value)_

> Diese Sektion muss nochmals besprochen werden!

### Section 34:

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/s34.png)

Der Inhalt der Sektion ist umschlossen mit einem weiteren Tag „Unterbericht1“. Im 
Subreport"Verzeichnis befinden sich weitere Bäume mit dem Tag „Details“. Diese wieder 
rum sind unterteilt in 3 Sektionen.

* „SectionNumber=0“: **Anzeige Reihenfolge**
_(Pfad:rootElement.Group[0].GroupHeader.Section[34].Subreport.Details[0].Section[0].Text.TextValue)_
* „SectionNumber=1“: **Rolle (Besitzer/ Repository, Eigentümer / Owner)**
_(Pfad:rootElement.Group[0].GroupHeader.Section[34].Subreport.Details[0].Section[1].Field.Value)_
* „SectionNumber=2“: **Name**
_(Pfad:rootElement.Group[0].GroupHeader.Section[34].Subreport.Details[0].Section[2].Text.TextValue)_

### Section 35:

KlimaY, AusstellungsY und Transporthinweise: special handling, packing and 
display requirements 

> Muss noch abgeklärt werden!

***

**ACHTUNG! FOLGENDER CONDITION- UND CONSERVATION-REPORT FINDET JETZT IN EINER ABGEKAPSELTEN XML-DATEI STATT!**

## Condition Report: 

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/condition_report.png)

Die Struktur ist umschlossen von einer Sektion, eines Subreports und eines weiteren 
Details"Tag. In dem inneren Details"Baum liegen die zu verwendenden Werte in 
weiteren Untersektionen.

* „SectionNumber=0“: **Typus (z.B. Condition Report / Zustandsprotokoll [!]**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[0].Section[0].Field.Value)_
* „SectionNumber=2“: **Report**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[0].Section[1].Field.Value)_
* „SectionNumber=5“: **Bearbeitung**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[0].Section[2].Field.Value)_
* „SectionNumber=6“: **Autor**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[0].Section[3].Text.TextValue)_
* „SectionNumber=7“: **leer [!]**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[0].Section[4].Field.Value)_
* „SectionNumber=8“: **Korrekturleser [?]**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[0].Section[5].Field.Value)_

### Conservation Report

![](https://github.com/th-koeln/cranach/blob/master/_stuff/XML_DOCS_IMG/conservation_report.png)

Auch hier ist die Struktur umschlossen von einer Sektion, **eines** Subreports und eines
oder **mehrerer** Details. In den inneren Details"Bäumen liegen die zu verwendenden 
Werte in weiteren Untersektionen.

* „SectionNumber=0“: **Typus (z.B. Conservation Report /Restaurierungsdokumentation [!])**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[x].Section[0].Field.Value)_
* „SectionNumber=3“: **Maßnahmen**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[x].Section[1].Field.Value)_
* „SectionNumber=5“: **Bearbeitung**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[x].Section[2].Field.Value)_
* „SectionNumber=6“: **Autor**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[x].Section[3].Text.TextValue)_
* „SectionNumber=7“: **leer [!]**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[x].Section[4].Field.Value)_
* „SectionNumber=8“: **Korrekturleser [?]**
_(Pfad:rootElement.Group[0].Details[x].Section.Subreport.Details[x].Section[5].Field.Value)_


