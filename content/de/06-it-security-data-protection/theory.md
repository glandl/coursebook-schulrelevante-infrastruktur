+++
title = "Theorie"
weight = 20
+++

{{% callout style="warning" title="Keine Rechtsberatung" %}}
Diese Seite gibt einen Überblick für das IT-Team einer Schule. Sie ist **keine Rechtsberatung** und ersetzt nicht den Rechtstext. Maßgeblich ist die **geltende Fassung im RIS** ([ris.bka.gv.at](https://www.ris.bka.gv.at)) und die Vorgaben von BMB, Bildungsdirektion und Schulerhalter. Angaben mit **(ungeprüft)** sind in den Primärquellen noch nicht bestätigt. Die Rechtsprüfung dieser Seite steht aus.
{{% /callout %}}

## 1. Der rechtliche Rahmen

| Quelle | Ebene | Was sie für das IT-Team bedeutet |
|---|---|---|
| **DSGVO** | EU-Verordnung | Grundsätze (Art. 5), Rechtsgrundlage (Art. 6), Verarbeitungsverzeichnis (Art. 30), Sicherheit der Verarbeitung (Art. 32), Datenschutz-Folgenabschätzung bei hohem Risiko (Art. 35) |
| **Datenschutzgesetz (DSG)** | österreichisches Bundesgesetz | ergänzt die DSGVO; Aufsicht durch die [Datenschutzbehörde](https://www.dsb.gv.at) |
| **Schulunterrichts-Digitalisierungs-Gesetz (SchDigiG)** | Bundesgesetz, BGBl. I Nr. 9/2021 | Geräteinitiative „Digitales Lernen“: Geräte, Eigenanteil, **sichere Einbindung in die IT-Infrastruktur der Schule** zur Sicherheit der Verarbeitung nach Art. 32 DSGVO (in der Praxis: MDM) |
| **IKT-Schulverordnung (IKT-SchulVO)** | Verordnung, BGBl. II Nr. 382/2021, mehrfach geändert | Einsatz von IKT an Schulen; **§ 6** ist die Grundlage für das Identitätsmanagement im Bildungsportal (laut Rundschreiben 12/2023 und 1/2024) |
| **Rundschreiben 12/2023** | Erlass des BMB | „Identitätsmanagement und SingleSignOn gemäß § 6 IKT-Schulverordnung“: Bildungsportal als zentrale Anmeldung, Single Sign-on für Fachanwendungen |
| **Rundschreiben 29/2024** | Erlass des BMB an alle Bildungsdirektionen, gilt für **Bundesschulen**, Rechtsgrundlage IKT-Schulverordnung | IT-Standardisierung, **Vorgaben zur IT-Dokumentation**, IT-Sicherheitskonzept, Zustimmung der Bildungsdirektion zu IT-Beschaffungen, Vorgehen bei Sicherheitsvorfällen (siehe Abschnitt 6) |
| **Schulunterrichtsgesetz (SchUG)**, **Leistungsbeurteilungsverordnung (LBVO)** | Gesetz, Verordnung | Rahmen für Prüfungen und Leistungsfeststellung, auch digital (für die DPU relevant) |

Die Paragrafen ändern sich: Zitiere im Portfolio immer **mit Fassung** („IKT-SchulVO, § 6, Fassung vom …“) und mit Link auf das RIS.

Hinweis zu den Nachbarländern: In Deutschland regeln die Schulgesetze und Landesdatenschutzgesetze der Länder die Verarbeitung an Schulen, in der Schweiz das Datenschutzgesetz (DSG) des Bundes und kantonales Recht. Eine zentrale Identität wie das Bildungsportal gibt es dort nicht in dieser Form.

## 2. Wer ist verantwortlich?

Die schwierigste Frage im Verarbeitungsverzeichnis ist oft die erste: **Wer ist Verantwortlicher** im Sinn der DSGVO? Bei den BMB-Diensten teilt sich das auf. Eine **Arbeitshypothese**, die ihr mit der bzw. dem Datenschutzbeauftragten prüfen müsst **(ungeprüft)**:

| Verarbeitung | Wahrscheinlich verantwortlich | Warum |
|---|---|---|
| Bildungsportal, Datenverbund Schulen | BMB | betreibt die zentrale Identität |
| Konten im **lokalen AD** (per Skript oder ID Push) | Schule bzw. Schulerhalter | das lokale Verzeichnis wird von der Schule betrieben |
| MDM der Geräteinitiative, Technischer Kinderschutz | je nach Vertrag Schule, Schulerhalter oder Bund | hängt davon ab, wer das MDM bereitstellt |
| Next-Exam-Prüfung | Schule (Schulleitung) | die Schule führt die Prüfung durch |

Für das IT-Team ist wichtig: **Jede** dieser Verarbeitungen braucht einen Eintrag im Verarbeitungsverzeichnis von jemandem. Für die eigenen (lokales AD, Prüfungen, lokale Protokolle) schreibt ihn die Schule.

## 3. Datenfluss über das Bildungsportal

Für das Verarbeitungsverzeichnis reicht „Wir nutzen das Bildungsportal“ nicht. Es muss klar sein, **welche Daten wohin fließen**. Beispiel für eine Schule, die ID Push nutzt:

```mermaid
flowchart LR
    SV["Schulverwaltung"] -- "Name, Klasse, Rolle" --> DV["Datenverbund Schulen"]
    DV --> BIP["Bildungsportal"]
    BIP -- "Benutzername, Name, Rolle,<br/>Klasse, Anmeldedaten" --> CL["ID-Push-Client<br/>(Server der Schule)"]
    CL -- "LDAP" --> AD["Lokales AD"]
    AD --> LOG["Anmeldeprotokolle,<br/>Freigaben, Drucker"]
```

Jeder Pfeil ist eine Frage für das Verzeichnis: Welche Datenkategorien? Wer ist Empfänger? Verlassen Daten die EU? Wie lange bleiben sie im Ziel? Welche technischen Maßnahmen schützen sie (TLS, Schlüssel, Rechte)?

## 4. Technischer Kinderschutz: die rechtliche Seite

Technisch ist der Kinderschutz eine MDM-Richtlinie (siehe [Kapitel 5]({{% relref "/05-client-mobile-device-management/theory" %}}#5-technischer-kinderschutz)). Rechtlich ist er eine **Entscheidung über ein Kind**:

- Der Kinderschutz ist auf den Geräten der Geräteinitiative **standardmäßig aktiv**. **Erziehungsberechtigte** können bestimmte Einstellungen im Bildungsportal **abschalten**, die Schule wird benachrichtigt (laut Elterninformation von BMB und OeAD).
- Die Schule **dokumentiert**, welche Geräte in welchem Zustand sind (Gerätegruppen, Änderungsprotokoll) und informiert die Lehrenden so weit, wie es für den Unterricht nötig ist, nicht mehr.
- Filterprotokolle (welche Seiten blockiert wurden) sind **personenbezogene Daten von Kindern**. Ob sie überhaupt anfallen, wer sie sehen darf und wann sie gelöscht werden, gehört ins Verarbeitungsverzeichnis.
- Der Kinderschutz ersetzt nicht die Aufsichtspflicht und nicht die Medienbildung (Fach *Digitale Grundbildung*).

## 5. Die Digitale Prüfungsumgebung (DPU)

Die **DPU** ist das Programm des BMB, mit dem Schulen Schularbeiten, Tests und Prüfungen auf **gesperrten Schülergeräten** durchführen. Die Software dazu ist **Next-Exam**: eine **Lehrer-App** und eine **Schüler-App**, frei verfügbar für Windows, macOS und Linux, Open Source. Die Schüler-App verbindet sich im **lokalen Netz** mit der Lehrer-App (über die angezeigte IP-Adresse und eine PIN). Die Lehrperson startet den Prüfungsmodus, verteilt die Angabe, sieht den Stand der Arbeiten und sammelt die Abgaben ein.

Was eine Schule für die DPU organisieren muss:

| Bereich | Fragen |
|---|---|
| **Geräte** | Auf welchen Geräten läuft die Schüler-App (Geräteinitiative, eigene Geräte)? Wer installiert und aktualisiert sie (MDM)? Welche Version ist freigegeben? |
| **Netz** | Schüler- und Lehrergerät müssen sich im lokalen Netz erreichen. Ein WLAN mit **Client-Isolation** (Standard in vielen Schul- und Gäste-WLANs) verhindert das. Eigenes Prüfungs-WLAN oder eigenes VLAN? |
| **Ausweichlösung** | Was passiert, wenn ein Gerät abstürzt oder der Akku leer ist? Wo liegt die letzte Sicherung der Arbeit? Ersatzgeräte, Papier? |
| **Datenschutz** | Welche Daten fallen an (Name, Abgaben, Bildschirmabbilder während der Prüfung, Protokolle)? Wo werden sie gespeichert, wie lange, wer sieht sie? |
| **Organisation** | Schulung der Lehrenden, Probeprüfung **vor** der ersten Schularbeit, Information der Eltern und Schüler |

Was Next-Exam auf dem Gerät tut, findet ihr im [Lab]({{% relref "lab" %}}) selbst heraus.

## 6. Standardisierung: wer entscheidet was

Damit die Bildungsdirektionen Schulen bei Störungen und Sicherheitsvorfällen schnell helfen können, hat das BMB mit dem **Rundschreiben 29/2024** („Neuerungen im Bereich IT-Standardisierung sowie IT-Beschaffungen; Vorgehen bei Security-Vorfall“, 13.10.2024) Maßnahmen für alle **Bundesschulen** angeordnet. Rechtsgrundlage ist die IKT-Schulverordnung.

| Wer | Aufgabe laut Rundschreiben |
|---|---|
| **Bildungsdirektion**, Referat für IT-Systembetreuung | gibt **Vorgaben zur Konfiguration** (insbesondere Server, Firewalls, Switches, Access Points, Azure-Mandant) und zu Architektur und Topologie vor, die „jedenfalls einzuhalten“ sind; gibt **Vorlagen** vor; muss bestimmten **Beschaffungen zustimmen**; kann die Dokumentation **verlangen**; wirkt beim Sicherheitskonzept mit |
| **Schule** (Schulleitung, IT-Manager/innen) | stellt den Betrieb der Kernkomponenten sicher (z. B. Garantie, Wartungsvertrag); führt eine **ausreichende Dokumentation** und prüft sie periodisch; hat ein **IT-Sicherheitskonzept**; meldet Sicherheitsvorfälle |
| **Schulerhalter** | entscheidet über die technische Ausgestaltung der IT-Infrastruktur |

**Zustimmung der Bildungsdirektion** braucht es insbesondere für: Serverhardware und USV-Anlagen, Netzwerkkomponenten (Switches, Access Points, Firewalls), *Infrastructure as a Service* und IT-Dienstleistungs- oder Betreuungsverträge über mehr als ein Jahr. Kleinbeschaffungen wie Tastaturen oder Monitore nicht.

**Dokumentation:** Die Beilage „Vorgaben zur IT-Dokumentation (Version 1.0)“ gibt die Gliederung vor: **1 Allgemein** (Schulkennzahl, Kontakte, Domänennamen, MDM-Gerätetyp), **2 Netzwerk** (Raumplan mit Verkabelung, Firewall/Router, VLANs, Provider, Topologie, Portbelegung), **3 Domänendienste** (je Dienst ausführender Server und Software, u. a. Anmeldedienst, DHCP, DNS, Druckerserver, AD-Gruppenrichtlinien, Skripte), **4 Hardwaretypen** (je Gerät IP, Raum, Modell und der **Aufbewahrungsort** der Zugangsdaten, nie die Zugangsdaten selbst). Zugriff haben die IT-Manager/innen, je nach Zuständigkeit die IT-Systembetreuung und im Anlassfall die Schulleitung. Eure [Hausaufgabe 5]({{% relref "/05-client-mobile-device-management/homework" %}}) ist ein Entwurf genau dieser Dokumentation.

**IT-Sicherheitskonzept** (mindestens): **Mehrfaktor-Anmeldung** für alle privilegierten Zugänge, die aus dem Internet erreichbar sind; **Hardware-Firewall und Webfilter** gegen Schadsoftware und ungeeignete Inhalte; **Datensicherung** der für den Schulalltag nötigen Systeme am Standort. Die zweite Beilage des Rundschreibens („Vorgaben zum IT-Sicherheitskonzept“) präzisiert das **(ungeprüft:** Inhalt der Beilage noch nicht ausgewertet).

**Sicherheitsvorfall:** Ein Vorfall liegt vor, wenn unautorisiert auf ein IT-System zugegriffen wurde oder Vertraulichkeit, Verfügbarkeit oder Integrität von Daten, Diensten oder Systemen beeinträchtigt ist. Dann sind das **Referat für IT-Systembetreuung** und die bzw. der **Datenschutzbeauftragte umgehend** zu informieren. Unabhängig davon gilt die Meldepflicht an die Datenschutzbehörde nach Art. 33 DSGVO.

{{% callout style="info" title="Pflichtschulen" %}}
Das Rundschreiben richtet sich an **Bundesschulen** (AHS, BMHS). Für Pflichtschulen (z. B. Mittelschulen) ist der Schulerhalter meist die Gemeinde, und es können Vorgaben des Landes gelten. Die Gliederung der IT-Dokumentation ist auch dort gute Praxis. Welche Vorgaben gelten, klärt die Schule mit Bildungsdirektion und Schulerhalter.
{{% /callout %}}
