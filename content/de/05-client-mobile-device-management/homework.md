+++
title = "Hausaufgabe (benotet)"
weight = 70
+++

{{% callout style="warning" title="Hausaufgabe (benotet)" %}}
Abgabe per Pull Request im privaten Portfolio-Repository bis **13.12.2026**.
Umfang: ca. 2 Stunden, maximal 3 Stunden. Die Hausaufgabe wird zu Beginn von Einheit 6 besprochen und in der [Capstone-Fallstudie]({{% relref "/06-it-security-data-protection/capstone" %}}) überarbeitet.
{{% /callout %}}

## Szenario

Das *Gymnasium Musterstadt* (AHS, 800 Schüler, 70 Lehrende, bekannt aus Einheit 2) ist eine **Bundesschule**. Die Bildungsdirektion hat die Schule aufgefordert, ihre IT-Dokumentation nach den **„Vorgaben zur IT-Dokumentation“ des BMB** vorzulegen (Rundschreiben 29/2024, siehe [Quellen]({{% relref "sources" %}})). Bisher gibt es nur verstreute Notizen.

Ihr tut so, als wäre das **Proxmox-Labor** aus den Kapiteln 4 und 5 das Servernetz dieser Schule: Labor-VLAN 50, `10.50.13.0/24`, die Domänen `win.schule.lan` und `linux.schule.lan`, die Server der acht Rollenteams, die Testclients und die Berechtigungen aus dem Lab.

## Aufgabe

Schreibe einen **ersten Entwurf der Schul-IT-Dokumentation** mit den vier Abschnitten der BMB-Vorgaben. Werte, die es im Labor nicht gibt (Schulkennzahl, Kontakte, Provider, Räume), **erfindest** du und kennzeichnest sie mit *(erfunden)*. Werte, die du nicht kennst, kennzeichnest du mit *(offen)*.

### 1 Allgemein

Schulkennzahl, Schultyp, Schulbezeichnung, Schulwebsite, Kontakte (Direktion, IT-Manager/in, IT-Systembetreuer/in, Schulwart: nur Funktion und erfundene Daten), Domänennamen intern und extern, MDM-Gerätetyp (z. B. Intune für die Geräte der Geräteinitiative, laut Demo).

### 2 Netzwerk

- **Topologie** als Mermaid-Diagramm: Internet, Labor-Router, Proxmox-Host, Labor-VLAN, Server, Testclients.
- **VLAN-Tabelle:** ID, Bezeichnung, Netz, Maske, Gateway (im Labor ein VLAN; ergänze, welche VLANs eine echte Schule bräuchte, mit Verweis auf [Kapitel 3]({{% relref "/03-networking-2" %}})).
- **Firewall/Router:** was du über den Labor-Router weißt (Gateway, DNS-Weiterleitung, kein DHCP); der Rest *(offen)*.
- **Providerdaten:** *(erfunden)*, Zugangsdaten nur als **Aufbewahrungsort**.
- Raumplan und Portbelegung: im Labor virtuell; beschreibe in zwei Sätzen, was an einer echten Schule hier stehen müsste.

### 3 Domänendienste

- **Diensttabelle** wie im BMB-Beispiel: Dienst (Anmeldedienst, DHCP, DNS, Datenserver, Druckerserver, Web, Client-Verteilung, Fernzugriff), **ausführender Server**, **eingesetzte Software**, für **beide** Welten. Grundlage: die Teamtabelle in [Kapitel 4]({{% relref "/04-server-administration" %}}).
- **Kontobereitstellung:** Woher kommen die Konten (Skript aus dem Lab), was würde sich mit ID Push ändern, wie kämen sie in einen Microsoft-Mandanten? Nutze deine Beobachtungstabelle aus der [Demo]({{% relref "demo" %}}).
- **Berechtigungskonzept:** die Berechtigungsmatrix aus deiner [Dokumentationsaufgabe]({{% relref "documentation" %}}), erweitert um eine Zeile je Klasse und eine Zeile für eine Gruppe, die es an einer echten Schule zusätzlich bräuchte (z. B. Administration, Bibliothek).
- **Gruppenrichtlinien:** Name, Verknüpfung (OU), Zweck, je GPO ein Satz.
- Für deine **eigene Rolle** aus Kapitel 4: ein Verweis auf euer Rollen-Runbook.

### 4 Hardware

Tabelle nach dem BMB-Beispiel für mindestens **sechs** Systeme (Proxmox-Host, Labor-Router, drei Server, ein Testclient): Name, IP-Adresse/Maske, **Zugangsdaten nur als Aufbewahrungsort** (z. B. „Kennwortsafe der IT, Eintrag `srv-dc`“), Raum *(erfunden)*, Beschreibung, Hersteller und Modell (bei VMs: „virtuell, Proxmox“).

### Kurze Reflexion (ca. 150 Wörter)

Welche Angaben konntest du aus dem Labor **nicht** ableiten, und wer an einer echten Schule hätte sie? Was nützt diese Dokumentation der Bildungsdirektion bei einem Sicherheitsvorfall, und was nützt sie der Schule selbst?

## Abgabe im Portfolio

Ordner: `05-client-mobile-device-management/` im Portfolio-Repository.

```text
05-client-mobile-device-management/
├── berechtigungen.md      # Dokumentationsaufgabe
├── changelog.md           # Dokumentationsaufgabe
├── it-dokumentation.md    # Hausaufgabe: Abschnitte 1–4 und Reflexion
└── assets/
```

Branch `hausaufgabe-05`, Pull Request auf `main`. Das Feedback erhältst du als Kommentar im PR. Bewertung nach der [Rubrik]({{% relref "/rubric" %}}):

| Kriterium | Worauf geachtet wird |
|---|---|
| Technische Korrektheit | Werte stimmen mit dem Labor überein (Adressen, Domänen, Server, Software), Berechtigungskonzept passt zu den Tests |
| Vollständigkeit | alle vier Abschnitte der BMB-Vorgaben, Diensttabelle für beide Welten, mindestens sechs Systeme, erfundene und offene Werte gekennzeichnet |
| Dokumentationsqualität | Gliederung nach BMB-Vorgaben, Tabellen und Diagramm sauber, Verweise auf Runbook und Änderungsprotokoll |
| Reflexion im Schulkontext | **keine Kennwörter im Klartext**, keine echten Personendaten, Nutzen für Schule und Bildungsdirektion begründet |

{{% callout style="info" title="Hinweis zur Zusammenarbeit" %}}
Werte aus dem Labor dürft ihr im Team abgleichen. Geschrieben wird **individuell**. Verwendest du KI-Werkzeuge, kennzeichne das und prüfe jeden Wert gegen das Labor.
{{% /callout %}}
