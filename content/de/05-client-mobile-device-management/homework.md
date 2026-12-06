+++
title = "Hausaufgabe (benotet)"
weight = 70
+++

{{% callout style="warning" title="Hausaufgabe (benotet)" %}}
Abgabe per Pull Request im privaten Portfolio-Repository bis **13.12.2026**.
Umfang: ca. 2 Stunden, maximal 3 Stunden. Die Hausaufgabe wird in Einheit 6 besprochen.
{{% /callout %}}

## Szenario

Die *Mittelschule Musterstadt* (12 Klassen, 280 Schüler) nimmt an der Geräteinitiative „Digitales Lernen“ teil. Im Herbst bekommen die **drei 1. Klassen (5. Schulstufe, 68 Kinder)** ihre Geräte: **Windows-Laptops**, verwaltet mit **Intune**. Der Technische Kinderschutz ist ab Werk aktiv. Die IT betreut ein Lehrenden-Team mit zwei Personen.

Die Schulleitung fragt:

- *Was genau ist auf den Geräten eingeschränkt?*
- *Was antworten wir Eltern, die fragen, was gefiltert wird und wie man das abschaltet?*
- *Wie stellen wir sicher, dass wir später wissen, wer wann was geändert hat?*

## Aufgabe

### Teil A: Konzept → Einstellungen (ca. 60 min)

Lies die Elterninformation von BMB und OeAD zum Kinderschutz auf Windows-Geräten (Link in den [Quellen]({{% relref "sources" %}})). Übersetze jede Maßnahme daraus in **konkrete Einstellungen**:

| Maßnahme laut Konzept | Einstellung in Intune (Einstellungskatalog: Kategorie, Name, Wert) | Entsprechung als GPO (falls vorhanden) | Gilt außerhalb der Schule? | Was die Einstellung **nicht** abdeckt |
|---|---|---|---|---|

Mindestens **fünf** Zeilen, davon mindestens eine zum **Webfilter** und eine zur **App-Installation**. Wo du eine Einstellung nicht sicher bestimmen kannst, schreibe das dazu (mit Quelle, die du geprüft hast). Ergänze **eine** Zeile, die beschreibt, wie die Gerätegruppen aussehen müssen, damit Eltern den Kinderschutz für ein einzelnes Kind abschalten können.

### Teil B: Änderungsprotokoll (ca. 30 min)

Schreibe den Eintrag `KS-01` für die **Einführung** der Kinderschutz-Richtlinie an der Mittelschule Musterstadt nach der [Vorlage]({{% relref "/00-documentation/change-logs" %}}): Pilotgruppe, Rollout-Termin, Risiko, Test, Rollback. Dazu einen zweiten Eintrag `KS-02` für einen realistischen Fall danach (z. B. eine Lern-App aus der Eduthek wird vom Webfilter blockiert und freigegeben).

### Teil C: Elternbrief (ca. 30 min)

Entwirf einen **Brief an die Eltern** der 1. Klassen (höchstens eine A4-Seite, einfache Sprache, keine Fachbegriffe ohne Erklärung):

- was der Kinderschutz filtert und sperrt, und was **nicht** (kein Filter ist vollständig),
- wie Eltern ihn **im Bildungsportal** abschalten können, und was dann passiert (die Schule wird informiert),
- wen sie bei Fragen erreichen,
- ein Satz zum Datenschutz: welche Daten das Gerätemanagement über das Gerät sieht.

## Abgabe im Portfolio

Ordner: `05-client-mobile-device-management/` im Portfolio-Repository.

```text
05-client-mobile-device-management/
├── changelog.md            # Dokumentationsaufgabe (Lab)
├── homework.md             # Teil A: Konzept → Einstellungen
├── changelog-ms-musterstadt.md   # Teil B
├── elternbrief.md          # Teil C
└── assets/
```

Branch `hausaufgabe-05`, Pull Request auf `main`. Das Feedback erhältst du als Kommentar im PR. Bewertung nach der [Rubrik]({{% relref "/rubric" %}}):

| Kriterium | Worauf geachtet wird |
|---|---|
| Technische Korrektheit | Einstellungen existieren so in Intune bzw. als GPO, Werte passen zur Maßnahme, Grenzen ehrlich benannt |
| Vollständigkeit | Teile A–C vorhanden, mindestens fünf Zeilen, beide Einträge mit Rollback |
| Dokumentationsqualität | Vorlage des Änderungsprotokolls eingehalten, Quellen angegeben, Elternbrief verständlich |
| Reflexion im Schulkontext | Rolle der Eltern, Information der Schule, Datenschutz und Grenzen des Filters berücksichtigt |

{{% callout style="info" title="Hinweis zur Zusammenarbeit" %}}
Austausch über Probleme ist erwünscht. Abgegeben wird **individuell**. Verwendest du KI-Werkzeuge, kennzeichne das und prüfe jede Einstellung selbst in der Dokumentation von Microsoft. Erkläre in der Besprechung jede Zeile deiner Tabelle.
{{% /callout %}}
