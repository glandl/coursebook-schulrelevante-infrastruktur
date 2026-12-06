+++
title = "Capstone-Fallstudie"
weight = 45
+++

{{% callout style="warning" title="Bewertet" %}}
Die Capstone-Fallstudie ist der **abschließende, bewertete Portfolio-Eintrag**. Sie wird **individuell** abgegeben. Abgabetermin: wird in der Einheit am 14.12.2026 bekannt gegeben. Bewertung nach der [Rubrik]({{% relref "/rubric" %}}).
{{% /callout %}}

## Szenario

Die *Mittelschule Musterstadt* stellt ihre IT neu auf. Ein Lehrenden-Team mit zwei Personen soll sie betreuen. Die Schulleitung will **eine Mappe**, mit der eine neue Kollegin in einem Jahr versteht, **was** betrieben wird, **warum** es so entschieden wurde und **welche Daten** dabei verarbeitet werden. Grundlage ist das, was ihr im Kurs gebaut habt.

## Bestandteile

Alle vier Teile sind Pflicht. Teile 1 und 2 habt ihr bereits; sie werden überarbeitet, nicht neu geschrieben.

| # | Teil | Grundlage | Was neu dazukommt |
|---|---|---|---|
| 1 | **Rollen-Runbook** | [Kapitel 4]({{% relref "/04-server-administration/documentation" %}}) | Korrekturen aus dem Feedback; ein Abschnitt „Was ändert sich, wenn ID Push die Konten schreibt?“ |
| 2 | **Änderungsprotokoll Geräterichtlinien** | [Kapitel 5]({{% relref "/05-client-mobile-device-management/documentation" %}}), Hausaufgabe 5 | Korrekturen aus dem Feedback; Querverweis auf das Verarbeitungsverzeichnis (Kinderschutz) |
| 3 | **Verarbeitungsverzeichnis** | [Dokumentationsaufgabe Kapitel 6]({{% relref "documentation" %}}) | mindestens **zwei BMB-Dienste**, davon einer mit **Datenfluss über das Bildungsportal** |
| 4 | **ADR** | [Dokumentationsskript]({{% relref "/00-documentation/processing-register-adr" %}}) | genau **ein** ADR zur Frage unten |

### Teil 3: Verarbeitungsverzeichnis

- Mindestens **zwei** Verarbeitungstätigkeiten zu BMB-Diensten, z. B. *Digitale Prüfungsumgebung (Next-Exam)* (aus der Dokumentationsaufgabe), *Identitäten aus ID Push im lokalen AD*, *MDM und Technischer Kinderschutz der Geräteinitiative*, *Anmeldung an Microsoft 365 bzw. eduvidual über das Bildungsportal*.
- Mindestens ein Eintrag zeigt den **Datenfluss über das Bildungsportal** als Mermaid-Diagramm (Quelle → Bildungsportal → Ziel, Datenkategorien an den Pfeilen), wie in der [Theorie]({{% relref "theory" %}}#3-datenfluss-über-das-bildungsportal).
- Jeder Eintrag nach der Vorlage im Dokumentationsskript, mit Verantwortlichem (mit Begründung, wo unsicher: „mit der bzw. dem Datenschutzbeauftragten zu klären“), Rechtsgrundlage mit Quelle im RIS, Empfängern, Löschfrist und TOM mit Verweis auf Runbook bzw. Änderungsprotokoll.

### Teil 4: ADR

> **ADR-001: Welches lokale Verzeichnis beschreibt ID Push an unserer Schule: AD DS oder Samba AD / OpenLDAP?**

- **Kontext:** Mittelschule Musterstadt, Betreuung durch zwei Lehrende, Schul-PCs im EDV-Raum, Geräte der Geräteinitiative, Anmeldung über das Bildungsportal.
- **Optionen:** mindestens **AD DS** (Windows Server) und **Samba AD oder OpenLDAP**. Für jede Option: Unterstützt ID Push sie (mit **Quelle**, sonst als offene Frage kennzeichnen)? Lizenzkosten (Server, Zugriffslizenzen), Aufwand im Betrieb, Abhängigkeit vom Hersteller, Gruppenrichtlinien für die Schul-PCs, eure Erfahrungen aus den Kapiteln 4 und 5.
- **Entscheidung** mit Begründung, **Folgen** inklusive Auswirkung auf das Verarbeitungsverzeichnis.
- **Status** `vorgeschlagen` ist zulässig, wenn eine Frage (z. B. die Unterstützung durch ID Push) nicht geklärt werden konnte. Dann gehört die offene Frage als Folgeaufgabe in den ADR.

## Ablage im Portfolio

```text
06-it-security-data-protection/
├── README.md                    # Überblick: Szenario, Inhaltsverzeichnis mit Links auf alle Teile
├── verarbeitungsverzeichnis.md  # Teil 3 (enthält den Eintrag aus der Dokumentationsaufgabe)
├── adr-001-id-push-verzeichnis.md   # Teil 4
├── sicherheitspruefung.md       # Ergebnis der Sicherheitsprüfung (optional, empfohlen)
└── assets/
```

Teile 1 und 2 bleiben in ihren Ordnern (`04-server-administration/`, `05-client-mobile-device-management/`) und werden in `README.md` verlinkt. Branch `capstone`, Pull Request auf `main`.

## Bewertung

| Kriterium | Worauf geachtet wird |
|---|---|
| Technische Korrektheit | Runbook und Änderungsprotokoll stimmen mit dem Labor überein, Datenflüsse sind technisch richtig beschrieben |
| Vollständigkeit | alle vier Teile, mindestens zwei BMB-Dienste, ein Datenfluss-Diagramm, ein ADR mit mindestens zwei Optionen |
| Dokumentationsqualität | Vorlagen eingehalten, Teile verweisen aufeinander, Quellen (RIS, BMB, Herstellerdokumentation) mit Datum |
| Reflexion im Schulkontext | Verantwortlichkeiten, Daten Minderjähriger, Betrieb durch ein kleines Lehrenden-Team, offene Fragen ehrlich benannt |

{{% callout style="info" title="Hinweis zur Zusammenarbeit" %}}
Das Rollen-Runbook ist eine Teamarbeit, alle anderen Teile schreibst du **selbst**. Verwendest du KI-Werkzeuge, kennzeichne das und prüfe jede Rechtsquelle selbst im RIS.
{{% /callout %}}
