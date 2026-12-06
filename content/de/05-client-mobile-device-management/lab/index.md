+++
title = "Praxis-Lab: Berechtigungen"
weight = 30
+++

**Wann:** 07.12.2026, 09:50–11:20 · **Wo:** Proxmox-Labor aus [Kapitel 4]({{% relref "/04-server-administration" %}}), **eigener Windows-Server** jedes Rollenteams · **Wer:** die Rollenteams aus Kapitel 4

{{% callout style="warning" title="Status: ungeprüft" %}}
Die Befehle wurden noch **nicht** im Proxmox-Labor ausgeführt. *Geplant für:* Windows Server 2025 Evaluation, Windows 11 Enterprise Evaluation (Testclient), Debian 13 mit Samba aus den Debian-Paketen. *Getestet am: offen.*
{{% /callout %}}

## Überblick

| Teil | Dauer | Wer | Ergebnis |
|---|---|---|---|
| 1. Konten und Gruppen per Skript | 15 min | Team 3 führt aus, alle anderen planen ihre Berechtigungsmatrix | Klassen, Konten und Gruppen in beiden Domänen; Matrix auf Papier |
| 2. Berechtigungen auf Ordnern, Freigaben und Druckern | 60 min | jedes Team auf **seinem** Windows-Server | Freigaben `Klassen` und `Verwaltung`, Abgabeordner, Drucker `Lehrerzimmer` und `EDV-Raum`, getestet |
| 3. Gruppenrichtlinie verbindet Laufwerk und Drucker | 15 min | jedes Team (außer Team 7) | Laufwerk und Drucker erscheinen am Testclient |

