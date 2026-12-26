# 1. Einführung
### 1.1 Was ist Simple-ISMS?

Simple-ISMS ist eine browserbasierte Anwendung zur Unterstützung der Einführung, Verwaltung und kontinuierlichen Verbesserung der Informationssicherheit in Unternehmen.

Die Anwendung ermöglicht es, wesentliche Elemente eines Informationssicherheitsmanagementsystems zentral zu dokumentieren und zu verwalten.

Sie orientiert sich an grundlegenden Prinzipien des Informationssicherheitsmanagements und unterstützt unter anderem folgende Aufgaben:

Inventarisierung schützenswerter Unternehmenswerte
Identifikation und Bewertung von Informationssicherheitsrisiken
Planung und Überwachung von Sicherheitsmaßnahmen
Verwaltung von Lieferanten
Dokumentation von Sicherheitsvorfällen
Durchführung und Dokumentation von Audits
Verwaltung von Informationssicherheitsrichtlinien
Planung von Schulungen
Festlegung und Überwachung von Sicherheitszielen
Durchführung von Managementbewertungen

Wichtig: Simple-ISMS ist ein unterstützendes Werkzeug und ersetzt weder eine fachliche Bewertung der Informationssicherheit noch eine unabhängige Prüfung oder Zertifizierung.

### 1.2 Starten der Anwendung
Die Datei "isms.html" auf dem Computer speichern.
Die Datei mit einem geeigneten Webbrowser (empfohlen - Google Chrome) öffnen.
Die Anwendung startet automatisch.
Über das Navigationsmenü können die einzelnen Funktionen aufgerufen werden.

Eine Installation auf einem Webserver ist für die lokale Verwendung nicht erforderlich.

### 1.3 Datenspeicherung

Simple-ISMS unterstützt verschiedene Möglichkeiten zur Datenspeicherung.

Speicherung im Browser

Die Anwendung kann Daten lokal im Browser speichern.

Dabei ist zu beachten:

Die Daten sind an den jeweiligen Browser beziehungsweise dessen Browserprofil gebunden.
Sie werden nicht automatisch zwischen verschiedenen Computern synchronisiert.
Das Löschen der Browserdaten kann zum Verlust der gespeicherten Informationen führen.
Speicherung in einem lokalen Ordner

Die Anwendung unterstützt zusätzlich eine ordnerbasierte Speicherung.

Diese Funktion steht laut Anwendung in Microsoft Edge und Google Chrome auf Desktop-Computern zur Verfügung.

Einrichtung:

Den Menüpunkt Einstellungen öffnen.
Zum Bereich Datenspeicherort wechseln.
Einen lokalen Ordner auswählen und den Zugriff erlauben.
Den angezeigten Speicherstatus kontrollieren.

Die Anwendung bietet ausserdem Funktionen zur Archivierung und Wiederherstellung gespeicherter Datenstände.

Datensicherung

Über Einstellungen → Alle Daten exportieren (JSON) kann eine vollständige Datensicherung erstellt werden.

Mit Daten importieren (JSON) lässt sich eine vorhandene Sicherung wiederherstellen.

Achtung: Beim Import werden die aktuellen Daten nach einer Sicherheitsabfrage ersetzt.

### 2. Erste Schritte

Vor der produktiven Nutzung empfiehlt sich eine grundlegende Einrichtung.

Schritt 1: Organisationsdaten erfassen
Einstellungen öffnen.
Den Namen der Organisation eintragen.
Die für das ISMS verantwortliche Person hinterlegen.
Eine Kontakt-E-Mail-Adresse erfassen.
Auf Speichern klicken.

Der Organisationsname wird unter anderem auf der Startseite und in Berichten verwendet.

Schritt 2: Beispieldaten überprüfen

Die Anwendung enthält vorbereitete Beispieldaten.

Diese dienen dazu, die Funktionen kennenzulernen.

Vor der produktiven Nutzung sollten diese Daten überprüft und durch unternehmenseigene Informationen ersetzt werden.

Schritt 3: Datensicherung einrichten

