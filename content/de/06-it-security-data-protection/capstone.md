+++
title = "Capstone-Fallstudie"
weight = 45
+++

{{% callout style="warning" title="Bewertet" %}}
Die Capstone-Fallstudie ist der **abschließende, bewertete Portfolio-Eintrag**. Sie wird **individuell** abgegeben. Abgabetermin: wird in der Einheit am 14.12.2026 bekannt gegeben. Bewertung nach der [Rubrik]({{% relref "/rubric" %}}).
{{% /callout %}}

## Szenario

Das *Gymnasium Musterstadt* (AHS, eine Bundesschule) muss seine Schul-IT nach den Vorgaben von BMB und Bildungsdirektion dokumentieren (Rundschreiben 29/2024, siehe [Theorie]({{% relref "theory" %}}#6-standardisierung-wer-entscheidet-was)). Ein Lehrenden-Team mit zwei Personen betreut sie. Die Schulleitung will **eine Mappe**, mit der eine neue Kollegin in einem Jahr versteht, **was** betrieben wird, **warum** es so entschieden wurde und **welche Daten** dabei verarbeitet werden, und die sie der Bildungsdirektion auf Verlangen übergeben kann. Das Servernetz der Schule ist, wie in der Hausaufgabe 5, das **Proxmox-Labor** des Kurses.

## Bestandteile

Alle Teile sind Pflicht. Teile 1–3 habt ihr bereits; sie werden überarbeitet, nicht neu geschrieben.

| # | Teil | Grundlage | Was neu dazukommt |
|---|---|---|---|
| 1 | **Schul-IT-Dokumentation** (`README.md`) | [Hausaufgabe 5]({{% relref "/05-client-mobile-device-management/homework" %}}) | Korrekturen aus dem Feedback; Ergebnisse der [Sicherheitsprüfung]({{% relref "security-review" %}}); Abschnitt *Sicherheitskonzept* (sechs Mindestmaßnahmen des BMB, Meldeweg bei Vorfällen); Links auf alle anderen Teile |
| 2 | **Rollen-Runbook** | [Kapitel 4]({{% relref "/04-server-administration/documentation" %}}) | Korrekturen aus dem Feedback; verlinkt aus Abschnitt 3 *Domänendienste* der Schul-IT-Dokumentation |
| 3 | **Berechtigungsmatrix und Änderungsprotokoll** | [Kapitel 5]({{% relref "/05-client-mobile-device-management/documentation" %}}) | Korrekturen aus dem Feedback; verlinkt aus Abschnitt 3 *Domänendienste* |
| 4 | **Verarbeitungsverzeichnis** | [Dokumentationsaufgabe Kapitel 6]({{% relref "documentation" %}}) | mindestens **zwei BMB-Dienste**, davon einer mit **Datenfluss über das Bildungsportal** |
| 5 | **ADR** | [Dokumentationsskript]({{% relref "/00-documentation/processing-register-adr" %}}) | genau **ein** ADR zur Frage unten |

### Teil 1: Schul-IT-Dokumentation

Gliederung nach den BMB-„Vorgaben zur IT-Dokumentation“ (1 Allgemein, 2 Netzwerk, 3 Domänendienste, 4 Hardwaretypen), wie in der Hausaufgabe. Neu dazu:

- ein Abschnitt **5 Sicherheitskonzept** mit den sechs Mindestmaßnahmen aus den BMB-„Vorgaben zum IT-Sicherheitskonzept“ (Netzsegmentierung, Mehrfaktor-Anmeldung samt Notfallkonto, Hardware-Firewall mit Webfilter, Datensicherung samt Wiederherstellungsanleitung, IT-Nutzungsordnung, Bewusstseinsbildung; siehe [Theorie]({{% relref "theory" %}}#6-standardisierung-wer-entscheidet-was)), jeweils: wie es im Labor ist, wie es an der Schule sein müsste, was fehlt;
- der **Meldeweg bei Sicherheitsvorfällen** (wer informiert wen, mit erfundenen Kontaktdaten);
- ein **Inhaltsverzeichnis** mit Links auf die Teile 2–5.

Zugangsdaten stehen **nie** im Klartext, nur ihr Aufbewahrungsort.

### Teil 4: Verarbeitungsverzeichnis

- Mindestens **zwei** Verarbeitungstätigkeiten zu BMB-Diensten, z. B. *Digitale Prüfungsumgebung (Next-Exam)* (aus der Dokumentationsaufgabe), *Konten im lokalen AD (per Skript oder ID Push)*, *Konten im Microsoft-365-Mandanten*, *MDM und Technischer Kinderschutz der Geräteinitiative*, *Anmeldung an Partner-Apps über das Bildungsportal*.
- Mindestens ein Eintrag zeigt den **Datenfluss über das Bildungsportal** als Mermaid-Diagramm (Quelle → Bildungsportal → Ziel, Datenkategorien an den Pfeilen), wie in der [Theorie]({{% relref "theory" %}}#3-datenfluss-über-das-bildungsportal).
- Jeder Eintrag nach der Vorlage im Dokumentationsskript, mit Verantwortlichem (mit Begründung, wo unsicher: „mit der bzw. dem Datenschutzbeauftragten zu klären“), Rechtsgrundlage mit Quelle im RIS, Empfängern, Löschfrist und TOM mit Verweis auf die Schul-IT-Dokumentation.

### Teil 5: ADR

> **ADR-001: Wie kommen die Konten in unser Verzeichnis: über ID Push oder mit einem eigenen Skript aus dem Export der Schulverwaltung?**

- **Kontext:** Gymnasium Musterstadt, Betreuung durch zwei Lehrende, Schul-PCs im EDV-Raum, Geräte der Geräteinitiative, Microsoft-365-Mandant, Anmeldung über das Bildungsportal. ID Push ist für Schulen **optional**.
- **Optionen:** mindestens **ID Push** und **eigenes Skript** (wie im Lab). Für jede Option: Aufwand im Betrieb (Einrichten, Überwachen, Klassenwechsel, Austritte), Fehlerquellen, Abhängigkeiten (Bildungsportal, Schulverwaltung), Sicherheit (privater Schlüssel, Dienstkonto), Datenschutz (welche Daten fließen woher), Folgen für den Weg in den Microsoft-Mandanten (Cloud Sync). Welches Verzeichnis (AD DS oder Samba AD) ID Push beschreiben kann, gehört in die Bewertung: mit **Quelle**, sonst als offene Frage.
- **Entscheidung** mit Begründung, **Folgen** inklusive Auswirkung auf das Verarbeitungsverzeichnis und die Schul-IT-Dokumentation (Abschnitt 3 *Domänendienste*).
- **Status** `vorgeschlagen` ist zulässig, wenn eine Frage nicht geklärt werden konnte. Dann gehört die offene Frage als Folgeaufgabe in den ADR.

## Ablage im Portfolio

```text
06-it-security-data-protection/
├── README.md                          # Teil 1: Schul-IT-Dokumentation mit Inhaltsverzeichnis
├── verarbeitungsverzeichnis.md        # Teil 4 (enthält den Eintrag aus der Dokumentationsaufgabe)
├── adr-001-kontobereitstellung.md     # Teil 5
├── sicherheitspruefung.md             # Ergebnis der Sicherheitsprüfung (Grundlage für Abschnitt 5)
└── assets/
```

Teile 2 und 3 bleiben in ihren Ordnern (`04-server-administration/`, `05-client-mobile-device-management/`) und werden aus `README.md` verlinkt. Branch `capstone`, Pull Request auf `main`.

## Bewertung

| Kriterium | Worauf geachtet wird |
|---|---|
| Technische Korrektheit | Schul-IT-Dokumentation, Runbook und Berechtigungen stimmen mit dem Labor überein, Datenflüsse sind technisch richtig beschrieben |
| Vollständigkeit | alle fünf Teile, Gliederung nach BMB-Vorgaben samt Sicherheitskonzept, mindestens zwei BMB-Dienste, ein Datenfluss-Diagramm, ein ADR mit mindestens zwei Optionen |
| Dokumentationsqualität | Vorlagen eingehalten, Teile verweisen aufeinander, Quellen (RIS, BMB, Herstellerdokumentation) mit Datum, keine Zugangsdaten im Klartext |
| Reflexion im Schulkontext | Verantwortlichkeiten (Schule, Bildungsdirektion, Schulerhalter), Daten Minderjähriger, Betrieb durch ein kleines Lehrenden-Team, offene Fragen ehrlich benannt |

{{% callout style="info" title="Hinweis zur Zusammenarbeit" %}}
Rollen-Runbook und Berechtigungsmatrix sind Teamarbeit, alle anderen Teile schreibst du **selbst**. Verwendest du KI-Werkzeuge, kennzeichne das und prüfe jede Rechtsquelle selbst im RIS.
{{% /callout %}}