**Voraussetzungen** (Startcheck um 08:45): Beide Domänencontroller antworten (siehe [Integration, Startcheck]({{% relref "/04-server-administration/integration" %}}#startcheck-um-0845-5-min)), der Windows-Testclient ist Mitglied von `win.schule.lan`. Läuft etwas nicht mehr, setzt die Lehrperson auf den Snapshot vom Ende der Einheit 23.11. zurück.

| Team | Server | Hinweis |
|---|---|---|
| 1, 4, 5, 6, 8 | `.10`, `.13`, `.14`, `.15`, `.17` | Mitglied der Domäne seit 23.11. |
| 2 | `.11` | Falls noch nicht in der Domäne: `Add-Computer -DomainName win.schule.lan -Restart` |
| 3 | `.12` (Domänencontroller) | Freigaben auf einem Domänencontroller macht man an einer Schule **nicht**. Im Labor ist es erlaubt, im Protokoll steht es als Abweichung. |
| 7 | `.16` | Nicht in der Domäne (Referenzrechner). Team 7 arbeitet mit **lokalen** Konten und Gruppen (Hinweis in Teil 2) und lässt Teil 3 aus. |

Die Teams 4 (Dateifreigaben) und 5 (Drucken) kennen sich aus Kapitel 4 am besten aus und helfen den anderen.

## Teil 1: Konten und Gruppen per Skript

Eine Schule **ohne ID Push** legt ihre Konten selbst an: Die Schulverwaltung exportiert eine Liste, ein Skript legt daraus Konten und Gruppen an. Genau das macht Team 3 jetzt in **beiden** Domänen. Wie ID Push diesen Schritt ersetzen würde, zeigt die Lehrperson in der [Demo]({{% relref "demo" %}}).

Die Lehrperson hat die Datei `konten.csv` auf beide Domänencontroller kopiert: `C:\Labor\konten.csv` auf `10.50.13.12` und `/srv/labor/konten.csv` auf `10.50.13.23`. Die vollständige Datei mit 38 erfundenen Konten (Klassen 1A, 1B, 2A, Lehrende, Verwaltung) gibt es hier zum Herunterladen: [konten.csv](konten.csv). So beginnt sie (Auszug, alle Namen erfunden):

```text
Benutzername;Vorname;Nachname;Rolle;Klasse
aberger4711;Anna;Berger;Schueler;1A
bhuber2093;Ben;Huber;Schueler;1A
cmayr5530;Clara;Mayr;Schueler;1B
lwinter8812;Lena;Winter;Lehrende;
mgruber3301;Maria;Gruber;Verwaltung;
```

**Konventionen:** `Benutzername` ist eindeutig und höchstens 20 Zeichen lang (passt als `sAMAccountName`). Lehrende landen in `OU=Lehrende`, Verwaltung in `OU=Verwaltung`, Schüler in `OU=<Klasse>,OU=Schueler`. Je Klasse eine Gruppe `GG-Klasse-<Klasse>`, dazu `GG-Lehrende`, `GG-Schueler` (aus Kapitel 4) und neu `GG-Verwaltung`.

{{% callout style="info" title="Startkennwort im Labor" %}}
Alle Konten bekommen dasselbe Startkennwort, im Labor **ohne** Zwang zum Ändern, weil ihr gleich mit diesen Konten testet. An einer Schule bekommt jede Person ein eigenes Startkennwort und muss es bei der ersten Anmeldung ändern.
{{% /callout %}}

### 1.1 Windows-Welt (Team 3, auf `10.50.13.12`, PowerShell als Administrator)

```powershell
$csv = Import-Csv C:\Labor\konten.csv -Delimiter ';'
$dom = "DC=win,DC=schule,DC=lan"
$pw  = Read-Host -AsSecureString "Startkennwort"

# OU und Gruppe für die Verwaltung, je Klasse eine OU und eine Gruppe
New-ADOrganizationalUnit -Name "Verwaltung" -Path $dom
New-ADGroup -Name "GG-Verwaltung" -GroupScope Global -Path "OU=Gruppen,$dom"
$klassen = $csv | Where-Object Rolle -eq 'Schueler' | Select-Object -ExpandProperty Klasse -Unique
foreach ($k in $klassen) {
    New-ADOrganizationalUnit -Name $k -Path "OU=Schueler,$dom"
    New-ADGroup -Name "GG-Klasse-$k" -GroupScope Global -Path "OU=Gruppen,$dom"
}

# Konten anlegen und in Gruppen aufnehmen
foreach ($p in $csv) {
    switch ($p.Rolle) {
        'Lehrende'   { $ou = "OU=Lehrende,$dom";                  $gruppe = 'GG-Lehrende' }
        'Verwaltung' { $ou = "OU=Verwaltung,$dom";                $gruppe = 'GG-Verwaltung' }
        default      { $ou = "OU=$($p.Klasse),OU=Schueler,$dom"; $gruppe = 'GG-Schueler' }
    }
    New-ADUser -Name $p.Benutzername -SamAccountName $p.Benutzername `
        -UserPrincipalName "$($p.Benutzername)@win.schule.lan" `
        -GivenName $p.Vorname -Surname $p.Nachname -DisplayName "$($p.Vorname) $($p.Nachname)" `
        -Path $ou -AccountPassword $pw -Enabled $true
    Add-ADGroupMember -Identity $gruppe -Members $p.Benutzername
    if ($p.Klasse) { Add-ADGroupMember -Identity "GG-Klasse-$($p.Klasse)" -Members $p.Benutzername }
}
```

### 1.2 Linux-Welt (Team 3, auf `10.50.13.23`, als root)

```bash
read -rsp "Startkennwort: " START_PW; echo
CSV=/srv/labor/konten.csv

samba-tool ou add "OU=Verwaltung"
samba-tool group add "GG-Verwaltung" --groupou="OU=Gruppen"
for k in $(tail -n +2 "$CSV" | awk -F';' '$4=="Schueler" {print $5}' | sort -u); do
    samba-tool ou add "OU=$k,OU=Schueler"
    samba-tool group add "GG-Klasse-$k" --groupou="OU=Gruppen"
done

tail -n +2 "$CSV" | while IFS=';' read -r user vor nach rolle klasse; do
    case "$rolle" in
        Lehrende)   ou="OU=Lehrende";             gruppe="GG-Lehrende" ;;
        Verwaltung) ou="OU=Verwaltung";           gruppe="GG-Verwaltung" ;;
        *)          ou="OU=$klasse,OU=Schueler";  gruppe="GG-Schueler" ;;
    esac
    samba-tool user add "$user" "$START_PW" --given-name="$vor" --surname="$nach" \
        --userou="$ou" < /dev/null
    samba-tool group addmembers "$gruppe" "$user" < /dev/null
    [ -n "$klasse" ] && samba-tool group addmembers "GG-Klasse-$klasse" "$user" < /dev/null
