# Pflichtenheft: Control_System_Carwash_Park

|          |                                                             |
|----------|-------------------------------------------------------------|
| Projekt  | Control_System_Carwash_Park (Waschpark Nordlicht GmbH)      |
| Autor/in | Michael Georgoulis                                          |
| Version  | 0.1                                                         |
| Datum    | 03.12.2026                                                  |
| Status   | Entwurf / zur Freigabe                                      |

> Hinweis: Alle kursiven Platzhalter und Hinweise in Zeilen mit > ersetzen bzw. löschen. Formuliere prüfbar: Wer es nicht testen kann, hat es nicht präzise genug geschrieben.

## 1. Zielbestimmung und Abgrenzung

### 1.1 Zielbeschreibung

Es handelt sich bei dem zu implementierenden System um eine automatisierte Erfassung und Verarbeitung von Kunden und deren Fahrzeugen und die Steuerung der gewählten Waschprogramme. Die Abarbeitung erfolgt in Warteschlangen, wobei nach Kundenstatus unterschieden werden kann. Der Kunde hat die Möglichkeit zwischen verschiedenen Programmen zu wählen und wird automatisch den entsprechenden Programmen zugeordnet, sowie automatisiert abgerechnet. Die Erfassung und Verarbeitung sämtlicher Vorgänge, inklusive Störungs- und Testfällen ist mittels statistischer Auswertung dargestellt.

### 1.2 Muss-Ziele (aus dem Lastenheft übernommen und konkretisiert)

Welche der Muss-Anforderungen 1–9 setzt du wie um?

1. Fahrzeugannahme: In einer Konfigurationsdatei werden sämtliche Kundendaten erfasst. Diese werden je nach Status Standard oder Premium zu einer von zwei Warteschlangen hinzugefügt und dann Stapelverarbeitet, wobei die Premiumwarteschlange Vorzug erhält.
2. Waschprogramme: Es wird eine Bibliothek von Wasch-Stationen geben, auf die sämtliche Waschprogramme Zugriff haben. Aus diesen Bausteinen werden sich die vier Waschprogramme Basic, Standard, Premium und Vollwachsschutz zusammensetzen. Den Programmen wird jeweils ein Preis zugeordnet.
3. Stationen: Die Stationen werden in Reihe geschaltet in einer festen Reihenfolge. Je nach gewähltem Programm sind die Stationen zugeschaltet oder nicht. Es werden über Stations-Objekte die Eigenschaften Stationsname Betriebszustand und Bearbeitungsdauer erfasst, um die Steuerung in eine zeitlichen und sinnvollen Ablauf zu bringen. Zudem wird das aktuell bearbeitete Fahrzeug erfasst.
4. Ablaufsteuerung: Die Ablaufsteuerung läuft in Takten ab. Die Frequenz richtet sich nach der Station mit der längsten Bearbeitungsdauer plus einer Pufferzeit von 5% der Bearbeitungsdauer. 
Die Fahrzeuge werden automatisiert weiterbewegt.
5. Kundenverwaltung: Es wird eine Kundendatenbank im JSON-Format angelegt. Hier kann über das Kennzeichen, als eindeutiger Schlüssel auf sämtliche Kundendaten zugegriffen werden und diese können dort verwaltet werden. Für Stammkunden wird ein Preisrabatt von 10% auf ihr gewähltes Waschprogramm hinterlegt.
6. Störungsmanagement: Fällt eine Station aus, wird dies erfasst und das System muss die betroffene Waschstraße anhalten. Vorgänge werden zu jeder Zeit erfasst und somit jedes Fahrzeug in der Waschstraße lokalisiert. Sollte die Störung nur kurzzeitig, weniger als 10 min betragen, wird die Taktung angehalten und nach Behebung an der selben Stelle fortgesetzt. Sollte die Störung langfristig , mehr als 10min andauern, dann werden die Fahrzeuge an die Ausfahrt transportiert, um sie dort manuell waschen zu können. Die Liste der nicht finalisierten Fahrzeuge wird erfasst und die Kunden erhalten eine Gutschrift von 100%.
7. Verlauf und Undo: Die Waschvorgänge werden laufen protokolliert und erfasst in einer Bearbeitungsschlange. Dazu gehören, welche Station, welches Fahrzeug, zu welcher Zeit bearbeitet hat. Somit kann eine zeitliche Rückabwicklung und Nachverfolgbarkeit gewährleistet werden.
8. Abrechnung und Statistik: 
- Umsätze werden nach erfolgreichem Waschprogramm in Umsatzstatistiken erfasst. 
- Waschvorgänge pro Station werden statistisch erfasst.
- Erfolgreich verarbeitete Fahrzeuge pro Programm und Zeit werden erfasst.
- Durchschnittliche Wartezeit wird berechnet in Zeitraum.
Hierzu wird ein Tages-Bericht erstellt.
9. Bedienung: Es wird über eine zentrale Weboberfläche die Anlage von Kundendaten erfolgen und auch die Auswahl von Waschprogrammen, sowie des Tagesberichts möglich sein.
Der Status jeder Station in der Waschstation wird mittels Ampelsystem grafisch dargestellt.



