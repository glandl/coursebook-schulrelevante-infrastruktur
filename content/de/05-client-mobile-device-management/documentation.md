+++
title = "Dokumentationsaufgabe"
weight = 50
+++

{{% callout style="info" title="Technik" %}}
Lies zuerst im Dokumentationsskript: [Änderungsprotokolle für Geräterichtlinien]({{% relref "/00-documentation/change-logs" %}})
{{% /callout %}}

{{% callout style="warning" title="Pflicht" %}}
Die Dokumentationsaufgabe ist ein **Pflicht-Eintrag im Portfolio** und Teil der [Capstone-Fallstudie]({{% relref "/06-it-security-data-protection/capstone" %}}). Abgabe: **13.12.2026**, zusammen mit der Hausaufgabe.
{{% /callout %}}

## Aufgabe in dieser Einheit

Führe ein **Änderungsprotokoll** für die Gruppenrichtlinie, die dein Team im [Lab, Teil 2]({{% relref "lab" %}}#teil-2-technischer-kinderschutz-auf-gpo-art) gesetzt hat. Jede Person gibt das Protokoll ab (das Team darf denselben Eintrag verwenden), dazu kommt ein **persönlicher** Abschnitt.

**Ablage:** `05-client-mobile-device-management/changelog.md`, Screenshots in `assets/`, Branch `einheit-05`, Abgabe per Pull Request.

## Inhalt

1. **Übersichtstabelle** am Anfang der Datei (Vorlage im Dokumentationsskript).
2. **Ein Eintrag pro Änderung**, mindestens zwei:
   - `RL-T<n>-01`: Die Richtlinie deines Teams wird eingeführt (z. B. `RL-T4-YouTube-eingeschraenkt`).
   - `RL-T<n>-02`: Die Richtlinie wird zurückgenommen (oder geändert), so wie im Lab getestet.

   Teams 3 und 7: `KS-01` (Richtlinie `KS-Geraete-5-Schulstufe` eingeführt) und ein zweiter Eintrag, z. B. ein ergänzter Wert.
3. Jeder Eintrag enthält: Datum, Autor/in, **betroffene Richtlinie und Organisationseinheit** (welche Rechner?), Anlass (Kinderschutz-Konzept), **alter Wert → neuer Wert** (Registry-Pfad), Risiko, **Test** (`gpresult`, `edge://policy`, Screenshot), **Rollback** (die Befehle aus dem Lab), Ergebnis.
4. **Vergleichstabelle GPO ↔ Intune** für eure Einstellung aus [Teil 3]({{% relref "lab" %}}#teil-3-intune-live).
5. **Persönlich** (ca. 100–150 Wörter): Was würde passieren, wenn diese Einstellung ohne Pilotgruppe auf alle Geräte der Schule ausgerollt würde? Wen müsstest du vorher informieren?

## Kontrollliste

- [ ] Übersichtstabelle und mindestens zwei Einträge.
- [ ] Alter und neuer Wert mit vollständigem Registry-Pfad.
- [ ] Test mit Ausgabe als Text, mindestens ein Screenshot mit Alternativtext.
- [ ] Rollback-Befehle kopierbar.
- [ ] Keine Kennwörter, nur erfundene Konten (`aberger4711`).
- [ ] Pull Request auf Branch `einheit-05` geöffnet.