Vor der Erfassung umfangreicher Informationen sollte festgelegt werden, wo die Daten gespeichert und wie sie regelmässig gesichert werden.

# 3. Startseite und Dashboard

Nach dem Öffnen der Anwendung erscheint die Startseite.

Sie dient als zentrale Übersicht über den aktuellen Stand der Informationssicherheit.

### 3.1 Angezeigte Kennzahlen

Das Dashboard zeigt unter anderem:

Kennzahl	Bedeutung
Assets	Anzahl erfasster Unternehmenswerte
Risiken gesamt	Anzahl dokumentierter Risiken
Kritische Risiken	Risiken mit besonders hoher Bewertung
Offene Risiken	Noch nicht abgeschlossene Risiken
Lieferanten	Anzahl erfasster Lieferanten
Offene Massnahmen	Noch nicht abgeschlossene Massnahmen
Überfällige Massnahmen	Massnahmen mit überschrittenem Termin
Geplante Audits	Noch durchzuführende Audits
Offene Sicherheitsvorfälle	Noch nicht abgeschlossene Vorfälle
Überschrittene Meldefristen	Überfällige Meldungen bei Sicherheitsvorfällen

###3.2 Verwendung

Das Dashboard sollte regelmässig aufgerufen werden, um:

Kritische Risiken zu identifizieren.
Überfällige Massnahmen zu erkennen.
Offene Sicherheitsvorfälle zu überprüfen.
Anstehende Aktivitäten zu priorisieren.

Empfehlung: Die Startseite eignet sich besonders für eine regelmässige Besprechung der Informationssicherheit.

# 4. Modul Assets

Navigation: Risiko & Assets → Assets

### 4.1 Zweck

Im Assetmanagement werden schützenswerte Unternehmenswerte dokumentiert.

Dazu gehören beispielsweise:

IT-Systeme
Anwendungen
Daten
Hardware
Dienstleistungen
Gebäude
Personal

### 4.2 Asset erfassen
Den Menüpunkt Assets öffnen.
Auf Asset hinzufügen klicken.
Die Bezeichnung eingeben.
Den Assettyp auswählen.
Eine verantwortliche Person oder Funktion hinterlegen.
Den Schutzbedarf bewerten.
Den Standort und gegebenenfalls eine Notiz erfassen.
Den Eintrag speichern.

### 4.3 Schutzbedarf bewerten

Für jedes Asset werden drei Schutzziele bewertet.

Vertraulichkeit

Wie schwerwiegend wäre es, wenn Unbefugte Zugriff auf die Informationen erhalten?

Integrität

Welche Folgen hätte eine unbemerkte oder unberechtigte Veränderung?

Verfügbarkeit

Welche Auswirkungen hätte ein Ausfall?

Die Anwendung ermittelt daraus einen maximalen Schutzbedarf.

### 4.4 Datenzuordnung

Assets können miteinander verknüpft werden.

Beispielsweise kann eine Kundendatenbank einem Server oder einer Anwendung zugeordnet werden.

Dadurch lassen sich Abhängigkeiten zwischen Unternehmenswerten nachvollziehen.

Empfehlung: Beginne mit den wichtigsten Geschäftsprozessen, Anwendungen und Datenbeständen.

# 5. Modul Risikomanagement

Navigation: Risiko & Assets → Risikomanagement

### 5.1 Zweck

Das Risikomanagement dient dazu, Gefährdungen für die Informationssicherheit zu erkennen, zu bewerten und geeignete Massnahmen festzulegen.

### 5.2 Risiko erfassen
Risikomanagement öffnen.
Auf Risiko hinzufügen klicken.
Eine aussagekräftige Risikobezeichnung erfassen.
Die betroffenen Assets auswählen.
Die Eintrittswahrscheinlichkeit bewerten.
Die möglichen Auswirkungen bewerten.
Einen Risikoeigner festlegen.
Eine Massnahme zur Risikobehandlung beschreiben.
Den Bearbeitungsstatus festlegen.
Speichern.

### 5.3 Risikobewertung

Die Anwendung verwendet eine Bewertungsskala von 1 bis 5.

Der grundlegende Risikowert ergibt sich aus:

Risikowert = Eintrittswahrscheinlichkeit × Auswirkung

Beispiel:

Eintrittswahrscheinlichkeit: 3
Auswirkung: 5
Risikowert: 15

Die Anwendung berücksichtigt bei der Bewertung ausserdem Informationen zum Schutzbedarf der betroffenen Assets.

### 5.4 Risikobehandlung

Folgende Status stehen zur Verfügung:

Offen
In Bearbeitung
Mitigiert
Akzeptiert
5.5 Restrisiko

Nach der Behandlung eines Risikos kann das verbleibende Risiko bewertet werden.

Dafür stehen separate Felder für die Eintrittswahrscheinlichkeit und die Auswirkungen des Restrisikos zur Verfügung.

Empfehlung: Jedes wesentliche Risiko sollte einen verantwortlichen Risikoeigner und eine dokumentierte Entscheidung zur Behandlung besitzen.

# 6. Modul Massnahmen

Navigation: Risiko & Assets → Massnahmen

### 6.1 Zweck

Das Massnahmenmanagement dient zur Planung, Umsetzung und Überwachung von Verbesserungen der Informationssicherheit.

Massnahmen können unter anderem mit Risiken und Nichtkonformitäten verknüpft werden.

6.2 Massnahme erfassen
Das Modul Massnahmen öffnen.
Eine neue Massnahme hinzufügen.
Die Massnahme beschreiben.
Die Zugehörigkeit festlegen.
Eine verantwortliche Person bestimmen.
Die Priorität festlegen.
Einen Umsetzungstermin eintragen.
Den Status auswählen.
Den Fortschritt dokumentieren.
Speichern.

### 6.3 Fortschrittsüberwachung

Die Anwendung unterstützt die Erfassung eines prozentualen Fortschritts.

Zusätzlich werden überfällige Massnahmen auf dem Dashboard berücksichtigt.

Empfehlung: Offene Massnahmen sollten regelmässig kontrolliert und aktualisiert werden.

# 7. Modul Lieferanten

Navigation: Risiko & Assets → Lieferanten

### 7.1 Zweck

In diesem Modul werden Lieferanten und Dienstleister verwaltet, die für die Informationssicherheit relevant sind.

Beispiele:

Cloud-Anbieter
IT-Dienstleister
Softwarelieferanten
Rechenzentrumsbetreiber
Externe Supportunternehmen
7.2 Vorgehensweise
Das Modul Lieferanten öffnen.
Einen Lieferanten erfassen.
Die vorhandenen Informationen ergänzen.
Die Kritikalität des Lieferanten beurteilen.
Relevante Abhängigkeiten und Sicherheitsanforderungen dokumentieren.
Den Eintrag speichern.

Die Anwendung ermöglicht auch Verknüpfungen zwischen Lieferanten und Assets.

# 8. Modul Sicherheitsvorfälle

Navigation: Betrieb → Sicherheitsvorfälle

### 8.1 Zweck

Dieses Modul unterstützt die strukturierte Dokumentation und Bearbeitung von Informationssicherheitsvorfällen.

### 8.2 Sicherheitsvorfall erfassen
Sicherheitsvorfälle öffnen.
Einen neuen Vorfall hinzufügen.
Eine Bezeichnung eingeben.
Datum und Uhrzeit der Kenntniserlangung erfassen.
Die Kategorie auswählen.
Betroffene Assets zuordnen.
Den Schweregrad bestimmen.
Eine verantwortliche Person festlegen.
Den Vorfall beschreiben.
Sofortmassnahmen dokumentieren.
Speichern.

### 8.3 Meldepflichten

Die Anwendung enthält Felder zur Dokumentation möglicher Meldepflichten nach DSGVO und NIS2.

Unter anderem können folgende Angaben erfasst werden:

Betroffenheit personenbezogener Daten
Zeitpunkt der Meldung an die Datenschutzaufsicht
NIS2-Frühwarnung
NIS2-Meldung
NIS2-Abschlussbericht

Die Anwendung überwacht entsprechende Meldefristen.

Wichtig: Ob eine gesetzliche Meldepflicht tatsächlich besteht, muss im konkreten Fall fachlich und rechtlich geprüft werden.