done
```

`< /dev/null` verhindert, dass `samba-tool` Zeilen der CSV-Datei als Eingabe liest. Die CSV-Datei braucht Unix-Zeilenenden.

**Abnahme:** `Get-ADGroupMember GG-Klasse-1A` bzw. `samba-tool group listmembers GG-Klasse-1A` zeigt `aberger4711` und `bhuber2093`.

### 1.3 Währenddessen: Matrix planen (alle anderen Teams)

Übertragt die Matrix in eure Notizen und überlegt **vor** dem Einrichten: Wo bleibt die Vererbung, wo wird sie unterbrochen? Wem gehören die Dateien im Abgabeordner?

| Ressource | `GG-Lehrende` | `GG-Klasse-1A` | `GG-Schueler` (alle) | `GG-Verwaltung` |
|---|---|---|---|---|
| Ordner `Klassen` (nur dieser Ordner) | Ändern | – | Lesen (nur Liste) | – |
| `Klassen\1A` | Ändern | Lesen, Ausführen | – | – |
| `Klassen\1A\Abgabe` | Ändern | Dateien ablegen, **nicht** auflisten | – | – |
| `Verwaltung` | – | – | – | Ändern |
| Drucker `Lehrerzimmer` | Drucken | – | – | Drucken |
| Drucker `EDV-Raum` | Drucken, Dokumente verwalten | Drucken | Drucken | Drucken |

## Teil 2: Berechtigungen auf Ordnern, Freigaben und Druckern

Meldet euch am **eigenen Windows-Server** über die Proxmox-Konsole als `WINSCHULE\Administrator` an und öffnet PowerShell als Administrator. Jeder Schritt kommt mit seinem **Zurücknehmen** ins [Änderungsprotokoll]({{% relref "documentation" %}}).

{{% callout style="info" title="Team 7: lokale Konten" %}}
`.16` ist nicht in der Domäne. Legt zuerst lokale Gruppen und Konten an und ersetzt in allen Befehlen `WINSCHULE\` durch den Rechnernamen von `.16`:
`New-LocalGroup GG-Lehrende`, ebenso `GG-Klasse-1A`, `GG-Schueler`, `GG-Verwaltung`; `New-LocalUser lehrer01 -Password (Read-Host -AsSecureString)`, `Add-LocalGroupMember GG-Lehrende lehrer01`; ebenso `schueler01` (in `GG-Klasse-1A` und `GG-Schueler`) und `verwaltung01` (in `GG-Verwaltung`).
{{% /callout %}}

### 2.1 Ordner und NTFS-Berechtigungen

```powershell
New-Item -ItemType Directory C:\Freigaben\Klassen\1A\Abgabe, C:\Freigaben\Verwaltung -Force

# Klassen: Vererbung von C:\ abschneiden, Grundrechte setzen
#   *S-1-5-18 = SYSTEM, *S-1-5-32-544 = Administratoren (sprachunabhängig)
icacls C:\Freigaben\Klassen /inheritance:r `
    /grant "*S-1-5-18:(OI)(CI)F" "*S-1-5-32-544:(OI)(CI)F" "WINSCHULE\GG-Lehrende:(OI)(CI)M" `
    /grant "WINSCHULE\GG-Schueler:RX"

