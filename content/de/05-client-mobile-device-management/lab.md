+++
title = "Praxis-Lab"
weight = 30
+++

**Wann:** 07.12.2026, Teil 1 und 2: 09:55–10:55, Teil 3: 11:10–11:55 · **Wo:** Proxmox-Labor aus [Kapitel 4]({{% relref "/04-server-administration" %}}) · **Wer:** die Rollenteams aus Kapitel 4

{{% callout style="warning" title="Status: ungeprüft" %}}
Die Befehle wurden noch **nicht** im Proxmox-Labor ausgeführt. *Geplant für:* Windows Server 2025 Evaluation mit vorinstalliertem Microsoft Edge, Windows 11 Enterprise Evaluation (Testclient), Debian 13 mit Samba aus den Debian-Paketen. *Getestet am: offen.* Die Richtlinien-Namen stammen aus der Dokumentation von Microsoft Edge und Windows (siehe [Quellen]({{% relref "sources" %}})).
{{% /callout %}}

## Überblick

| Teil | Dauer | Wer | Ergebnis |
|---|---|---|---|
| 1. Simulierter ID Push | 15 min | Team 3, alle schauen zu und prüfen | Klassen, Konten und Gruppen in `win.schule.lan` und `linux.schule.lan` |
| 2. Kinderschutz auf GPO-Art | 45 min | Teams 1, 2, 4, 5, 6, 8 je eine Einstellung am eigenen Server; Teams 3 und 7 die gemeinsame Richtlinie für den Windows-Testclient | wirksame GPOs, je ein Änderungsprotokoll-Eintrag |
| 3. Intune live | 45 min (mit Theorie) | Lehrperson zeigt, alle füllen die Vergleichstabelle | Zuordnung GPO-Einstellung ↔ Intune-Einstellung |