### 8.4 Abschluss eines Vorfalls

Nach der Bearbeitung können folgende Informationen ergänzt werden:

Ursache des Vorfalls
Erkenntnisse aus dem Vorfall
Abgeleitete Verbesserungsmassnahmen
Abschlussdatum

# 9. Modul Schulungen & Awareness

Navigation: Betrieb → Schulungen & Awareness

### 9.1 Zweck

Dieses Modul unterstützt die Planung und Dokumentation von Informationssicherheitsschulungen.

### 9.2 Schulungen verwalten
Das Modul öffnen.
Eine Schulung erfassen.
Die Zielgruppe festlegen.
Die Schulung planen.
Teilnahmen dokumentieren.
Nachweise hinterlegen.
Die Wirksamkeit bewerten.

Die Anwendung unterstützt die Überwachung von Schulungsfälligkeiten und die Auswertung des Erfüllungsgrads.

### 9.3 Verbindung zu Beschäftigten

Die Schulungsverwaltung verwendet Informationen aus dem Beschäftigtenverzeichnis.

Damit lassen sich Schulungsanforderungen und Teilnahmen einzelnen Personen zuordnen.

# 10. Modul Audits

Navigation: Audits

Die Anwendung enthält mehrere Funktionen für die Auditverwaltung.

### 10.1 Audits planen

Im Auditmodul können interne, externe und Lieferantenaudits dokumentiert werden.

Für ein Audit werden beispielsweise folgende Informationen erfasst:

Bezeichnung
Auditart
Geltungsbereich
Datum
Auditor
Status
Ergebnis
Feststellungen

### 10.2 Auditdokumente

Navigation: Audits → Auditdokumente

Hier können zugehörige Auditunterlagen verwaltet werden.

### 10.3 Nichtkonformitäten

Navigation: Audits → Nichtkonformitäten

Nichtkonformitäten sind festgestellte Abweichungen von definierten Anforderungen.

Vorgehensweise
Eine Nichtkonformität erfassen.
Die Feststellung beschreiben.
Die Quelle dokumentieren.
Gegebenenfalls ein Audit zuordnen.
Die Ursache analysieren.
Korrekturmassnahmen festlegen.
Verantwortlichkeiten und Fristen bestimmen.
Die Wirksamkeit überprüfen.
Den Abschluss dokumentieren.

Die Anwendung unterstützt damit die Nachverfolgung von Feststellungen bis zur Wirksamkeitsprüfung.

# 11. Modul Lieferantenbewertung

Navigation: Audits → Lieferantenbewertung

### 11.1 Zweck

Die Lieferantenbewertung dient dazu, die Informationssicherheit von Lieferanten und Dienstleistern systematisch zu beurteilen.

Die Anwendung stellt hierfür einen Sicherheitsfragebogen bereit.

### 11.2 Bewertung durchführen
Eine neue Bewertung erstellen.
Den betreffenden Lieferanten auswählen.
Bewertungsdatum und verantwortliche Person erfassen.
Den Anlass der Bewertung dokumentieren.
Den Sicherheitsfragebogen bearbeiten.
Das Ergebnis überprüfen.
Gegebenenfalls Auflagen oder Nachforderungen festlegen.
Einen Termin für die nächste Bewertung bestimmen.

Die Anwendung unterstützt eine Bewertung anhand eines prozentualen Scores.

# 12. Modul Interessierte Parteien

Navigation: Interessierte Parteien

### 12.1 Zweck

Interessierte Parteien sind Personen, Organisationen oder Gruppen, deren Anforderungen für die Informationssicherheit relevant sind.

Beispiele:

Kunden
Mitarbeitende
Geschäftsleitung
Lieferanten
Behörden
Eigentümer

### 12.2 Interessierte Partei erfassen
Das Modul öffnen.
Eine interessierte Partei hinzufügen.
Die Bezeichnung eingeben.
Die Gruppe und die Einordnung als intern oder extern festlegen.
Den Einfluss auf das ISMS bewerten.
Anforderungen und Erwartungen dokumentieren.
Die Quelle der Anforderungen erfassen.
Festhalten, ob die Anforderungen durch das ISMS adressiert werden.
Verantwortlichkeiten und Prüftermine hinterlegen.