### 1.3 Kann-Ziele (gewählt)

- Einfache Webanwendung für die Erfassung von Kundendaten und die Auswahl der Programme und zur Ausgabe der Auswertungen.

- Persistenz im JSON-Format für Kundendaten und Waschprogramm-Konfiguration

- Automatisierte Testläufe (wenn die Zeit ausreicht)


### 1.4 Abgrenzung (nicht Teil des Projekts)

Es handelt sich um eine Softwaresymulation der Ablaufsteuerung des Waschparks. 
Auf Hardwarekomponenten wird bewusst nicht eingegangen und auch die Anbindung eines geeigneten Bezahlsystems ist nicht Gegenstand des Projekts.

### 1.5 Annahmen und Klärungsbedarf

| Nr. | Unklarheit im Lastenheft     | Getroffene Annahme |
|-----|--------------------------    |--------------------|
| A1  | Höhe des Stammkundenrabatts  |   10%              |
| A2  | Hat Kunde u.U. mehrere Fahrzeuge registriert | Ja |
| A2  | Was passiert bei Abbruch durch Störung | 100% Rabatt/Gutschrift |

## 2. Funktionale Anforderungen

> Jede Anforderung: eindeutige ID, ein Satz, prüfbar. Beispiel: PF-012: Das System lehnt ein Kennzeichen, das nicht im Kundenstamm vorhanden ist, mit der Meldung "Kennzeichen unbekannt" ab.

| ID     | Anforderung | Bezug Lastenheft | Priorität (Muss/Kann) |
|--------|-------------|------------------|-----------------------|
| PF-001 | Kunde in Kundenstamm {JSON} anlegbar  |  3.3.5 | Muss  |
| PF-002 | Warteschlange nimmt Fahrzeuge in korrekter Reihenfolge an. |  3.3.1 |    Muss |
| PF-003 | FiFo wird eingehalten bei Verarbeitung            | 3.3.1 |  Muss |
| PF-004 | Kunden in Premiumwarteschlange erhalten Vortritt | 3.3.1 | Muss |
| PF-005 |      |       |
| PF-006 |      |       |
| PF-007 |      |       |
| PF-008 |      |       |
| PF-009 |      |       |
| PF-010 |      |       |
| PF-011 |      |       |
| PF-013 |      |       |
| PF-014 |      |       |
| PF-015 |      |       |
| PF-016 |      |       |
| PF-017 |      |       |
| PF-018 |      |       |
| PF-019 |      |       |
| PF-020 |      |       |
| PF-021 |      |       |
| PF-022 |      |       |
| PF-023 |      |       |
| PF-024 |      |       |
| PF-025 |      |       |
| PF-026 |      |       |
| PF-027 |      |       |
| PF-028 |      |       |
| PF-029 |      |       |
| PF-030 |      |       |


## 3. Nicht-funktionale Anforderungen

| ID     | Kategorie     | Anforderung (messbar)                                         |
|--------|---------------|---------------------------------------------------------------|
| NF-001 | Robustheit    | Fehleingaben führen zu einer Fehlermeldung, nicht zum Absturz |
| NF-002 | Wartbarkeit   |                                                               |
| NF-003 | Performance   |                                                               |
| NF-004 | Portabilität  | Lauffähig unter Windows und Linux                             |
| NF-005 | Dokumentation |                                                               |

## 4. Technologieentscheidung

| Punkt                      | Entscheidung | Begründung |
|----------------------------|--------------|------------|
| Programmiersprache         | C# & Blazor  | Logik & Frontend           |
| Version / Laufzeitumgebung |.NET 10 / C# 14             | aktuelle Sprachversion           |
| Entwicklungsumgebung       | VS Code      | Bevorzugt / Hohe Kompatibilität / Gutes Debugging           |
| Bibliotheken / Frameworks  | .NET 10 / ASP.NET Core / Blazor      |     Anwendungsframework       |
| Versionsverwaltung         | Git / GitHub | Quellcodeverwaltung und Versionskontrolle           |
| Testframework (optional)   |              |            |

## 5. Datenstrukturen

> Mindestens vier Strukturen, davon mindestens eine als Eigenbau. Pro Struktur: Wo, warum, welche Alternative, welche Laufzeit.

| Nr. | Struktur             | Eigenbau? | Einsatzort im System | Warum diese Struktur? | Alternative(n) | Laufzeit (O) für wichtigste Operationen |
|-----|----------------------|-----------|----------------------|-----------------------|----------------|-----------------------------------------|
| D1  | Queue                |           |                      |                       |                | enqueue: , dequeue:                     |
| D2  | Stack                |           |                      |                       |                | push: , pop:                            |
| D3  | HashMap / Dictionary |           |                      |                       |                | get: , put:                             |
| D4  |                      |           |                      |                       |                |                                         |

### 5.1 Datenmodell

Welche Klassen/Entitäten gibt es (Fahrzeug, Kunde, Programm, Station, Auftrag, Aktion ...)? Welche Attribute mit Datentyp?

| Klasse        | Attribute (Typ) | Verantwortung |
|---------------|-----------------|---------------|
| Fahrzeug      |                 |               |
| Kunde         |                 |               |
| Waschprogramm |                 |               |
| Station       |                 |               |

