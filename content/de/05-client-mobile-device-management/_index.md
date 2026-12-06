+++
title = "Client- & Mobile Device Management"
type = "chapter"
weight = 5
+++

**Einheit:** 07.12.2026 · **Dokumentationstechnik:** [Änderungsprotokolle für Geräterichtlinien]({{% relref "/00-documentation/change-logs" %}}) · **Abgabe Dokumentationsaufgabe und Hausaufgabe:** 13.12.2026

In Kapitel 4 habt ihr ein Active Directory und eine Samba-Domäne gebaut und die Testclients aufgenommen. An einer österreichischen Schule kommen die Konten darin aber meist **nicht** von Hand hinein: Sie entstehen zentral beim Bund und werden über das **Bildungsportal** und **ID Push** in das lokale Verzeichnis der Schule geschrieben. Und die Geräte, die diese Konten benutzen, sind oft **Geräte der Geräteinitiative „Digitales Lernen“**, die die Schule mit einem **Mobile Device Management (MDM)** verwalten muss, inklusive **Technischem Kinderschutz**.

Dieses Kapitel betrachtet beides aus der Sicht des **IT-Teams einer Schule**: Wie sind die BMB-Dienste verdrahtet, wer betreibt was, und was bleibt für die Schule zu tun?

1. **Identität:** Datenverbund Schulen → Bildungsportal → ID Push → lokales Verzeichnis → Microsoft 365 und eduvidual.
2. **Geräte:** Gruppenrichtlinien (GPO) auf den Testclients aus Kapitel 4, dann dieselben Einstellungen in **Intune** (live) und als Vergleich in der Linux-Welt.

Ihr arbeitet wieder im **Proxmox-Labor** aus Kapitel 4 (Browser genügt). Die Domänen `win.schule.lan` und `linux.schule.lan` müssen laufen.

{{% callout style="info" title="Die Lehrenden-Sicht" %}}
Wie sich Lehrende und Schüler im Bildungsportal anmelden und was sie dort finden, steht beim BMB unter [bildung.gv.at](https://www.bildung.gv.at). Hier geht es um das, was **dahinter** passiert.
{{% /callout %}}

## Ablauf der Einheit (07.12.2026, 08:45–13:00)

| Uhrzeit | Dauer | Inhalt |
|---|---|---|
| 08:45–09:00 | 15 min | Brücke: „Euer AD vom 23.11. ist das Verzeichnis, in das ID Push schreibt.“ Startcheck der Domänencontroller |
| 09:00–09:40 | 40 min | [Theorie]({{% relref "theory" %}}): die Identitätskette, Rundschreiben 12/2023 |
| 09:40–09:55 | 15 min | Pause |
| 09:55–10:55 | 60 min | [Lab Teil 1 und 2]({{% relref "lab" %}}): simulierter ID Push (CSV-Import), Gruppenrichtlinien inkl. Technischem Kinderschutz auf GPO-Art |
| 10:55–11:10 | 15 min | Pause |
| 11:10–11:55 | 45 min | Theorie Geräteinitiative und MDM-Pflicht, [Lab Teil 3]({{% relref "lab" %}}#teil-3-intune-live): Intune-Testmandant live (Kinderschutz-Richtlinie als Beispiel) |
| 11:55–12:20 | 25 min | [Linux-Gegenstück]({{% relref "linux" %}}): Vergleich und Leseliste |
| 12:20–12:45 | 25 min | Abschluss, [Dokumentationsaufgabe]({{% relref "documentation" %}}) und [Hausaufgabe]({{% relref "homework" %}}) |
| 12:45–13:00 | 15 min | Puffer (Rückstand im Lab, Fragen) |

Summe: 255 min inklusive zwei Pausen.

## Was abgegeben wird

- **Dokumentationsaufgabe** (Pflicht, Portfolio): Änderungsprotokoll der Gruppenrichtlinie eures Teams, Abgabe **13.12.2026**. Siehe [Dokumentationsaufgabe]({{% relref "documentation" %}}).
- **Hausaufgabe** (benotet): Technischer Kinderschutz für eine 5. Schulstufe, Abgabe **13.12.2026**. Siehe [Hausaufgabe]({{% relref "homework" %}}).

Beides fließt in die [Capstone-Fallstudie]({{% relref "/06-it-security-data-protection/capstone" %}}) in Einheit 6 ein.

{{% pages display="tree" levels="1" %}}
