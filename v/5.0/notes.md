# Release Notes

## Allgemeines

Die Version 5.0 ist eine Major Version und nicht rückwärts kompatibel mit einer 4.x.

Man kann also mit einer migrierten Datenbank nicht mehr auf eine ältere Version von JVerein zurück. Es empfiehlt sich ein Backup der Datenbank vor dem Update anzulegen. Mit diesem kann auch wieder eine ältere Version benutzt werden.

Gründe für die Inkompatibilität:
* Für die Belegverwaltung musste die Datenbank Struktur geändert werden
* Löschung des Supports für Kursteilnehmer
* Umwandlung der Datenbank Attribute für Beträge von Double nach Decimal. Dies erlaubt eine exakte Speicherung von Beträgen ohne die Rundungsprobleme die mit der Format bedingten Umwandlung von Beträgen in das Fließkomma Format entstehen
* Unterstützung der neueren H2DB Version


## The Big Ones

### Support für Kursteilnehmer entfernt !!!

* Das Feature Kursteilnehmer ist veraltet und wurde aus dem Code entfernt
* Werden Kursteilnehmer als Nicht-Mitglieder weiter benötigt, müssen sie in der 4.3 in Nicht-Mitglieder umgewandelt werden
* Sollten Listen der Daten benötigt werden, so müssen sie noch mit der 4.3 generiert werden

### Unterstützung einer aktuellen H2DB version

Da die alte Version der H2 Datenbank fehlerhaft war und immer wieder zu Problemen führte, wird jetzt die Migration zu einer aktuellen Version der Datenbank unterstützt.

Die Datenbank Version wird von Jameica bereitgestellt. Sie ist dort in einer Version höher als 2.12 enthalten, also ab der 2.13.0-nightly.

Die Option einer Migration wird beim Start von JVerein als Message Box angezeigt, falls eine entsprechende Jameica Version installiert ist. Über einen Button lässt sich die Migration starten. Es wird dabei eine neue Datenbank mit neuem Namen erzeugt. Die alte Datenbank bleibt unverändert.

### Datenbank Verschlüsselung

Eine migrierte H2DB Datenbank wird automatisch verschlüsselt. Das Passwort ist nicht mehr standardmäßig "jverein" sondern wird individuell beim anlegen der Datenbank generiert. Das Passwort wird im Über Dialog von JVerein angezeigt.


### Lokale Dokumentspeicherung

Neben der Speicherung von Dokumenten über Jameica Messaging (bisherige Methode) kann in den Einstellungen diese Option abgewählt werden. Dann erfolgt die Speicherung der Dokumente lokal.

Unter Administration->Einstellungen->Belege können die Wurzelverzeichnisse für die Dokumentspeicherung gesetzt werden. Diese können geändert werden wenn die Dokumente verschoben werden bzw. auf einen anderen Benutzer übertragen werden. Die Verzeichnisse stehen nicht in der Datenbank sondern sind lokal gespeichert.

Unter Administration->Einstellungen->Vorlagen lassen sich die relativen Pfade für die Belege mit Variablen definieren. Ein Beleg wird unter dem  Wurzelverzeichnis und dem relativen Pfad zusammengesetzt.


### Belegverwaltung

 Alle hinterlegten Belege werden in einem neuen View (Buchführung->Belege) angezeigt. Hier gibt es auch eine Filter Möglichkeit.
 
Belege (Dokumente) lassen sich bei den Konten, Buchungen und Mitgliedern erstellen, aber auch direkt aus der Anzeige der Liste. Erstellte Belege lassen sich auch nachträglich einem Konto, einer Buchung bzw. einem Mitglied zuordnen. Es ist z.B. auch möglich, einen Beleg mehreren Buchungen zuzuordnen. Ein Beleg kann auch von Konten, Mitgliedern und Buchungen entfernt werden ohne ihn zu löschen.

Über die Kontextmenüs von Konten, Buchungen und Mitglieder lassen sich bestehende Beleg zuordnen.

Über einen Menüpunkt Eintrag lassen sich die Belege auf Konsistenz prüfen.

Datenbank bereinigen löscht auch Belege.

## Kleinere Korrekturen, Erweiterungen oder Modifikationen

### Weitere PDF Export Optionen

Im Export Dialog für PDF Reports gibt es einen neuen Reiter "Optionen". Er wird nur angezeigt wenn auch eine Option für den Report vorhanden ist.

Dieser bietet folgende Schalter:
* Filterparameter ausgeben: Für Reports die gefilterte Tabellen ausgeben, kann ausgewählt werden ob am Ende des Reports eine Tabelle mit den aktiven Filtern ausgegeben wird. Die Tabelle wird nur gezeichnet wenn auch mindesten ein Filter aktiv ist
* Zeige Kontonummer in Buchungsliste: Diese Option wird bei, Buchungsexport "PDF Einzelbuchungen" angeboten
* Wirtschaftsplan Ist-Beträge von laufendem Zeitraum ausgeben: Diese Option wird beim PDF Export der Wirtschaftspläne angeboten