# 1A: erbt von Klassen (Lehrende ändern), dazu liest die Klasse
icacls C:\Freigaben\Klassen\1A /grant "WINSCHULE\GG-Klasse-1A:(OI)(CI)RX"
```

`(OI)(CI)` heißt: gilt auch für Dateien und Unterordner. Ohne diese Angabe gilt ein Eintrag **nur für diesen Ordner**: Alle Schüler dürfen `Klassen` öffnen und die Klassenordner sehen, hinein dürfen sie nur in den eigenen.

**Abgabeordner:** Schüler legen Dateien hinein, sehen aber nicht, was andere abgegeben haben. Ihre eigene Datei dürfen sie als **Ersteller-Besitzer** weiter bearbeiten.

```powershell
#   *S-1-3-0 = ERSTELLER-BESITZER
icacls C:\Freigaben\Klassen\1A\Abgabe /inheritance:r `
    /grant "*S-1-5-18:(OI)(CI)F" "*S-1-5-32-544:(OI)(CI)F" "WINSCHULE\GG-Lehrende:(OI)(CI)M" `
    /grant "WINSCHULE\GG-Klasse-1A:(X,WD,RA,REA,S)" `
    /grant "*S-1-3-0:(OI)(CI)(IO)M"
```

`X,WD,RA,REA,S` = Ordner durchsuchen, Dateien erstellen, Attribute lesen, Synchronisieren. **Ohne** `RD` (Ordner auflisten) sieht die Klasse den Inhalt nicht.

**Verwaltung:**

```powershell
icacls C:\Freigaben\Verwaltung /inheritance:r `
    /grant "*S-1-5-18:(OI)(CI)F" "*S-1-5-32-544:(OI)(CI)F" "WINSCHULE\GG-Verwaltung:(OI)(CI)M"
```

**Prüfen:**

```powershell
icacls C:\Freigaben\Klassen\1A\Abgabe
(Get-Acl C:\Freigaben\Klassen\1A).Access |
    Format-Table IdentityReference, FileSystemRights, IsInherited -AutoSize
```

Dasselbe in der Oberfläche: Explorer → Rechtsklick → *Eigenschaften* → *Sicherheit* → *Erweitert*. Unter **Effektiver Zugriff** wählt ihr `aberger4711` und seht, was er in diesem Ordner darf. Schaut euch den Abgabeordner dort an.

**Zurücknehmen:** Ordner löschen (`Remove-Item C:\Freigaben -Recurse`), oder die Einträge mit `icacls <Ordner> /remove "WINSCHULE\<Gruppe>"` entfernen.

### 2.2 Freigaben

```powershell
New-SmbShare -Name Klassen -Path C:\Freigaben\Klassen -FolderEnumerationMode AccessBased `
    -FullAccess "WINSCHULE\Administrator" -ChangeAccess "WINSCHULE\GG-Lehrende", "WINSCHULE\GG-Schueler"
New-SmbShare -Name Verwaltung -Path C:\Freigaben\Verwaltung -FolderEnumerationMode AccessBased `
    -FullAccess "WINSCHULE\Administrator" -ChangeAccess "WINSCHULE\GG-Verwaltung"
