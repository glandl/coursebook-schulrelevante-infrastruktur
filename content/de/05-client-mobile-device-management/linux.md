+++
title = "Linux-Gegenstück"
weight = 40
+++

**Wann:** 07.12.2026, 11:55–12:20 · **Form:** Vergleich und Leseliste, kurze Vorführung der Lehrperson am Linux-Testclient

Im Microsoft-Umfeld gibt es **ein** Werkzeug für Richtlinien (GPO) und **ein** MDM aus demselben Haus (Intune). Im Linux-Umfeld gibt es kein Gegenstück aus einem Guss, sondern mehrere Bausteine. Diese Seite ordnet sie ein. Ein eigenes Lab gibt es dazu nicht.

{{% callout style="warning" title="Status: ungeprüft" %}}
Die Vorführung wurde noch nicht im Proxmox-Labor ausgeführt. *Geplant für:* Debian 13 mit Xfce und Firefox ESR aus den Debian-Paketen. *Getestet am: offen.*
{{% /callout %}}

## Die Bausteine

| Aufgabe | Windows-Welt | Linux-Welt |
|---|---|---|
| Zentrale Konten | Active Directory, über ID Push befüllt | Samba AD (Kapitel 4) oder OpenLDAP; ob ID Push dorthin schreibt, ist offen (ADR im [Capstone]({{% relref "/06-it-security-data-protection/capstone" %}})) |
| Richtlinien für Rechner in der Domäne | Gruppenrichtlinien | **Samba**: Gruppenrichtlinien für Linux-Clients (`apply group policies` mit `winbind`), nur ein Teil der Einstellungen. Oder **Konfigurationsverwaltung** (z. B. Ansible) |
| Browser-Richtlinien | `HKLM\Software\Policies\Microsoft\Edge` | JSON-Dateien: Firefox `policies.json`, Chromium `/etc/chromium/policies/managed/*.json` |
| Webfilter | Browser-Richtlinien, DNS-Filter, MDM-Filter | dieselben Browser-Richtlinien; DNS-Filter auf dem eigenen Resolver (BIND *Response Policy Zones*) |
| App-Installation sperren | `DisableMSI`, Store-Sperre, MDM | Benutzer ohne `sudo`; Paketquellen festlegen; Flatpak/Snap nur systemweit durch Administration |
| MDM für mobile Geräte | Intune | kein verbreitetes freies Gegenstück für Schulen; Linux-Desktops werden meist mit Konfigurationsverwaltung verwaltet |
| Komplette Schullösung | Windows Server + Microsoft 365 | freie Schulserver wie **linuxmuster.net** oder **UCS@school** (Univention), beide aus dem deutschsprachigen Raum |

## Vorführung (10 min)

Die Lehrperson zeigt am **Linux-Testclient** (Debian 13, Firefox ESR), dass der Webfilter aus Teil 2 auch ohne Windows geht. Ein Teil der Einstellungen aus `KS-Geraete-5-Schulstufe` (Sperrliste, privates Fenster, Entwicklertools, Erweiterungen), als Firefox-Richtlinie in `/etc/firefox/policies/policies.json`:

```json
{
  "policies": {
    "WebsiteFilter": { "Block": ["*://example.com/*"] },
    "DisablePrivateBrowsing": true,
    "DisableDeveloperTools": true,
    "ExtensionSettings": { "*": { "installation_mode": "blocked" } }
  }
}
```

Prüfen: `about:policies` in Firefox. **Zurücknehmen:** Datei löschen, Firefox neu starten.

Das ist **eine Datei pro Rechner**. Damit sie auf 25 Rechner im EDV-Raum kommt, braucht es ein Verteilwerkzeug: Ansible, das FOG-Abbild aus Kapitel 4 oder die Samba-Gruppenrichtlinien. Das ist der eigentliche Unterschied zur Windows-Welt: Die Bausteine sind offen und gut dokumentiert, aber **das Zusammensetzen ist Aufgabe der Schule**.

## Vergleichsfragen (Diskussion, 10 min)

- Ein Lehrenden-Team mit zwei Personen betreut 68 Schüler-Laptops der Geräteinitiative. Welche Welt ist realistisch, und warum?
- Was kostet Intune im Vergleich zu einem selbst betriebenen Linux-Werkzeug, wenn man die **Arbeitszeit** mitrechnet?
- Wo liegen die Daten der Geräte (Name, Seriennummer, Standort, installierte Apps) in jeder Welt?
- Die Geräteinitiative liefert Windows-Geräte, iPads und Chromebooks. Welche Rolle bleibt für Linux an einer Schule? (EDV-Raum, Server, ältere Geräte weiterverwenden, …)

## Leseliste

- Samba Wiki: [Group Policy](https://wiki.samba.org/index.php/Group_Policy) und [Linux GPO support](https://wiki.samba.org/index.php/Group_Policy#Applying_Group_Policy_to_Linux_clients)
- Mozilla: [Policy Templates für Firefox](https://mozilla.github.io/policy-templates/)
- Chromium: [Linux Quick Start für Richtlinien](https://www.chromium.org/administrators/linux-quick-start/)
- ISC: [BIND 9 – Response Policy Zones](https://bind9.readthedocs.io/en/latest/reference.html#response-policy-zone-rpz-statement)
- Ansible: [Dokumentation](https://docs.ansible.com/)
- [linuxmuster.net – Dokumentation](https://docs.linuxmuster.net/), [UCS@school – Handbuch](https://docs.software-univention.de/)