### Gesperrt Spalte

Bei Tabellen gibt es eine neue Spalte "Gesperrt" bzw. "Abgeschlossen". Sie ist standardmäßig ausgeblendet. Sie zeigt ein Schlosssymbol wenn der Eintrag nicht gelöscht werden kann. 

### Weitere Variablen bei Zusatzbeträgen

Bei den Buchungstext Variablen von Zusatzbeträgen werden weitere Variablen unterstützt.
* Abrechnungslauf Variablen
* Variablen aus Feldern des Zusatzbetrags wie z.B. die Fälligkeit des Zusatzbetrags

### Buchungsreport als Beleg

Der Buchungsreport lässt sich bei aktivierter Dokumentenspeicherung direkt als Buchungsdokument hinterlegen.

Auch kann die Belegnummer direkt im Formular als Variable eingefügt werden.

### Mitgliederimport mit Verweisen

Beim Import von Mitgliedern lassen lassen sich jetzt Verweise auf Vollzahler im Familienverband und auf abweichende Zahler direkt importieren.

Folgendes wurde geändert:
* Das Attribut zahlerid wurde in voll_zahlerid umbenannt (Es ist der Verweis auf den Vollzahler im Familienverband)
* Das Attribut alternativer_zahlerid wurde in abweichende_zahlerid umbenannt
* Das Attribut externeZahlerId welches in 4.3 eingeführt wurde, wurde wieder entfernt
* voll_zahlerid und abweichende_zahlerid referenzieren immer die Id eines Mitglieds oder Nicht-Mitglieds. Bei bereits in JVerein vorhandenen Mitgliedern oder Nicht-Mitgliedern ist es eine positive Zahl wie in der Spalte Mitgliedsnummer angezeigt. Soll auf ein Mitglied verwiesen werden welches erst in der Importdatei erzeugt wird, dann werden negative Zahlen verwendet. Diese Id muss beim referenzierten Eintrag in der Spalte "id" eingefügt werden
* Die Reihenfolge der Einträge in der Importdatei ist egal

### Splitbuchungen

Beim öffnen einer Splitbuchung wir nur noch bei der Hauptbuchung oder Gegenbuchung der Splitbuchung Dialog geöffnet. Bei den Spliteinträgen wird der reguläre Buchung Dialog geöffnet. So können Änderungen direkt vorgenommen werden. Beim Speichern wird auf Konsistenz der Splitbuchung geprüft. So kann z.B. nicht der Betrag geändert werden, weil dann die Summe der Beträge der Spliteinträge nicht mehr mit der Hauptbuchung übereinstimmen würde.

Über einen neuen Button "Splitbuchung anzeigen" kann aus der Anzeige einer Splitbuchung in den Dialog der Splitbuchung gesprungen werden.

Einer Hauptbuchung und Gegenbuchung lassen sich keine Belege zuordnen. Dies ist nur bei den Spliteinträgen möglich. Wird eine Buchung mit zugeordneten Belegen gesplittet, werden die Belege automatisch auf die Spliteinträge überführt. Beim auflösen eine Splitbuchung werden die Belege der Spliteinträge auf die resultierende Buchung übertragen.

## Sonstiges

* Bei Rechnungsformularen sind in den Variablen jetzt auch die Attribute des Zahlers verfügbar
* Im Filterbereich der Zusatzbeträge sind weite Filter Optionen bereitgestellt
* Mitgliedskonto Tab bei den Mitgliedern und Nicht-Mitgliedern in Sollbuchung umbenannt
* Zahlung Tab bei den Mitgliedern wurde umstrukturiert um Missverständnisse zu vermeiden
* Eigener Defaultwert für den Zahlungsweg von Nicht-Mitgliedern unter Einstellungen->Abrechnung
* Im Rechnung View gibt es einen neuen Button um die Rechnung anzuzeigen
* Bei den Listenanzeigen wurden neue Spalten optional hinzugefügt, wenn das entsprechende Objekt diese Attribute hatte, aber bisher nicht als Spalte angeboten wurden
* Die MandatId wird auf gültige Zeichen überprüft (es können nur gültige Zeichen eingegeben werden)
* Überweisungen werden jetzt als bankseitige Sammelüberweisung mit Ausführungsdatum übergeben
* Der Betrag von Zusatzbeträgen lässt sich über das Kontextmenü ändern
* Im Filterbereich des Abrechnungslauf sind weitere Filter Optionen verfügbar
* In Rechnungen wird auch das Fälligkeitsdatum gespeichert und ist als Variable verfügbar
* Die Icons im Menü der Buchung wurden angepasst
* Lesefelder können als Spalten in der Mitgliederliste angezeigt werden
* Der Sollbuchung Neu Dialog erlaubt die Auswahl ob der abweichende Zahler als Zahler eingetragen werden soll ob ob es das Mitglied selbst sein soll