Get-SmbShareAccess -Name Klassen
```

Die Freigabe erlaubt *Ändern*, die eigentliche Steuerung machen die NTFS-Berechtigungen. `-FolderEnumerationMode AccessBased` blendet Ordner aus, auf die man keinen Zugriff hat.

**Zurücknehmen:** `Remove-SmbShare -Name Klassen -Force` (der Ordner bleibt).

### 2.3 Drucker (virtuell)

Im Labor gibt es keinen echten Drucker. Ein Auftrag an den Anschluss `NUL:` verschwindet, Warteschlange und Berechtigungen funktionieren aber wie bei einem echten Gerät.

```powershell
Add-PrinterDriver -Name "Generic / Text Only"
Add-PrinterPort -Name "NUL:"
Add-Printer -Name Lehrerzimmer -DriverName "Generic / Text Only" -PortName "NUL:" -Shared -ShareName Lehrerzimmer
Add-Printer -Name EDV-Raum     -DriverName "Generic / Text Only" -PortName "NUL:" -Shared -ShareName EDV-Raum
```

Die Druckerberechtigungen setzt ihr in der **Oberfläche**: *Einstellungen* → *Bluetooth und Geräte* → *Drucker und Scanner* → Drucker → *Druckereigenschaften* → Registerkarte **Sicherheit**.

- `Lehrerzimmer`: Eintrag **Jeder** entfernen. `WINSCHULE\GG-Lehrende` und `WINSCHULE\GG-Verwaltung` mit **Drucken** hinzufügen.
- `EDV-Raum`: **Jeder** darf drucken (bleibt). `WINSCHULE\GG-Lehrende` zusätzlich **Dokumente verwalten**.

**Prüfen:** `Get-Printer -Name Lehrerzimmer -Full | Select-Object -ExpandProperty PermissionSDDL` zeigt die Berechtigungen als SDDL-Text. Schreibt den Text **vor** und **nach** der Änderung ins Protokoll: Mit `Set-Printer -Name Lehrerzimmer -PermissionSDDL "<Text>"` stellt ihr genau diesen Zustand wieder her. **Zurücknehmen:** alten SDDL-Text setzen, oder `Remove-Printer -Name Lehrerzimmer`.

### 2.4 Mit anderen Konten testen

Ihr testet **auf eurem eigenen Server** über die Freigaben, als wärt ihr jemand anderes. `runas` öffnet eine PowerShell mit einem anderen Konto:

```powershell
runas /user:WINSCHULE\aberger4711 powershell
```

In **diesem** Fenster (Schüler der 1A):

| Test | Befehl | Erwartet |
|---|---|---|
| Klassenordner lesen | `Get-ChildItem \\$env:COMPUTERNAME\Klassen\1A` | Inhalt wird angezeigt |
| Klassenordner schreiben | `New-Item \\$env:COMPUTERNAME\Klassen\1A\test.txt` | Zugriff verweigert |
| Abgabe ablegen | `"Meine Abgabe" \| Out-File \\$env:COMPUTERNAME\Klassen\1A\Abgabe\aberger.txt` | funktioniert |
| Abgaben anderer sehen | `Get-ChildItem \\$env:COMPUTERNAME\Klassen\1A\Abgabe` | Zugriff verweigert |
| Verwaltung | `Get-ChildItem \\$env:COMPUTERNAME\Verwaltung` | Zugriff verweigert |
| Drucker Lehrerzimmer | `"Test" \| Out-Printer -Name \\$env:COMPUTERNAME\Lehrerzimmer` | Zugriff verweigert |
| Drucker EDV-Raum | `"Test" \| Out-Printer -Name \\$env:COMPUTERNAME\EDV-Raum` | funktioniert |

Wiederholt die Tabelle als `WINSCHULE\lwinter8812` (Lehrerin: liest Abgaben, schreibt überall in `Klassen`, druckt im Lehrerzimmer, kommt nicht in die Verwaltung) und als `WINSCHULE\mgruber3301` (Verwaltung). Tragt die Ergebnisse in die Dokumentationsaufgabe ein.

### 2.5 Experiment: die strengere Berechtigung gewinnt

```powershell
Grant-SmbShareAccess -Name Klassen -AccountName "WINSCHULE\GG-Lehrende" -AccessRight Read -Force
```

Testet als `lwinter8812` erneut `New-Item \\$env:COMPUTERNAME\Klassen\1A\test.txt`. Über das Netz darf sie nicht mehr schreiben, obwohl NTFS *Ändern* erlaubt. **Zurücknehmen:** `Grant-SmbShareAccess -Name Klassen -AccountName "WINSCHULE\GG-Lehrende" -AccessRight Change -Force`.

### 2.6 Linux-Welt (optional)

Wer früher fertig ist, baut dasselbe auf dem eigenen Linux-Container. Anleitung und Vergleich: [Vergleich Linux-Welt]({{% relref "linux" %}}).

### 2.7 Stolpersteine

- `icacls` meldet, dass Kontennamen nicht zugeordnet werden konnten: Gruppenname falsch geschrieben, oder der Server ist nicht in der Domäne.
- `runas` meldet einen Anmeldefehler: Kennwort falsch, oder das Konto darf sich an diesem Rechner nicht anmelden. Auf Mitgliedsservern dürfen Benutzer das ab Werk, auf dem **Domänencontroller** (Team 3) nicht. Team 3 testet deshalb vom Server eines anderen Teams aus.
- Systemfehler 1219 (*mehrfache Verbindungen*): Im `runas`-Fenster besteht schon eine Verbindung mit einem anderen Konto. Fenster schließen, neues `runas`.
- Neue Gruppenmitgliedschaften wirken erst nach einer **neuen Anmeldung** des Kontos.

## Teil 3: Gruppenrichtlinie verbindet Laufwerk und Drucker

Niemand soll an 25 Rechnern im EDV-Raum `\\server\Klassen` von Hand verbinden. Das erledigt eine Gruppenrichtlinie für alle Schüler und Lehrenden. Jedes Team bekommt einen eigenen Laufwerksbuchstaben, damit sich die Teams nicht überschreiben:

| Team | 1 | 2 | 3 | 4 | 5 | 6 | 8 |
|---|---|---|---|---|---|---|---|
| Laufwerk | `K:` | `L:` | `M:` | `N:` | `O:` | `P:` | `R:` |

Team 7 lässt diesen Teil aus (`.16` ist nicht in der Domäne) und hilft Team 3.

```powershell
Install-WindowsFeature GPMC     # einmal, falls noch nicht vorhanden
$name = "Laufwerk-Drucker-Team4"
New-GPO -Name $name -Comment "Klassen-Laufwerk und Drucker von Team 4, siehe Änderungsprotokoll"
New-GPLink -Name $name -Target "OU=Schueler,DC=win,DC=schule,DC=lan"
New-GPLink -Name $name -Target "OU=Lehrende,DC=win,DC=schule,DC=lan"
gpmc.msc
```

In der **Gruppenrichtlinienverwaltung** die GPO bearbeiten, unter **Benutzerkonfiguration → Einstellungen**:

1. *Windows-Einstellungen → Laufwerkszuordnungen* → Neu → Zugeordnetes Laufwerk: Aktion *Aktualisieren*, Speicherort `\\<euer Server>\Klassen`, Laufwerksbuchstabe nach Tabelle, Bezeichnung `Klassen Team 4`.
2. *Systemsteuerungseinstellungen → Drucker* → Neu → Freigegebener Drucker: Aktion *Aktualisieren*, Freigabepfad `\\<euer Server>\EDV-Raum`.
3. Zweiter Drucker `\\<euer Server>\Lehrerzimmer`, Registerkarte *Gemeinsam* → **Zielgruppenadressierung auf Elementebene** → Neues Element *Sicherheitsgruppe* → `WINSCHULE\GG-Lehrende`. Nur Lehrende bekommen ihn.

**Test am Testclient** (am Ende des Blocks, gemeinsam): Die Lehrperson meldet sich am Windows-Testclient einmal als `aberger4711` und einmal als `lwinter8812` an und projiziert Explorer und *Drucker und Scanner*. Jedes Team prüft seine Zeile: Laufwerk da? Drucker da? Lehrerzimmer-Drucker **nur** bei der Lehrerin? Abgabe vom Testclient aus möglich?

**Zurücknehmen:** beide Verknüpfungen mit `Remove-GPLink -Name $name -Target "<OU>"` lösen, dann `Remove-GPO -Name $name`. Ein schon verbundenes Laufwerk bleibt auf dem Client stehen, bis eine Richtlinie mit der Aktion *Löschen* läuft oder das Profil neu angelegt wird. Auch das gehört ins Protokoll.
