+++
title = "Vergleich Linux-Welt und Google"
weight = 40
+++

**Wann:** 07.12.2026, 12:20–12:35 (Vergleich im Plenum) · Teil „Berechtigungen“ auch als **optionaler** Lab-Teil für Teams, die früher fertig sind

{{% callout style="warning" title="Status: ungeprüft" %}}
*Geplant für:* Debian 13 mit Samba und CUPS aus den Debian-Paketen, in den Linux-Containern der Teams (`.21`–`.28`). *Getestet am: offen.*
{{% /callout %}}

## Berechtigungen in der Linux-Welt (optional im Lab)

Dasselbe Berechtigungskonzept wie im [Lab]({{% relref "lab" %}}#teil-2-berechtigungen-auf-ordnern-freigaben-und-druckern), auf dem **eigenen Linux-Container** eures Teams. Die Container sind nicht in einer Domäne (außer `.24` von Team 4), deshalb arbeitet ihr mit **lokalen** Gruppen und Konten. Alles als root.

```bash
apt install -y samba cups acl

# Gruppen und Testkonten (lokal); das Samba-Kennwort ist getrennt vom Linux-Kennwort
groupadd lehrende; groupadd klasse1a; groupadd schueler; groupadd verwaltung
for u in lehrer01:lehrende schueler01:klasse1a verwaltung01:verwaltung; do
    user=${u%%:*}; grp=${u##*:}
    useradd -M -s /usr/sbin/nologin -G "$grp" "$user"
    smbpasswd -a "$user"
done
usermod -aG schueler schueler01
```

**Ordner und POSIX-Berechtigungen mit ACLs:**

```bash
mkdir -p /srv/freigaben/klassen/1a/abgabe /srv/freigaben/verwaltung
cd /srv/freigaben

chown root:lehrende klassen klassen/1a klassen/1a/abgabe
chmod 2775 klassen                        # Lehrende schreiben, alle anderen lesen
chmod 2770 klassen/1a                     # nur Lehrende ...
setfacl -m g:klasse1a:rx klassen/1a       # ... und die 1A lesen
setfacl -d -m g:klasse1a:rx klassen/1a    # Standard-ACL: gilt für neue Dateien

chmod 2770 klassen/1a/abgabe
setfacl -m g:klasse1a:wx klassen/1a/abgabe   # ablegen, aber nicht auflisten (kein r)

chown root:verwaltung verwaltung; chmod 2770 verwaltung
getfacl klassen/1a klassen/1a/abgabe
```

**Samba-Freigaben** (am Ende von `/etc/samba/smb.conf`):

```ini
[Klassen]
   path = /srv/freigaben/klassen
   valid users = @lehrende @klasse1a @schueler
   read only = no
   hide unreadable = yes
   create mask = 0660

[Verwaltung]
   path = /srv/freigaben/verwaltung
   valid users = @verwaltung
   read only = no
```

`hide unreadable` entspricht der zugriffsbasierten Aufzählung unter Windows. `create mask = 0660` sorgt dafür, dass neue Dateien für „Andere“ nicht lesbar sind, sonst könnte man eine Abgabe mit bekanntem Dateinamen doch öffnen. Prüfen mit `testparm -s`, dann `systemctl restart smbd`.

**CUPS-Drucker** (virtuell, Aufträge verschwinden in `/dev/null`):

```bash
cupsctl FileDevice=Yes
lpadmin -p Lehrerzimmer -E -v file:///dev/null -m raw -u allow:@lehrende,@verwaltung
lpadmin -p EDV-Raum     -E -v file:///dev/null -m raw -u allow:all
lpstat -p -l          # zeigt die erlaubten Benutzer
```

**Testen** vom eigenen Container aus:

```bash
smbclient //localhost/Klassen -U schueler01 -c 'ls 1a; put /etc/hostname 1a/abgabe/test.txt; ls 1a/abgabe'
lp -U schueler01 -d Lehrerzimmer /etc/hostname    # wird abgelehnt
```

Erwartet: `ls 1a` zeigt den Inhalt, die Abgabe funktioniert, `ls 1a/abgabe` wird verweigert, der Lehrerzimmer-Drucker lehnt ab.

**Zurücknehmen:** Freigaben aus `smb.conf` löschen, `lpadmin -x Lehrerzimmer`, `rm -r /srv/freigaben`, Konten mit `smbpasswd -x` und `userdel` entfernen.

## Vergleich (Plenum)

| | Windows-Welt | Linux-Welt |
|---|---|---|
| Ordnerberechtigungen | NTFS-ACLs, fein abgestuft, Vererbung je Eintrag | Besitzer/Gruppe/Andere plus POSIX-ACLs (`setfacl`), Standard-ACLs für neue Dateien |
| Abgabeordner | `Dateien erstellen` ohne `Ordner auflisten`, Ersteller-Besitzer | Schreib- und Ausführrecht ohne Leserecht (`wx`) |
| Freigaben | eigene Freigabeberechtigungen, die strengere gewinnt | Samba-Optionen (`valid users`, `read only`, `write list`) plus Dateisystem |
| Drucker | Berechtigungen am freigegebenen Drucker | CUPS: `lpadmin -u allow:…`, Richtlinien in `cupsd.conf` |
| Laufwerk und Drucker verteilen | Gruppenrichtlinie (Einstellungen) | Anmeldeskripte, `pam_mount`, Konfigurationsverwaltung (z. B. Ansible) |
| Mit Domäne | AD-Gruppen direkt | Samba als Domänenmitglied mit `winbind`: dieselben AD-Gruppen (Team 4, `.24`) |

Samba kann als Domänenmitglied auch **Windows-ACLs** auf Linux speichern (`vfs objects = acl_xattr`). Dann verwalten Lehrende die Berechtigungen einer Samba-Freigabe im Windows-Explorer.

## Google Workspace und Chromebooks

Viele Geräte der Geräteinitiative sind **Chromebooks**. Dort gibt es kein AD und keine Gruppenrichtlinien: Konten, Gruppen und Geräteeinstellungen liegen in der **Google Admin-Konsole**, nach Organisationseinheiten geordnet.

- **Konten** kommen von Hand, per CSV oder mit **Google Cloud Directory Sync** aus AD oder LDAP (siehe [Theorie]({{% relref "theory" %}}#konten-in-microsoft-365-und-google)).
- **Berechtigungen** auf Dateien laufen über Google Drive und geteilte Ablagen, nicht über ein Dateisystem der Schule.
- **Kinderschutz** liegt in den Chrome-Einstellungen der OU: Webfilter (z. B. DNS-over-HTTPS zu einem Filterdienst), URL-Sperren, App-Zulassungsliste, Anmeldung nur mit Schulkonten. Ein Praxisleitfaden aus Schulen steht in den [Quellen]({{% relref "sources" %}}).

## Leseliste

- Samba Wiki: [Setting up a Share Using POSIX ACLs](https://wiki.samba.org/index.php/Setting_up_a_Share_Using_POSIX_ACLs), [Setting up a Share Using Windows ACLs](https://wiki.samba.org/index.php/Setting_up_a_Share_Using_Windows_ACLs)
- Debian: [Manpage setfacl](https://manpages.debian.org/trixie/acl/setfacl.1.en.html), [smb.conf](https://manpages.debian.org/trixie/samba-common/smb.conf.5.en.html)
- OpenPrinting: [CUPS – Managing Printers, lpadmin](https://www.cups.org/doc/man-lpadmin.html)
- Samba Wiki: [Group Policy](https://wiki.samba.org/index.php/Group_Policy) (GPOs auch für Linux-Clients)
- Google: [Google Cloud Directory Sync](https://support.google.com/a/answer/106368), [Chrome-Richtlinien für Nutzer und Browser](https://support.google.com/chrome/a/answer/2657289)
- [linuxmuster.net](https://docs.linuxmuster.net/), [UCS@school](https://docs.software-univention.de/) (freie Schulserver mit fertigem Berechtigungskonzept)