## 6. Grobentwurf

### 6.1 Architektur / Modulübersicht

#### Klassendiagramm

![Klassendiagramm](img/Control_System_Carwash_Park_Anwendungsentwurf.svg)

### 6.2 Zustandsdiagramm einer Station

Zustände frei, belegt, gestört. Welche Ereignisse lösen welchen Übergang aus?

```mermaid
stateDiagram-v2
    [*] --> frei
    frei --> belegt : Fahrzeug rückt ein
    belegt --> frei : Bearbeitung fertig
    belegt --> gestoert : Störung
    gestoert --> frei : Störung behoben
```

### 6.3 Ablauf eines Takts



### 6.4 Störungsverhalten

Wenn es zu Störungen in einer Station der Anlage kommt, werden alle vorgelagerteten Stationen ebenfalls auf Störung gesetzt und der Betrieb angehalten. Die nachrangigen Stationen laufen weiter, bis die Fahrzeuge die Anlage verlassen.
Bis zu einem Zeitraum von 10min bleiben die Fahrzeuge, wo sie sich gerade befinden und der Betrieb bis zum gestörten Modul wird pausiert. Die Behebung der Störung wird versucht. 
Sollte die Störung innerhalb der 10 min ab Auftreten beseitigt werden können, läuft der Betrieb anschließend wieder mit neugestarteten Stationen weiter. Bei einer Stördauer > 10min werden alle Fahrzeuge an das Ende der Anlage befördert. Dort werden sie manuell in einen fahrtüchtigen Zustand versetzt. Es werden für alle Fahrzeuge, die keinen störungsfreien Durchlauf erfahren haben der volle Kaufpreis (100% Rabatt) erstattet. Dies schlägt sich im finanziellen Tagesbericht nieder.

### 6.5 Bedienkonzept

| Nr. | Menüpunkt / Kommando | Wirkung |
|-----|----------------------|---------|
| 1   | Kunde anlegen        | Kunde wird in Kundenstamm aufgenommen.   |
| 2   | Fahrzeug anlegen    | Fahrzeug wird in Fahrzeugstamm aufgenommen. | 
| 3   | Waschprogramm wählen | Kunde/Fahrzeug wird in die entsprechende Warteschlange mit dem gewählten Programm eingereiht und Rechnung wird erstellt. |
| 4   | Tagesbericht ausgeben | Tagesbericht wird erstellt. |


## 7. Testkonzept

> Mindestens 10 Testfälle. Das Testszenario aus dem Arbeitsblatt (Abschnitt 5) muss abgedeckt sein. Spalte "Ist" bleibt jetzt leer und wird in der Umsetzung ausgefüllt.

| TF-ID  | Bezug (PF/NF) | Vorbedingung | Eingabe / Aktion | Soll-Ergebnis | Ist-Ergebnis | OK? |
|--------|---------------|--------------|------------------|---------------|--------------|-----|
| TF-001 | PF-001        |              |                  |               |              |     |
| TF-002 |               |              |                  |               |              |     |

## 8. Zeit- und Arbeitsplan

> Umsetzung: 8–12 Stunden. Plane Meilensteine mit prüfbarem Git-Stand.

| Meilenstein | Inhalt                                   | Geplante Zeit (h) | Nachweis (Git-Tag oder Commit) |
|-------------|------------------------------------------|-------------------|--------------------------------|
| M1          | Projektgerüst, Queue und Fahrzeugannahme |                   |                                |
| M2          | Programme und Stationen, Takt-Simulation |                   |                                |
| M3          | Kundenstamm, Störungen                   |                   |                                |
| M4          | Undo/Verlauf, Statistik                  |                   |                                |
| M5          | Tests, Dokumentation, KI-Protokoll       |                   |                                |

### 8.1 Risiken

| Risiko            | Wahrscheinlichkeit | Gegenmaßnahme |
|-------------------|--------------------|---------------|
| Zeit reicht nicht |                    |               |

## 9. KI-Nutzung (Planung)

Als KI-Tool wird hauptsächlich ChatGPT-6 zum Einsatz kommen. Das Sprachmodell von OpenAi steht als Sparringspartner für den Austausch von Ideen und die Hilfe bei Syntax-Findung und Debugging zur Seite, um das Projekt in einem angemessenen Zeitplan fertigzustellen. 
Hierbei geht es um Frage und Antwort - Themen die der Recherche und dem zügigen Lernfortschritt dienen und hilft verschiedene Varianten und Szenarien zu testen. 
Besonders in der Diskussion mit der Maschine zeigt sich häufig, ob ich das Thema verstanden habe. Codevorschläge werden gelesen, detaillierte Fragen gestellt und immer nur die Teile übernommen, bei denen ich verstehe worum es geht. 
Bei der Konzeption und der Architektur treffe ich eigene Entscheidungen, die ich vor der Umsetzung validieren lasse.

## 10. Änderungsprotokoll (wird in der Umsetzung gepflegt)

| Datum | Änderung am Pflichtenheft | Grund |
|-------|---------------------------|-------|
