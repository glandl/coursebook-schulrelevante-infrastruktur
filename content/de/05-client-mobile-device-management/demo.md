+++
title = "Demo: ID Push, Cloud-Mandant und Intune"
weight = 35
+++

**Wann:** 07.12.2026, 11:35–12:20 · **Wer:** Lehrperson zeigt, alle beobachten und füllen die Tabelle unten aus

{{% callout style="info" title="Demo, kein Lab" %}}
ID Push, ein Microsoft-Mandant und Intune lassen sich im Kurs nicht von jeder Person selbst betreiben: Es braucht echte Zugänge zum Bildungsportal, einen Mandanten und Lizenzen. Deshalb zeigt die Lehrperson sie einmal vor. Echte Namen werden dabei **nicht** gezeigt. Schlägt etwas live fehl, zeigt die Lehrperson vorbereitete Screenshots.
{{% /callout %}}

{{% callout style="warning" title="Status: ungeprüft" %}}
Der Ablauf ist geplant, aber noch nicht durchgespielt. Menünamen im Bildungsportal, im Microsoft Entra Admin Center und in Intune ändern sich häufig. *Getestet am: offen.*
{{% /callout %}}

## 1. ID Push im Bildungsportal (ca. 10 min)

Was im [Lab, Teil 1]({{% relref "lab" %}}#teil-1-konten-und-gruppen-per-skript) ein Skript mit einer CSV-Datei erledigt hat, erledigt an einer Schule **mit** ID Push der ID-Push-Client. Die Lehrperson zeigt im Bereich einer Schule im Bildungsportal:

1. Wo die **Schulleitung** die Funktion ID Push aktiviert und der IT-Betreuung die Rolle **Systemadministrator** gibt.
2. Das **Widget** für ID Push: Status, letzter Lauf, hochgeladener **öffentlicher Schlüssel**.
3. Am Server: der **ID-Push-Client**, der **private Schlüssel**, die **Feldzuordnung** (welches Feld in welches AD-Attribut) und der **geplante Task**.
4. Was im AD ankommt: Konten, Organisationseinheiten, Attribute.

**Worauf achten:** Was macht das Skript aus dem Lab **nicht**, was der Client kann? (Ändern statt neu anlegen, Klassenwechsel, Sperren beim Austritt, regelmäßiger Lauf.) Wer ist schuld, wenn eine Schülerin in der falschen Klasse landet?

## 2. Konten in den Microsoft-Mandanten: Entra Cloud Sync (ca. 15 min)

Die Lehrperson verbindet das Labor-AD `win.schule.lan` mit dem **Testmandanten** und synchronisiert die Konten aus dem Lab in die Cloud.

1. Im **Microsoft Entra Admin Center**: *Entra Connect* → **Cloud Sync** → Agent herunterladen.
2. Den **Bereitstellungs-Agent** (*Provisioning Agent*) auf `10.50.13.12` installieren und mit dem Mandanten verbinden. Der Agent baut die Verbindung **von innen nach außen** auf, es wird kein Port im Labor geöffnet.
3. Eine **Konfiguration** anlegen: Bereich = die OUs `Lehrende`, `Verwaltung` und `Schueler`.
4. Bereitstellung starten und im Mandanten nachsehen: `aberger4711` und `lwinter8812` erscheinen als Cloud-Konten, mit dem Hinweis *Lokal synchronisiert*.

**Beobachtung:** Die Konten heißen in der Cloud `aberger4711@<mandant>.onmicrosoft.com`, nicht `@win.schule.lan`. Eine Domäne auf `.lan` kann man in Microsoft 365 nicht bestätigen. Eine Schule braucht dafür eine eigene, registrierte Domäne (z. B. `ms-musterstadt.at`) als UPN-Suffix im AD.

**Zum Vergleich**, nur erklärt: **School Data Sync** liest Klassen und Konten aus CSV-Dateien der Schulverwaltung und legt Klassenteams an, ohne lokales AD. **Google Cloud Directory Sync** macht für Google Workspace dasselbe wie Cloud Sync für Microsoft. Und die **Anmeldung über das Bildungsportal** ist ein **eigener** Schritt: Sie legt kein Konto an, sie leitet nur die Anmeldung weiter.

## 3. Intune mit Technischem Kinderschutz (ca. 15 min)

Kurz zur Einordnung: Die Geräte der Geräteinitiative müssen mit einem **MDM** verwaltet werden (siehe [Theorie]({{% relref "theory" %}}#4-geräteinitiative-digitales-lernen-und-mdm-pflicht)). Die Lehrperson zeigt im Testmandanten:

1. Die Gruppe `Geraete-5-Schulstufe`.
2. Ein **Konfigurationsprofil** für Windows mit dem **Einstellungskatalog**, Kategorie *Microsoft Edge*, mit den Kinderschutz-Einstellungen aus der Tabelle unten.
3. Die Zuweisung an die Gruppe, und an einem vorbereiteten Gerät bzw. an Screenshots, was nach der Aufnahme (*Enrollment*) passiert: Profil kommt an, Gerät meldet *konform*.
4. Opt-out der Eltern: Wie kommt ein Gerät aus der Kinderschutz-Gruppe, automatisch über das Bildungsportal oder von Hand nach einer Mail an die Schule (siehe [Theorie]({{% relref "theory" %}}#5-technischer-kinderschutz))? Die Lehrperson nimmt ein Testgerät von Hand aus der Gruppe und zeigt, wo die Änderung sichtbar wird. Dieselbe Richtlinie gibt es für Chromebooks in der Google Admin-Konsole.

Die Testgrenzen des Mandanten (Lizenzen, Laufzeit) zeigt der Assistent beim Anlegen an **(ungeprüft:** laut Planung ca. 90 Tage).

## 4. Derselbe Kinderschutz als Gruppenrichtlinie (ca. 5 min)

Zum Vergleich setzt die Lehrperson dieselben Werte als GPO `KS-Geraete-5-Schulstufe` auf die OU `Geraete` des Labors, in der der Windows-Testclient liegt, und zeigt `gpresult /r` und `edge://policy` am Testclient.

| Kinderschutz-Teil | Einstellung | Registry-Schlüssel unter `HKLM\Software\Policies\` | Wert |
|---|---|---|---|
| Webfilter | Sperrliste | `Microsoft\Edge\URLBlocklist` | Werte `1`, `2`, … (REG_SZ) = gesperrte Adressen |
| Webfilter | SafeSearch erzwingen | `Microsoft\Edge` | `ForceGoogleSafeSearch` = 1, `ForceBingSafeSearch` = 2 |
| Webfilter | YouTube eingeschränkt | `Microsoft\Edge` | `ForceYouTubeRestrict` = 2 |
| Webfilter | InPrivate aus (Filter nicht umgehbar) | `Microsoft\Edge` | `InPrivateModeAvailability` = 1 |
| App-Installation | gefährliche Downloads sperren | `Microsoft\Edge` | `DownloadRestrictions` = 1 |
| App-Installation | keine Erweiterungen | `Microsoft\Edge\ExtensionInstallBlocklist` | Wert `1` = `*` |
| App-Installation | Windows Installer nur für Administration | `Microsoft\Windows\Installer` | `DisableMSI` = 1 |

Gesetzt werden sie mit `Set-GPRegistryValue`, z. B.:

```powershell
Set-GPRegistryValue -Name "KS-Geraete-5-Schulstufe" -Key "HKLM\Software\Policies\Microsoft\Edge" `
    -ValueName ForceYouTubeRestrict -Type DWord -Value 2
```

## Eure Beobachtungstabelle

Füllt während der Demo aus. Ihr braucht sie für die [Hausaufgabe]({{% relref "homework" %}}) (Abschnitt *Domänendienste* der Schul-IT-Dokumentation).

| Frage | ID Push | Skript (Lab) | Entra Cloud Sync | Intune |
|---|---|---|---|---|
| Was wird bereitgestellt (Konten, Gruppen, Einstellungen)? | | | | |
| Woher kommen die Daten? Wohin gehen sie? | | | | |
| Auf welchem System läuft es (Server, Cloud)? | | | | |
| Was muss die Schule selbst tun und überwachen? | | | | |
| Welche personenbezogenen Daten fließen? | | | | |