Bei Bedarf können auch Meldepflichten und zugeordnete Assets dokumentiert werden.

# 13. Modul Kontext der Organisation

Navigation: Management → Kontext: Themen

### 13.1 Zweck

In diesem Modul werden interne und externe Themen erfasst, die Einfluss auf die Informationssicherheit des Unternehmens haben können.

Beispiele für interne Themen
Unternehmensorganisation
Personalressourcen
IT-Infrastruktur
Sicherheitskultur
Geschäftsprozesse
Beispiele für externe Themen
Gesetzliche Anforderungen
Technologische Entwicklungen
Cyberbedrohungen
Kundenanforderungen
Abhängigkeiten von Dienstleistern

### 13.2 Vorgehensweise
Ein internes oder externes Thema erfassen.
Die Bedeutung für die Organisation beschreiben.
Die Auswirkungen auf das ISMS beurteilen.
Gegebenenfalls Massnahmen zuordnen.
Verantwortlichkeiten und Überprüfungstermine dokumentieren.

# 14. Modul Dokumentenlenkung

Navigation: Management → Dokumentenlenkung

### 14.1 Zweck

Die Dokumentenlenkung dient zur strukturierten Verwaltung von Informationssicherheitsdokumenten.

Dazu gehören beispielsweise:

Informationssicherheitsrichtlinien
Risikomanagementrichtlinien
Arbeitsanweisungen
Prozessbeschreibungen
Sicherheitskonzepte

### 14.2 Dokument erfassen
Dokumentenlenkung öffnen.
Ein Dokument hinzufügen.
Den Titel erfassen.
Den Dokumententyp auswählen.
Die Version eintragen.
Den Status und die Klassifizierung festlegen.
Verantwortlichkeiten hinterlegen.
Freigabe- und Prüfinformationen ergänzen.
Speichern.

### 14.3 Word-Dokumente importieren

Die Anwendung unterstützt den Import von Word-Dokumenten im Format .docx.

Importierte Dokumente können direkt innerhalb der Anwendung angezeigt werden.

Die Dokumentenlenkung unterstützt ausserdem die Verwaltung von Versionen und früheren Dokumentständen.

# 15. Modul Informationssicherheitsziele

Navigation: Management → Sicherheitsziele

### 15.1 Zweck

In diesem Modul werden messbare Ziele für die Informationssicherheit festgelegt und überwacht.

Beispiele:

Verbesserung der Schulungsquote
Reduzierung kritischer Risiken
Fristgerechte Umsetzung von Sicherheitsmassnahmen
Durchführung geplanter Audits

### 15.2 Sicherheitsziel erfassen
Ein neues Sicherheitsziel hinzufügen.
Das Ziel beschreiben.
Eine geeignete Kennzahl definieren.
Einen Zielwert festlegen.
Verantwortlichkeiten bestimmen.
Messwerte erfassen.
Den Fortschritt überprüfen.

Die Anwendung stellt Messverläufe und einen Ampelstatus zur Verfügung.

Damit kann nachvollzogen werden, ob die festgelegten Ziele erreicht werden.

# 16. Modul Managementbewertung

Navigation: Management → Managementbewertung

### 16.1 Zweck

Die Managementbewertung unterstützt die Geschäftsleitung bei der regelmässigen Beurteilung des Informationssicherheitsmanagementsystems.

### 16.2 Managementbewertung durchführen
Das Modul öffnen.
Eine neue Managementbewertung erstellen.
Die aktuellen Informationen zum ISMS überprüfen.
Automatisch bereitgestellte Kennzahlen übernehmen.
Die Ergebnisse bewerten.
Entscheidungen und Verbesserungen dokumentieren.
Die Bewertung abschliessen.

Die Anwendung unterstützt die Erstellung eines druckfertigen Protokolls.

Empfehlung: Die Managementbewertung sollte mindestens einmal jährlich sowie bei wesentlichen Veränderungen durchgeführt werden.

