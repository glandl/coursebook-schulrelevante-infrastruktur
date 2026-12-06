+++
title = "Sicherheit und Datenschutz"
weight = 80
+++

{{% callout style="warning" title="Keine Rechtsberatung" %}}
Dieser Abschnitt gibt eine technische Orientierung. Rechtliche Fragen klärt die Schule mit der bzw. dem Datenschutzbeauftragten, der Bildungsdirektion und dem Schulerhalter.
{{% /callout %}}

Dieses Kapitel **ist** das Sicherheitskapitel. Hier steht deshalb nur, was über die [Theorie]({{% relref "theory" %}}) und die [Sicherheitsprüfung]({{% relref "security-review" %}}) hinaus für den Alltag eines Lehrenden-Teams wichtig ist.

## Das Wichtigste in Kürze

| Thema | Maßnahme |
|---|---|
| **Prüfungsnetz** | Next-Exam braucht ein Netz ohne Client-Isolation. Dieses Netz ist **nur** für Prüfungen da: eigenes VLAN oder eigenes WLAN, das außerhalb von Prüfungen abgeschaltet ist, kein Zugang zum Verwaltungsnetz. |
| **Lehrer-Laptop bei Prüfungen** | Auf ihm liegen alle Abgaben. Festplattenverschlüsselung, Bildschirmsperre, Sicherung der Abgaben unmittelbar nach der Prüfung. |
| **Versionen** | Lehrer- und Schüler-App in derselben, von der Schule freigegebenen Version, verteilt über das MDM. Kein Update am Prüfungstag. |
| **Checklisten pflegen** | Eine Sicherheits-Checkliste ist nie fertig. Nach jedem Vorfall und mindestens jährlich überarbeiten, mit Änderungsprotokoll. |
| **Berechtigungen nach Gruppen** | Rechte immer an Gruppen (`GG-Klasse-1A`), nie an einzelne Personen. Dann pflegt das Skript (oder ID Push) die Mitgliedschaft, und niemand vergisst, Rechte beim Klassenwechsel zu entziehen. |
| **Vorfälle** | Wer bei einem Sicherheitsvorfall (verlorenes Gerät, geknacktes Konto) wen informiert, steht schriftlich fest. An Bundesschulen sind das **Referat für IT-Systembetreuung** der Bildungsdirektion und die bzw. der **Datenschutzbeauftragte umgehend** zu informieren (Rundschreiben 29/2024). Eine Verletzung des Schutzes personenbezogener Daten ist der Datenschutzbehörde in der Regel binnen 72 Stunden zu melden (Art. 33 DSGVO). |

## Datenschutz im Schulkontext

- **Prüfungsdaten** sind Leistungsdaten Minderjähriger: Zugriff nur für die prüfende Lehrperson und die Schulleitung, Aufbewahrung nach den schulrechtlichen Fristen, Bildschirmabbilder nicht länger als nötig.
- **Verarbeitungsverzeichnis lebt:** Jeder neue BMB-Dienst, jede neue Partner-App im Bildungsportal und jede neue MDM-Einstellung ist ein Anlass, das Verzeichnis zu prüfen.
- **Kinderschutz-Entscheidungen der Eltern** bleiben vertraulich (siehe [Kapitel 5]({{% relref "/05-client-mobile-device-management/security" %}})).
- **Kurs-Labor:** Nach dem Kurs werden der Intune-Testmandant, die Konten aus der CSV-Datei und die Proxmox-Maschinen gelöscht. Im Portfolio stehen nur erfundene Namen.
