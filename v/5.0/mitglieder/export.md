# Mitglieder Export

## Allgemein

Über den Export Button in der Liste der Mitglieder bzw. Nicht-Mitglieder können Reports generiert und Belege exportiert werden.

### Exports für Mitglieder und Nicht-Mitglieder

#### Adressbuch CSV

Es wird eine Liste der Mitglieder generiert mit folgenden Spalten:

* Name
* Vorname
* Strasse
* PLZ
* Ort
* Staat
* Anzeigename
* Email
* TelefonPrivat
* TelefonMobil

Es werden die Mitglieder bzw. Nicht-Mitglieder aufgeführt die aktuell in der Tabelle angezeigt werden.

#### Adressliste PDF

Es wird eine Liste der Mitglieder generiert mit folgenden Spalten:

* Name
* Adresse
* Telefon
* Email

Es werden die Mitglieder bzw. Nicht-Mitglieder aufgeführt die aktuell in der Tabelle angezeigt werden. Im PDF Report kann die Liste der aktiven Filter Felder ausgegeben werden.

#### Beleg Export

Es werden alle Belege in ein Verzeichnis exportiert welche den Mitgliedern bzw. Nicht-Mitgliedern in der Tabelle zugeordnet sind. Ist ein Beleg mehreren Mitgliedern bzw. Nicht-Mitgliedern zugeordnet, wird er nur einmal ausgegeben.

#### Mitgliederliste CSV

Es wird eine Liste mit allen Mitglied bzw.  Nicht-Mitglied Attributen ausgegeben.

Es werden die Mitglieder bzw. Nicht-Mitglieder aufgeführt die aktuell in der Tabelle angezeigt werden.

#### Mitgliederliste PDF

Es wird eine Liste der Mitglieder generiert mit folgenden Spalten:

* Name
* Anschrift / Kommunikation
* Geburtsdatum
* Eintritt / Austritt / Kündigung
* Beitragsgruppe / Eigenschaften

Es werden die Mitglieder bzw. Nicht-Mitglieder aufgeführt die aktuell in der Tabelle angezeigt werden. Im PDF Report kann die Liste der aktiven Filter Felder ausgegeben werden.

### Exports nur für Mitglieder

Bei den unten aufgeführten Auswertungen werden immer alle aktiven Mitglieder berücksichtigt unabhängig davon ob in der Tabelle eine Filter aktiv ist.

#### Alterjubilare CSV

Es wird ein Report erzeugt mit allen Mitgliedern die im Auswertungsjahr ein Alter erreicht haben welches unter Administration->Einstellungen->Statistik im Feld Altersjubiläen eingetragen ist. Das Auswertungsjahr wird über einen Dialog abgefragt.

#### Alterjubilare PDF

Es wird ein Report erzeugt, der für jedes Jahr, welches unter Administration->Einstellungen->Statistik im Feld Altersjubiläen, als Alter eingetragen ist, eine Tabelle enthält. Die Tabelle listet Mitglieder auf, die im Auswertungsjahr ein entsprechendes Alter erreicht haben. Das Auswertungsjahr wird über einen Dialog abgefragt.

Für jedes Jubiläen Jahr wird eine Tabelle mit folgenden Spalten generiert:

* Geburtsdatum
* Name, Vorname
* Anschrift
* Kommunikation

#### Jahrgangsstatistik CSV, Jahrgangsstatistik PDF

Es wird ein Report mit folgenden Spalten erzeugt:

* Jahrgang
* Insgesamt: Gesamte Anzahl von Mitgliedern
* Männlich: Gesamte Anzahl von männlichen Mitgliedern 
* Weiblich: Gesamte Anzahl von weiblichen Mitgliedern
* Ohne Angabe: Gesamte Anzahl von Mitgliedern ohne Geschlechtsangabe

In den Zeilen werden aufgelistet:

* Jahre an denen natürliche Personen Geburtstag haben. In den Spalten steht jeweils die Anzahl
* Juristische Personen: In der Spalte Insgesamt steht die Anzahl an juristischen Personen
* Ohne Datum: In den Spalten steht jeweils die Anzahl der Mitglieder ohne Geburtsdatum
* Summe: Summe über alle Mitglieder

Das Auswertungsjahr wird über einen Dialog abgefragt.

#### Mitgliederstatistik PDF

Der Report enthält mehrere Tabellen.

Das Stichtag für die Auswertung wird über einen Dialog abgefragt.

**Altersgruppen Tabelle**

Die Tabelle enthält folgenden Spalten:

* Altersgruppe
* Insgesamt: Gesamte Anzahl von Mitgliedern
* Männlich: Gesamte Anzahl von männlichen Mitgliedern 
* Weiblich: Gesamte Anzahl von weiblichen Mitgliedern
* Ohne Angabe: Gesamte Anzahl von Mitgliedern ohne Geschlechtsangabe

In den Zeilen werden aufgelistet:

* Altersgruppen: In den Spalten steht jeweils die Anzahl Mitglieder in der jeweiligen Altersgruppe
* Ohne Geburtsdatum: In den Spalten steht jeweils die Anzahl der Mitglieder ohne Geburtsdatum
* Insgesamt: Summe über alle Mitglieder

Die Altersgruppen werden unter Administration->Einstellungen->Statistik im Feld Altersgruppen konfiguriert.

**Beitragsgruppen Tabelle**

Die Tabelle enthält folgenden Spalten:

* Beitragsgruppe
* Insgesamt: Gesamte Anzahl von Mitgliedern
* Männlich: Gesamte Anzahl von männlichen Mitgliedern 
* Weiblich: Gesamte Anzahl von weiblichen Mitgliedern
* Ohne Angabe: Gesamte Anzahl von Mitgliedern ohne Geschlechtsangabe

In den Zeilen werden aufgelistet:

* Beitragsgruppen: In den Spalten steht jeweils die Anzahl Mitglieder mit der jeweiligen Beitragsgruppe
* Insgesamt: Summe über alle Mitglieder

**Anmeldungen/Abmeldungen Tabelle**

Die Tabelle enthält folgenden Spalten:

* Text
* Anzahl: 

In den Zeilen werden aufgelistet:

* Anmeldungen: Summe der Eintritte im Geschäftsjahr
* Abmeldungen: Summe der Austritte im Geschäftsjahr

#### Mitgliedschaftsjubilare CSV

Es wird ein Report erzeugt mit allen Mitgliedern die im Auswertungsjahr ein Mitgliedsjubiläum erreicht haben, welches unter Administration->Einstellungen->Statistik im Feld Jubiläen eingetragen ist. Das Auswertungsjahr wird über einen Dialog abgefragt.

#### Mitgliedschaftsjubilare PDF

Es wird ein Report erzeugt, der für jedes Jahr, welches unter Administration->Einstellungen->Statistik im Feld Jubiläen als Mitgliedsjahr eingetragen ist, eine Tabelle enthält. Die Tabelle listet Mitglieder auf, die im Auswertungsjahr entsprechende Anzahl an Jahren Mitglied sind. Das Auswertungsjahr wird über einen Dialog abgefragt.

Für jedes Jubiläen Jahr wird eine Tabelle mit folgenden Spalten generiert:

* Eintrittsdatum
* Name, Vorname
* Anschrift
* Kommunikation

