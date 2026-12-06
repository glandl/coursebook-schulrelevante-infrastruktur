+++
title = "Client- & Mobile Device Management"
type = "chapter"
weight = 5
+++

**Einheit:** 07.12.2026 · **Dokumentationstechnik:** [Änderungsprotokolle für Geräterichtlinien]({{% relref "/00-documentation/change-logs" %}}) · **Abgabe Dokumentationsaufgabe und Hausaufgabe:** 13.12.2026

In Kapitel 4 habt ihr Domänen, Freigaben und Drucker gebaut. Jetzt geht es um zwei Fragen, die jedes Lehrenden-Team an einer Schule beantworten muss:

1. **Wer darf was?** Lehrende ändern den Klassenordner, Schüler lesen ihn, Abgaben sehen nur die Lehrenden, die Verwaltung bleibt unter sich, und den Drucker im Lehrerzimmer benutzen nur Lehrende. Das ist ein **Berechtigungskonzept**, und ihr setzt es im Labor auf Ordnern, Freigaben und Druckern um.
2. **Woher kommen die Konten, und wie kommen sie auf die Geräte?** Konten kommen per Skript aus der Schulverwaltung oder, wenn die Schule es nutzt, über **ID Push** aus dem **Bildungsportal**. Sie kommen außerdem in einen **Microsoft-365- oder Google-Mandanten**. Die Geräte der Geräteinitiative werden mit einem **MDM** verwaltet, inklusive **Technischem Kinderschutz**.

Frage 1 ist **Lab**: Ihr arbeitet im **Proxmox-Labor** aus Kapitel 4 (Browser genügt). Frage 2 ist zum Teil Theorie und zum Teil **Demo**: ID Push, Cloud-Mandanten und Intune kann man im Kurs nicht selbst betreiben, die Lehrperson zeigt sie vor.

{{% callout style="info" title="Die Lehrenden-Sicht" %}}
Wie sich Lehrende und Schüler im Bildungsportal anmelden und was sie dort finden, steht beim BMB unter [bildung.gv.at](https://www.bildung.gv.at). Hier geht es um das, was **dahinter** passiert.
{{% /callout %}}

## Ablauf der Einheit (07.12.2026, 08:45–13:00)

| Uhrzeit | Dauer | Inhalt |
|---|---|---|
| 08:45–09:00 | 15 min | Brücke zu Kapitel 4, Startcheck der Domänencontroller |
| 09:00–09:35 | 35 min | [Theorie]({{% relref "theory" %}}): Identitätskette, ID Push als Option, Konten in Cloud-Mandanten, Berechtigungskonzept |
| 09:35–09:50 | 15 min | Pause |
| 09:50–10:05 | 15 min | [Lab Teil 1]({{% relref "lab" %}}#teil-1-konten-und-gruppen-per-skript): Team 3 legt Konten und Gruppen per Skript an, alle Teams planen ihre Berechtigungsmatrix |
| 10:05–11:05 | 60 min | [Lab Teil 2]({{% relref "lab" %}}#teil-2-berechtigungen-auf-ordnern-freigaben-und-druckern): Berechtigungen auf Ordnern, Freigaben und Druckern |
| 11:05–11:20 | 15 min | [Lab Teil 3]({{% relref "lab" %}}#teil-3-gruppenrichtlinie-verbindet-laufwerk-und-drucker): Gruppenrichtlinie verbindet Laufwerk und Drucker, Test am Testclient |
| 11:20–11:35 | 15 min | Pause |
| 11:35–12:20 | 45 min | [Demo]({{% relref "demo" %}}): ID Push, Konten in den Microsoft-Mandanten, Intune und Technischer Kinderschutz |
| 12:20–12:35 | 15 min | [Vergleich Linux-Welt und Google]({{% relref "linux" %}}) |
| 12:35–13:00 | 25 min | Abschluss, [Dokumentationsaufgabe]({{% relref "documentation" %}}) und [Hausaufgabe]({{% relref "homework" %}}) |

Summe: 255 min inklusive zwei Pausen.

## Was abgegeben wird

- **Dokumentationsaufgabe** (Pflicht, Portfolio): Berechtigungsmatrix und Änderungsprotokoll eurer Berechtigungen, Abgabe **13.12.2026**. Siehe [Dokumentationsaufgabe]({{% relref "documentation" %}}).
- **Hausaufgabe** (benotet): Entwurf der **Schul-IT-Dokumentation** nach den Vorgaben des BMB, Abgabe **13.12.2026**. Siehe [Hausaufgabe]({{% relref "homework" %}}).

Beides fließt in die [Capstone-Fallstudie]({{% relref "/06-it-security-data-protection/capstone" %}}) in Einheit 6 ein.

{{% pages display="tree" levels="1" %}}