**Voraussetzungen** (Startcheck um 08:45): Beide Domänencontroller antworten (siehe [Integration, Startcheck]({{% relref "/04-server-administration/integration" %}}#startcheck-um-0845-5-min)), der Windows-Testclient ist Mitglied von `win.schule.lan`, die Server `.10`, `.13`, `.14`, `.15`, `.17` sind Mitglied der Domäne. Läuft etwas nicht mehr, setzt die Lehrperson auf den Snapshot vom Ende der Einheit 23.11. zurück.

## Teil 1: Simulierter ID Push

**Das ist eine Simulation, nicht der echte ID-Push-Client.** Es gibt keine Verbindung zum Bildungsportal; ein Skript liest eine CSV-Datei und legt die Konten an.

Die Lehrperson hat die Datei `idpush-sim.csv` auf beide Domänencontroller kopiert: `C:\Labor\idpush-sim.csv` auf `10.50.13.12` und `/srv/labor/idpush-sim.csv` auf `10.50.13.23`. Sie sieht so aus (alle Namen erfunden):

```text
Benutzername;Vorname;Nachname;Rolle;Klasse
aberger4711;Anna;Berger;Schueler;1A
bhuber2093;Ben;Huber;Schueler;1A
cmayr5530;Clara;Mayr;Schueler;1B
lwinter8812;Lena;Winter;Lehrende;
```

**Konventionen der Simulation** (angelehnt an ID Push, vereinfacht):

- `Benutzername` ist **eindeutig in ganz Österreich** (deshalb die Ziffern) und höchstens 20 Zeichen lang, so dass er als `sAMAccountName` passt.
- **UPN** = `<Benutzername>@<Domäne der Schule>`, im Labor `@win.schule.lan` bzw. `@linux.schule.lan`.
- **Ablage nach Rolle und Klasse:** Lehrende in `OU=Lehrende`, Schüler in `OU=<Klasse>,OU=Schueler`. Je Klasse eine Gruppe `GG-Klasse-<Klasse>`, dazu die Gruppen `GG-Lehrende` und `GG-Schueler` aus Kapitel 4.
- Alle Konten bekommen ein **Startkennwort** und müssen es bei der ersten Anmeldung ändern. Im echten ID Push melden sich die Personen mit ihrem Bildungsportal-Kennwort an.

### 1.1 Windows-Welt (Team 3, auf `10.50.13.12`, PowerShell als Administrator)

```powershell
$csv = Import-Csv C:\Labor\idpush-sim.csv -Delimiter ';'
$dom = "DC=win,DC=schule,DC=lan"
$pw  = Read-Host -AsSecureString "Startkennwort"

# Je Klasse eine OU und eine Gruppe
$klassen = $csv | Where-Object Rolle -eq 'Schueler' | Select-Object -ExpandProperty Klasse -Unique
foreach ($k in $klassen) {
    New-ADOrganizationalUnit -Name $k -Path "OU=Schueler,$dom"
    New-ADGroup -Name "GG-Klasse-$k" -GroupScope Global -Path "OU=Gruppen,$dom"
}

# Konten anlegen und in Gruppen aufnehmen
foreach ($p in $csv) {
    if ($p.Rolle -eq 'Lehrende') { $ou = "OU=Lehrende,$dom";                  $gruppe = 'GG-Lehrende' }
    else                         { $ou = "OU=$($p.Klasse),OU=Schueler,$dom"; $gruppe = 'GG-Schueler' }
    New-ADUser -Name $p.Benutzername -SamAccountName $p.Benutzername `
        -UserPrincipalName "$($p.Benutzername)@win.schule.lan" `
        -GivenName $p.Vorname -Surname $p.Nachname -DisplayName "$($p.Vorname) $($p.Nachname)" `
        -Path $ou -AccountPassword $pw -ChangePasswordAtLogon $true -Enabled $true
    Add-ADGroupMember -Identity $gruppe -Members $p.Benutzername
    if ($p.Klasse) { Add-ADGroupMember -Identity "GG-Klasse-$($p.Klasse)" -Members $p.Benutzername }
}
```

Danach legt Team 3 die OUs für Teil 2 an und verschiebt den Windows-Testclient:

```powershell
New-ADOrganizationalUnit -Name "Labor-Server" -Path $dom
1..8 | ForEach-Object { New-ADOrganizationalUnit -Name "Team$_" -Path "OU=Labor-Server,$dom" }
Get-ADComputer <Name-des-Windows-Testclients> | Move-ADObject -TargetPath "OU=Geraete,$dom"
```

### 1.2 Linux-Welt (Team 3, auf `10.50.13.23`, als root)

```bash
read -rsp "Startkennwort: " START_PW; echo
CSV=/srv/labor/idpush-sim.csv

# Je Klasse eine OU und eine Gruppe
for k in $(tail -n +2 "$CSV" | awk -F';' '$4=="Schueler" {print $5}' | sort -u); do
    samba-tool ou add "OU=$k,OU=Schueler"
    samba-tool group add "GG-Klasse-$k" --groupou="OU=Gruppen"
done

# Konten anlegen und in Gruppen aufnehmen
tail -n +2 "$CSV" | while IFS=';' read -r user vor nach rolle klasse; do
    if [ "$rolle" = "Lehrende" ]; then ou="OU=Lehrende"; gruppe="GG-Lehrende"
    else ou="OU=$klasse,OU=Schueler"; gruppe="GG-Schueler"; fi
    samba-tool user add "$user" "$START_PW" --given-name="$vor" --surname="$nach" \
        --userou="$ou" --must-change-at-next-login < /dev/null
    samba-tool group addmembers "$gruppe" "$user" < /dev/null
    [ -n "$klasse" ] && samba-tool group addmembers "GG-Klasse-$klasse" "$user" < /dev/null
done
```

`< /dev/null` verhindert, dass `samba-tool` Zeilen der CSV-Datei als Eingabe liest. Die CSV-Datei muss Unix-Zeilenenden haben (`file /srv/labor/idpush-sim.csv` zeigt kein `CRLF`).

### 1.3 Abnahme (alle Teams)

| Prüfung | Windows-Welt | Linux-Welt |
|---|---|---|
| Konten der 1A | `Get-ADUser -Filter * -SearchBase "OU=1A,OU=Schueler,DC=win,DC=schule,DC=lan"` (auf dem DC oder mit RSAT) | `samba-tool user list --base-dn="OU=1A,OU=Schueler,DC=linux,DC=schule,DC=lan"` (auf dem DC) |
| Gruppenmitglieder | `Get-ADGroupMember GG-Klasse-1A` | `samba-tool group listmembers GG-Klasse-1A` |
| Anmeldung | am Windows-Testclient als `aberger4711`, Kennwortwechsel erzwungen | `kinit aberger4711@LINUX.SCHULE.LAN` |

**Fragen für die Theorie-Diskussion:** Was passiert beim **zweiten** Lauf des Skripts? (Fehler, weil die Konten schon existieren.) Was muss ein echter Abgleich können, den das Skript nicht kann? (Ändern, Klassenwechsel, Sperren bei Austritt, nichts doppelt anlegen.) Genau das erledigt der ID-Push-Client.

## Teil 2: Technischer Kinderschutz auf GPO-Art

Der Kinderschutz der Geräteinitiative hat zwei Teile: **Webfilter** und **gesperrte App-Installation** (siehe [Theorie]({{% relref "theory" %}}#4-technischer-kinderschutz)). Ihr baut beides aus einzelnen Gruppenrichtlinien nach.

### 2.1 Zuteilung

| Team | Server | Einstellung (Kinderschutz-Teil) | Registry-Schlüssel unter `HKLM\Software\Policies\` | Wert |
|---|---|---|---|---|
| 1 | `.10` | Sperrliste für Webseiten (Webfilter) | `Microsoft\Edge\URLBlocklist` | Werte `1`, `2`, … (REG_SZ) = gesperrte Adressen, z. B. `example.com` |
| 2 | `.11` | SafeSearch erzwingen (Webfilter) | `Microsoft\Edge` | `ForceGoogleSafeSearch` = 1, `ForceBingSafeSearch` = 2 (DWORD) |
| 4 | `.13` | Eingeschränkter YouTube-Modus (Webfilter) | `Microsoft\Edge` | `ForceYouTubeRestrict` = 2 (DWORD, streng) |
| 5 | `.14` | InPrivate-Fenster abschalten (Filter nicht umgehbar) | `Microsoft\Edge` | `InPrivateModeAvailability` = 1 (DWORD) |
| 6 | `.15` | Gefährliche Downloads sperren (App-Installation) | `Microsoft\Edge` | `DownloadRestrictions` = 1 (DWORD) |
| 8 | `.17` | Windows Installer nur für verwaltete Programme, Benutzer ohne Administratorrechte können nichts installieren (App-Installation) | `Microsoft\Windows\Installer` | `DisableMSI` = 1 (DWORD) |
| 3 + 7 | – | gemeinsame Richtlinie für den **Windows-Testclient** (alle Werte oben **plus** Erweiterungen sperren und Entwicklertools aus) | `Microsoft\Edge\ExtensionInstallBlocklist`; `Microsoft\Edge` | Wert `1` = `*`; `DeveloperToolsAvailability` = 2 |

Team 2: Ist `.11` noch nicht Mitglied der Domäne, tritt es zuerst bei (`Add-Computer -DomainName win.schule.lan -Restart`, siehe [Integration]({{% relref "/04-server-administration/integration" %}})). Team 7 arbeitet mit Team 3, weil der Referenzrechner `.16` **nicht** in die Domäne gehört.

### 2.2 Schritte für die Teams 1, 2, 4, 5, 6, 8

Meldet euch am **eigenen Windows-Server** über die Proxmox-Konsole als `WINSCHULE\Administrator` an und öffnet PowerShell als Administrator. Beispiel für Team 4, die anderen Teams ersetzen Name, Schlüssel und Wert nach der Tabelle:

```powershell
# Werkzeuge für AD und Gruppenrichtlinien auf dem eigenen Server
Install-WindowsFeature GPMC, RSAT-AD-PowerShell

# 1. Eigenen Server in die Team-OU verschieben
$team = "Team4"
$ou   = "OU=$team,OU=Labor-Server,DC=win,DC=schule,DC=lan"
Get-ADComputer $env:COMPUTERNAME | Move-ADObject -TargetPath $ou

# 2. Ist-Zustand festhalten (für das Änderungsprotokoll)
Get-ItemProperty "HKLM:\Software\Policies\Microsoft\Edge" -ErrorAction SilentlyContinue

# 3. GPO anlegen, Einstellung setzen, verknüpfen
$name = "RL-T4-YouTube-eingeschraenkt"
New-GPO -Name $name -Comment "Kinderschutz-Test Team 4, Änderungsprotokoll RL-T4-01"
Set-GPRegistryValue -Name $name -Key "HKLM\Software\Policies\Microsoft\Edge" `
    -ValueName ForceYouTubeRestrict -Type DWord -Value 2
New-GPLink -Name $name -Target $ou

# 4. Anwenden und prüfen
gpupdate /force
gpresult /r /scope computer
```

Für **Listen** (Team 1) ist der Wertname eine laufende Nummer:

```powershell
Set-GPRegistryValue -Name "RL-T1-Sperrliste" -Key "HKLM\Software\Policies\Microsoft\Edge\URLBlocklist" `
    -ValueName "1" -Type String -Value "example.com"
```

**Wirkung prüfen:** Edge auf dem eigenen Server öffnen, Adresse `edge://policy` aufrufen, *Richtlinien neu laden*. Die Einstellung steht dort mit Quelle *Plattform* und Status *OK*. Dann die Wirkung selbst testen (gesperrte Seite, YouTube-Hinweis, InPrivate-Menü ausgegraut, …).

**Zurücknehmen** (gehört in die Spalte *Rollback* des Protokolls):

```powershell
Remove-GPLink -Name $name -Target $ou     # Richtlinie wirkt nicht mehr
gpupdate /force                           # Wert unter HKLM\Software\Policies verschwindet
# erst wenn sie endgültig nicht mehr gebraucht wird:
Remove-GPO -Name $name
```

Schreibt **während** der Arbeit den Eintrag ins Änderungsprotokoll (alter Wert, neuer Wert, Test, Rollback). Das ist eure [Dokumentationsaufgabe]({{% relref "documentation" %}}).

### 2.3 Gemeinsame Richtlinie (Teams 3 und 7)

Teams 3 und 7 bauen die Richtlinie `KS-Geraete-5-Schulstufe` für den Windows-Testclient. Sie enthält **alle** Werte der Tabelle, sobald die anderen Teams melden, dass ihr Wert wirkt. Verknüpft wird sie mit `OU=Geraete,DC=win,DC=schule,DC=lan`, in der der Testclient liegt.

```powershell
$name = "KS-Geraete-5-Schulstufe"
New-GPO -Name $name -Comment "Kinderschutz auf GPO-Art, siehe Änderungsprotokoll KS-01"
Set-GPRegistryValue -Name $name -Key "HKLM\Software\Policies\Microsoft\Edge\ExtensionInstallBlocklist" `
    -ValueName "1" -Type String -Value "*"
Set-GPRegistryValue -Name $name -Key "HKLM\Software\Policies\Microsoft\Edge" `
    -ValueName DeveloperToolsAvailability -Type DWord -Value 2
# … die Werte der Teams 1, 2, 4, 5, 6, 8 ergänzen …
New-GPLink -Name $name -Target "OU=Geraete,DC=win,DC=schule,DC=lan"
```

**Abnahme am Windows-Testclient** (angemeldet als `aberger4711`): `gpupdate /force`, `gpresult /r` zeigt `KS-Geraete-5-Schulstufe` unter *Angewendete Gruppenrichtlinienobjekte* (Computereinstellungen), `edge://policy` listet alle Werte, eine gesperrte Seite wird blockiert, die Installation einer Edge-Erweiterung wird verweigert.

Teams 3 und 7 prüfen zusätzlich, was am Testclient **nicht** gefiltert wird: ein anderer Browser, eine App, ein DNS-Abruf mit `Resolve-DnsName`. Das ist die Grenze der GPO-Umsetzung und Thema in Teil 3.

### 2.4 Stolpersteine

- Server nicht in der Team-OU: `gpresult` zeigt eure GPO nicht. Prüfen mit `Get-ADComputer $env:COMPUTERNAME | Select DistinguishedName`.
- Nach dem Verschieben braucht der Server **einen** `gpupdate /force`, manchmal einen Neustart.
- `edge://policy` zeigt *Fehler*: falscher Typ (DWORD statt String). Fehlt die Einstellung ganz, ist meist der Wertname falsch geschrieben: Unbekannte Namen ignoriert Edge ohne Meldung.
- Edge ist auf Windows Server 2025 vorinstalliert. Fehlt es, hat die Lehrperson ein Offline-Installationspaket.
- `DisableMSI` = 1 sperrt Installationen durch **Benutzer ohne Administratorrechte**; Administratoren dürfen weiter installieren (Wert 2 würde alles sperren). Team 8 testet deshalb als `lehrer01` mit einem harmlosen Paket aus `C:\Labor` **(ungeprüft:** ob das Testpaket benutzerweise installierbar ist) und nimmt die Einstellung danach zurück.

## Teil 3: Intune live

Die Lehrperson legt **live** einen **Intune-Testmandanten** an und zeigt:

1. Testmandant anlegen (Microsoft 365 bzw. Intune-Testversion). Die Testgrenzen (Anzahl Lizenzen, Laufzeit) zeigt der Assistent an. **(ungeprüft:** laut Planung ca. 90 Tage.) Schlägt die Live-Anlage fehl, zeigt die Lehrperson einen vorbereiteten Mandanten und Screenshots.
2. Eine Gruppe `Geraete-5-Schulstufe` anlegen.
3. **Konfigurationsprofil** für Windows mit dem **Einstellungskatalog** (*Settings catalog*): Kategorie *Microsoft Edge*, dieselben Einstellungen wie in `KS-Geraete-5-Schulstufe`.
4. Profil der Gruppe zuweisen. Was ein Gerät nach der Aufnahme (*Enrollment*) zeigen würde, erklärt die Lehrperson am vorbereiteten Gerät bzw. an Screenshots. Echte Schülergeräte werden im Kurs **nicht** aufgenommen.
5. Wo sieht man, ob ein Gerät die Richtlinie einhält (*Gerätekonformität*, Berichte)?

**Eure Aufgabe dabei:** Füllt die Vergleichstabelle für die Einstellung eures Teams aus. Sie gehört in eure Dokumentationsaufgabe.

| Einstellung | Gruppenrichtlinie (Pfad/Wert) | Intune (Kategorie, Name im Einstellungskatalog) | Gilt auch außerhalb der Schule? |
|---|---|---|---|
| z. B. YouTube eingeschränkt | `HKLM\…\Edge\ForceYouTubeRestrict` = 2 | *Microsoft Edge* → … | GPO: … / Intune: … |

**Diskussion (5 min):** Warum reicht eine GPO für ein Schülergerät der Geräteinitiative **nicht**? (Das Gerät ist zu Hause nicht mit dem Domänencontroller verbunden, ist oft kein Windows-Gerät und soll von den Eltern beim Kinderschutz umgeschaltet werden können.)
