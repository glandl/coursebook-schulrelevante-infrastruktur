+++
title = "Lab: Next-Exam in Paaren"
weight = 30
+++

**Wann:** 14.12.2026, 09:55–10:45 · **Wo:** am eigenen Laptop, im WLAN der Lehrperson · **Wer:** in Paaren

{{% callout style="warning" title="Status: ungeprüft" %}}
Der Ablauf wurde mit Next-Exam **2.1.3** geplant, aber noch nicht im Kurs-WLAN getestet. Menünamen können abweichen. Maßgeblich ist das [Handbuch von Next-Exam](https://bildungsportal.github.io/next-exam/). *Getestet am: offen.*
{{% /callout %}}

## Ziel

Ihr erlebt eine digitale Prüfung **von beiden Seiten**: einmal als Lehrperson, die eine Prüfung erstellt, sperrt, überwacht, einsammelt und zurückgibt, und einmal als Schülerin oder Schüler, deren Gerät gesperrt wird. Der Schwerpunkt liegt auf der **Lehrer-App**, denn die bedient später das IT-Team gemeinsam mit den Lehrenden.

## Vorbereitung (zu Hause)

- [ ] **Next-Exam Teacher** und **Next-Exam Student** in Version **2.1.3** installiert ([next-exam.at](https://next-exam.at) bzw. die [Releases auf GitHub](https://github.com/Bildungsportal/next-exam/releases)). Beide Apps auf **demselben** Laptop, weil ihr die Rollen tauscht.
- [ ] Beide Apps **einmal gestartet**. Windows: Firewall-Abfrage für **private Netzwerke** erlauben. macOS: Berechtigungen für Bildschirmaufnahme und Bedienungshilfen zulassen, wenn die App danach fragt.
- [ ] Laptop geladen, Ladegerät dabei.

## Aufbau im Raum

Die Lehrperson betreibt ein eigenes **WLAN ohne Client-Isolation** (Reiserouter): Name und Kennwort stehen an der Tafel. Nur in diesem WLAN finden sich die Apps. Das Uni-WLAN trennt Geräte voneinander und funktioniert für Next-Exam **nicht**. Das ist auch die wichtigste Lehre für eine Schule (siehe [Theorie]({{% relref "theory" %}}#5-die-digitale-prüfungsumgebung-dpu)).

## Ablauf

| Zeit | Dauer | Schritt |
|---|---|---|
| 09:55 | 5 min | Ins Prüfungs-WLAN, Paare bilden, Rollen A (Lehrperson) und B (Schüler) festlegen |
| 10:00 | 15 min | **Runde 1:** A prüft B |
| 10:15 | 15 min | **Runde 2:** Rollen tauschen, B prüft A |
| 10:30 | 15 min | Diskussion im Plenum |

### Eine Runde (je 15 min)

**Lehrperson (Lehrer-App):**

1. Neue Prüfung anlegen, einen Namen vergeben (z. B. `Test-BMB-Paar07`).
2. Einen **Prüfungsmodus** wählen, z. B. den eingebauten Texteditor. Andere Modi (z. B. Mathematik, Webseiten) nur ansehen.
3. Die **Angabe** hinterlegen (eigene Aufgabe oder die Beispielaufgabe unten).
4. Die App zeigt **IP-Adresse** und **PIN**. Diese der Partnerin bzw. dem Partner sagen.
5. Sobald B verbunden ist: **Prüfungsmodus starten** (Gerät sperren).
6. Während B arbeitet: Ansicht der verbundenen Geräte beobachten. Was sieht die Lehrperson vom Gerät der Schülerin? Wie oft wird aktualisiert?
7. Nach 5–7 Minuten: **Abgaben einsammeln**, Prüfungsmodus beenden.
8. Abgabe öffnen, einen Kommentar schreiben und die korrigierte Arbeit an B **zurückgeben**. **(ungeprüft:** Name und Ort der Rückgabe-Funktion in 2.1.3.) Wo liegen die eingesammelten Dateien auf dem Lehrer-Laptop?

**Schüler (Schüler-App):**

1. Namen eingeben, IP-Adresse und PIN der Lehrer-App eingeben, verbinden. **Findet die App die Lehrer-App nicht automatisch** (z. B. weil sich ein anderes Paar meldet), die **IP-Adresse von Hand** eingeben.
2. Prüfungsmodus erleben: Was geht noch (anderes Fenster, Browser, Tastenkürzel wie `Alt`+`Tab`, Kopieren)?
3. Die Aufgabe bearbeiten.
4. Nach dem Einsammeln: Was zeigt die Schüler-App, ist das Gerät wieder frei?

### Beispielaufgabe

> **Kurztest: BMB-Dienste (5 Minuten)**
> 1. Nenne die Glieder der Identitätskette vom Datenverbund Schulen bis zum Schul-PC.
> 2. Wer kann den Technischen Kinderschutz auf einem Gerät der Geräteinitiative abschalten, und wo?
> 3. Warum braucht ein Schülergerät der Geräteinitiative ein MDM und keine Gruppenrichtlinie?

Erfindet gerne eine eigene, kurze Aufgabe aus eurem Fach.

## Diskussion (15 min, Plenum)

1. **Was hat die App mit dem Laptop gemacht?** Vollbild, gesperrte Tastenkürzel, andere Programme, Zwischenablage, Netzwerkzugriff. Was davon braucht Administrator-Rechte, was nicht? Was bleibt nach der Prüfung zurück?
2. **Was sieht die Lehrperson?** Bildschirmabbilder, Status, Abgaben. Ist das verhältnismäßig für eine Schularbeit?
3. **Was muss eine DPU-Schule organisieren?** WLAN ohne Client-Isolation oder eigenes Prüfungsnetz, freigegebene Version auf allen Geräten (MDM), Ausweichlösung, Probeprüfung, Information der Eltern.
4. **Verarbeitungsverzeichnis:** Welche Daten fallen an, wo liegen sie, wie lange? Das ist eure [Dokumentationsaufgabe]({{% relref "documentation" %}}).

## Ausweichlösung

Funktioniert das WLAN nicht oder fehlt die Installation: Die Lehrperson startet die **Lehrer-App** auf `10.50.13.19` im Proxmox-Labor, die **Schüler-App** läuft auf den beiden **Testclients**. Ihr bedient beides über die Proxmox-Konsole, je ein Paar nach dem anderen, die anderen schauen am Beamer zu.

## Stolpersteine

| Problem | Ursache / Abhilfe |
|---|---|
| Schüler-App findet die Lehrer-App nicht | falsches WLAN; Firewall blockiert (Windows: Netzwerk als *Privat* einstufen); IP-Adresse von Hand eingeben |
| Falsches Paar verbunden | Automatische Suche findet mehrere Lehrer-Apps: Prüfungsnamen eindeutig wählen, IP-Adresse von Hand |
| Verschiedene Versionen | Lehrer- und Schüler-App müssen zusammenpassen; beide in 2.1.3 installieren |
| macOS sperrt nicht vollständig | Berechtigungen (Bildschirmaufnahme, Bedienungshilfen) in den Systemeinstellungen prüfen |