# 17. Modul Beschäftigte

Navigation: Beschäftigte

### 17.1 Zweck

Das Beschäftigtenverzeichnis dient als Grundlage für die Verwaltung von Schulungs- und Awareness-Nachweisen.

### 17.2 Beschäftigte verwalten
Das Modul öffnen.
Eine Person hinzufügen.
Die erforderlichen Angaben erfassen.
Den Eintrag speichern.
Bei Bedarf Schulungen und Nachweise zuordnen.

Die Anwendung ermöglicht es, Nachweise ausgeschiedener Beschäftigter weiterhin zu erhalten.

# 18. Berichte und Datenexport

Simple-ISMS bietet verschiedene Möglichkeiten, Informationen aus der Anwendung auszugeben.

### 18.1 CSV-Export

Für die Register der Anwendung stehen CSV-Exportfunktionen zur Verfügung.

Damit können Informationen beispielsweise in Excel weiterverarbeitet werden.

### 18.2 ISMS-Gesamtbericht

Unter Einstellungen → ISMS-Gesamtbericht öffnen kann ein zusammenfassender Bericht aufgerufen werden.

Dieser eignet sich als Übersicht über die dokumentierten Informationen.

### 18.3 JSON-Export

Über die Einstellungen können sämtliche ISMS-Daten als JSON-Datei exportiert werden.

Dieser Export dient insbesondere zur Datensicherung und Wiederherstellung.

# 19. Empfohlener Ablauf zur Einführung von Simple-ISMS

Für ein kleines oder mittleres Unternehmen empfehle ich folgende Reihenfolge.

Phase	Modul	Aufgabe
1	Einstellungen	Organisation und Datenspeicherung einrichten
2	Beschäftigte	Verantwortliche Personen erfassen
3	Kontext	Interne und externe Themen dokumentieren
4	Interessierte Parteien	Relevante Anforderungen erfassen
5	Assets	Schützenswerte Unternehmenswerte inventarisieren
6	Lieferanten	Wichtige Dienstleister erfassen
7	Risikomanagement	Risiken identifizieren und bewerten
8	Massnahmen	Risikobehandlung planen
9	Dokumentenlenkung	Sicherheitsrichtlinien dokumentieren
10	Sicherheitsziele	Messbare Ziele definieren
11	Schulungen	Mitarbeitende sensibilisieren
12	Sicherheitsvorfälle	Vorfälle dokumentieren und bearbeiten
13	Lieferantenbewertung	Kritische Dienstleister bewerten
14	Audits	Wirksamkeit und Einhaltung überprüfen
15	Managementbewertung	Ergebnisse bewerten und Verbesserungen beschliessen

Diese Reihenfolge ist eine Empfehlung für die Einführung und keine zwingende technische Vorgabe der Anwendung.

# 20. Regelmässiger Betrieb

Nach der Einführung sollte Simple-ISMS kontinuierlich gepflegt werden.

Monatlich
Offene Risiken überprüfen
Massnahmenstatus aktualisieren
Überfällige Massnahmen bearbeiten
Sicherheitsvorfälle kontrollieren
Vierteljährlich
Schutzbedarf wichtiger Assets überprüfen
Sicherheitsziele auswerten
Schulungsstatus kontrollieren
Wesentliche Lieferantenrisiken überprüfen
Jährlich
Kontext der Organisation überprüfen
Interessierte Parteien aktualisieren
Informationssicherheitsrichtlinien überprüfen
Audits durchführen
Managementbewertung erstellen

Die tatsächlichen Intervalle sollten sich nach Grösse, Risiken und Anforderungen der Organisation richten.

# 21. Wichtige Hinweise

Datensicherheit: Die Anwendung enthält potenziell vertrauliche Unternehmensinformationen. Der Zugriff auf die HTML-Datei und die gespeicherten Daten sollte entsprechend geschützt werden.

Datensicherung: Es sollten regelmässig Sicherungskopien erstellt und deren Wiederherstellbarkeit überprüft werden.

Beispieldaten: Vor dem produktiven Einsatz sollten die vorhandenen Beispieldaten bereinigt werden.
