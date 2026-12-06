+++
title = "Sicherheitsprüfung"
weight = 40
+++

**Wann:** 14.12.2026, 10:45–11:30 · **Wo:** Proxmox-Labor, **eigener Windows-Server** des Rollenteams (`10.50.13.10`–`.17`) · **Wer:** die Rollenteams aus Kapitel 4

{{% callout style="warning" title="Status: ungeprüft" %}}
Die Befehle wurden noch **nicht** im Proxmox-Labor ausgeführt. *Geplant für:* Windows Server 2025 Evaluation (deutsche Oberfläche), Debian 13. *Getestet am: offen.*
{{% /callout %}}

## Die Checkliste prüfen (45 min)

Die Lehrperson schlägt unten eine **Sicherheits-Checkliste** für Schulserver vor. Die Punkte 11–13 kommen aus dem Sicherheitskonzept, das das BMB von Bundesschulen verlangt (Rundschreiben 29/2024, siehe [Theorie]({{% relref "theory" %}}#6-standardisierung-wer-entscheidet-was)). Ihr habt zwei Aufgaben:

1. Die Checkliste auf **eurem** Windows-Server abarbeiten und das Ergebnis eintragen.
2. Die **Checkliste selbst** prüfen: Welcher Punkt passt für eure Rolle **nicht**, welcher **fehlt**? Eine Checkliste, die niemand kritisiert, wird abgehakt, ohne dass jemand nachdenkt.

Linux-Welt (`.21`–`.28`): **optional**, wer früher fertig ist. Befehle in der rechten Spalte.

| # | Punkt | Windows (PowerShell als Administrator) | Linux (optional) |
|---|---|---|---|
| 1 | **Offene Ports:** Nur die Dienste eurer Rolle hören im Netz | `Get-NetTCPConnection -State Listen \| Sort-Object LocalPort \| Select-Object LocalAddress, LocalPort, OwningProcess` und `Get-Process -Id <PID>` | `ss -tulpn` |
| 2 | **Firewall** ist in allen Profilen aktiv | `Get-NetFirewallProfile \| Select-Object Name, Enabled` | `nft list ruleset` (leer = keine Regeln) |
| 3 | **Freigaben:** Nur nötige Freigaben, keine mit *Everyone/Jeder – Vollzugriff* | `Get-SmbShare` und `Get-SmbShareAccess -Name <Freigabe>` | `testparm -s` (Abschnitte und `valid users`) |
| 4 | **SMB1** ist aus | `Get-SmbServerConfiguration \| Select-Object EnableSMB1Protocol` | `testparm -s --parameter-name="server min protocol"` |
| 5 | **Fernzugriff:** RDP nur wo nötig, mit NLA | `Get-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections` (1 = aus); NLA: `(Get-CimInstance -Namespace root\cimv2\TerminalServices -ClassName Win32_TSGeneralSetting).UserAuthenticationRequired` | `sshd -T \| grep -Ei 'permitrootlogin\|passwordauthentication'` |
| 6 | **Standardkennwörter und Konten:** kein aktiviertes Konto ohne Grund, kein Kennwort von der Installation unverändert | `Get-LocalUser \| Select-Object Name, Enabled, PasswordLastSet` (auf Mitgliedsservern) | `getent passwd \| awk -F: '$3>=1000'`, `sudo -l -U <user>` |
| 7 | **Administratoren:** nur die vorgesehenen Konten | `Get-LocalGroupMember Administratoren` (auf Mitgliedsservern; Gruppe heißt auf englischen Systemen `Administrators`) | `getent group sudo` |
| 8 | **Updates:** letzte Installation nicht älter als ein Monat | `Get-HotFix \| Sort-Object InstalledOn -Descending \| Select-Object -First 3` | `apt list --upgradable` |
| 9 | **Virenschutz** aktiv und aktuell | `Get-MpComputerStatus \| Select-Object RealTimeProtectionEnabled, AntivirusSignatureLastUpdated` | – |
| 10 | **Berechtigungen aus Kapitel 5:** keine Freigabe und kein Ordner mit *Jeder*/*Benutzer* – Ändern, Abgabeordner nicht auflistbar | `Get-SmbShareAccess -Name Klassen`, `icacls C:\Freigaben\Klassen\1A\Abgabe` | `testparm -s`, `getfacl /srv/freigaben/klassen/1a/abgabe` |
| 11 | **Mehrfaktor-Anmeldung** für privilegierte Zugänge, die aus dem Internet erreichbar sind; **Notfallkonto** im Kennwortmanager oder Safe der Schulleitung (BMB-Sicherheitskonzept) | Ist der Server aus dem Internet erreichbar? Welche Administratorkonten gibt es, wo wäre das Notfallkonto hinterlegt? (im Labor: nicht erreichbar; Antwort begründen) | ebenso |
| 12 | **Datensicherung** auf einem getrennten System, überwacht, mit Anleitung zur Wiederherstellung (BMB-Sicherheitskonzept) | Gibt es eine Sicherung außer dem Proxmox-Snapshot? (`Get-WindowsFeature Windows-Server-Backup`) | Gibt es eine Sicherung von `/etc` und den Daten? |
| 13 | **Dokumentation** vorhanden und aktuell (BMB-Vorgaben zur IT-Dokumentation) | Steht der Server mit IP, Software und Aufbewahrungsort der Zugangsdaten in eurer Schul-IT-Dokumentation (Hausaufgabe 5)? | ebenso |

**Ergebnis je Team** (in die gemeinsame Tabelle der Lehrperson und ins eigene Portfolio):

| # | Ergebnis auf unserem Server (✅ / ❌ / nicht anwendbar) | Was wir geändert haben (mit Rollback) | Passt der Punkt für unsere Rolle? |
|---|---|---|---|

Dazu **mindestens ein Punkt, der fehlt**. Anregungen: Sicherung und Wiederherstellung, Protokollierung (wer hat sich angemeldet?), Zeit-Synchronisation, TLS-Zertifikate (Team 6), Dienstkonten mit zu vielen Rechten, Zugriff auf die Proxmox-Konsole selbst.

{{% callout style="info" title="Änderungen nur mit Rollback" %}}
Schließt ihr einen Port oder schaltet ihr einen Dienst ab, kann das die Rolle eines anderen Teams treffen (Domänenbeitritt, Druck, Freigaben). Jede Änderung mit Befehl **und** Rollback notieren, danach den Abnahmetest eurer Rolle aus Kapitel 4 wiederholen.
{{% /callout %}}
