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
7. Verlauf und Undo: Die Waschvorgänge werden laufen protokolliert und erfasst. Dazu gehören, welche       Station, welches Fahrzeug, zu welcher Zeit bearbeitet hat. Somit kann eine zeitliche Rückabwicklung und Nachverfolgbarkeit gewährleistet werden.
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

Wo ist das Lastenheft unklar? Welche Annahme triffst du? (z. B. Dauer eines Takts, Rabatthöhe, Anzahl Fahrzeuge in der Anlage)

| Nr. | Unklarheit im Lastenheft     | Getroffene Annahme |
|-----|--------------------------    |--------------------|
| A1  | Höhe des Stammkundenrabatts  |   10%              |

## 2. Funktionale Anforderungen

> Jede Anforderung: eindeutige ID, ein Satz, prüfbar. Beispiel: PF-012: Das System lehnt ein Kennzeichen, das nicht im Kundenstamm vorhanden ist, mit der Meldung "Kennzeichen unbekannt" ab.

| ID     | Anforderung | Bezug Lastenheft | Priorität (Muss/Kann) |
|--------|-------------|------------------|-----------------------|
| PF-001 |             | 3.3 Nr. 1        | Muss                  |
| PF-002 |             |                  |                       |
| PF-003 |             |                  |                       |

> Richtwert: 20–35 Anforderungen. Decke alle Muss-Punkte 1–9 ab.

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
| Programmiersprache         | C# & Blazor  |            |
| Version / Laufzeitumgebung |              |            |
| Entwicklungsumgebung       | VS Code      |            |
| Bibliotheken / Frameworks  | .NET 10      |            |
| Versionsverwaltung         | Git / GitHub |            |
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

Welche Module oder Klassen gibt es, wer ruft wen auf? Diagramm unter docs/img/ ablegen und hier einbinden, oder Mermaid verwenden.

```mermaid
classDiagram
    class Fahrzeug
    class Station
    class Waschstrasse
    Waschstrasse --> Station
    Waschstrasse --> Fahrzeug
```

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

Schrittfolge in Stichpunkten oder als Ablaufdiagramm. In welcher Reihenfolge werden Stationen bearbeitet (von hinten nach vorn?) und warum?

### 6.4 Störungsverhalten

Was passiert mit dem Fahrzeug in der gestörten Station? Läuft die Anlage weiter oder hält sie an? Begründung.

### 6.5 Bedienkonzept

Menüpunkte bzw. Kommandos mit kurzer Beschreibung.

| Nr. | Menüpunkt / Kommando | Wirkung |
|-----|----------------------|---------|
| 1   |                      |         |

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

Welche KI-Tools willst du wofür einsetzen? Wofür bewusst nicht? Wie stellst du sicher, dass du den Code verstehst?

## 10. Änderungsprotokoll (wird in der Umsetzung gepflegt)

| Datum | Änderung am Pflichtenheft | Grund |
|-------|---------------------------|-------|
