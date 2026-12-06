+++
title = "Dokumentationsaufgabe"
weight = 50
+++

{{% callout style="info" title="Technik" %}}
Lies zuerst im Dokumentationsskript: [Änderungsprotokolle für Geräterichtlinien]({{% relref "/00-documentation/change-logs" %}}). Für die Matrix: [VLAN- und Berechtigungsmatrizen]({{% relref "/00-documentation/vlan-permission-matrices" %}}).
{{% /callout %}}

{{% callout style="warning" title="Pflicht" %}}
Die Dokumentationsaufgabe ist ein **Pflicht-Eintrag im Portfolio** und Teil der [Capstone-Fallstudie]({{% relref "/06-it-security-data-protection/capstone" %}}). Abgabe: **13.12.2026**, zusammen mit der Hausaufgabe.
{{% /callout %}}

## Aufgabe in dieser Einheit

Dokumentiere das **Berechtigungskonzept**, das dein Team im [Lab]({{% relref "lab" %}}) auf seinem Server umgesetzt hat, und **jede Änderung** daran. Das Team darf Matrix und Einträge gemeinsam schreiben, jede Person gibt sie ab und ergänzt einen **persönlichen** Abschnitt.

**Ablage:** `05-client-mobile-device-management/berechtigungen.md` (Matrix und Tests) und `05-client-mobile-device-management/changelog.md` (Änderungsprotokoll), Screenshots in `assets/`, Branch `einheit-05`, Abgabe per Pull Request.

## Inhalt

### `berechtigungen.md`

1. **Berechtigungsmatrix** für alle Ressourcen eures Servers (Ordner, Freigaben, Drucker) und alle Gruppen, so wie sie **tatsächlich** eingerichtet sind. Weicht etwas von der Matrix im Lab ab, steht der Grund dabei.
2. **Freigabe und NTFS getrennt:** je Freigabe die Freigabeberechtigungen (`Get-SmbShareAccess`) und die NTFS-Berechtigungen (`icacls`) als Text.
3. **Testergebnisse** aus Lab 2.4 als Tabelle: Konto, Test, erwartet, tatsächlich. Dazu das Experiment aus 2.5 mit einem Satz Erklärung.
4. Mindestens ein Screenshot von *Effektiver Zugriff* für den Abgabeordner (mit Alternativtext).

### `changelog.md`

Ein Eintrag **pro Änderung**, nummeriert `BR-T<Team>-01`, `-02`, … (z. B. `BR-T4-03`), mindestens fünf:

- Konten und Gruppen per Skript angelegt (Team 3; die anderen Teams verweisen auf diesen Eintrag),
- NTFS-Berechtigungen `Klassen` und `1A`,
- Abgabeordner,
- Freigaben,
- Druckerberechtigungen (alter und neuer SDDL-Text),
- Gruppenrichtlinie für Laufwerk und Drucker,
- das Experiment aus 2.5 **und seine Rücknahme** als eigener Eintrag.

Jeder Eintrag nach der [Vorlage]({{% relref "/00-documentation/change-logs" %}}): Datum, Autor/in, betroffene Ressource und Gruppe, Anlass, **alter Zustand → neuer Zustand**, Risiko, Test, **Zurücknehmen** (kopierbarer Befehl), Ergebnis.

### Persönlich (ca. 100–150 Wörter)

Ein Kind wechselt zu Semester von der 1A in die 1B. Was musst du in eurem Konzept ändern, und was nicht? Was wäre anders, wenn ihr Berechtigungen an Personen statt an Gruppen vergeben hättet?

## Kontrollliste

- [ ] Matrix vollständig, Freigabe- und NTFS-Berechtigungen getrennt.
- [ ] Testergebnisse für Schülerin, Lehrerin und Verwaltung.
- [ ] Mindestens fünf Protokolleinträge, jeder mit Zurücknehmen.
- [ ] Keine Kennwörter, nur die erfundenen Konten aus `konten.csv`.
- [ ] Pull Request auf Branch `einheit-05` geöffnet.
