+++
title = "Theorie"
weight = 20
+++

{{% callout style="warning" title="Stand und Prüfung" %}}
Die BMB-Dienste ändern sich laufend. Diese Seite fasst Primärquellen zusammen (Stand: Dezember 2026). Angaben mit **(ungeprüft)** konnten in den Primärquellen noch nicht bestätigt werden. Maßgeblich sind die verlinkten Quellen und die Infobox des Bildungsportals.
{{% /callout %}}

## 1. Die Identitätskette

Eine Schülerin der 1A meldet sich morgens mit **einem** Konto am Schul-PC an, öffnet Microsoft 365 und danach den Kurs ihrer Lehrerin in eduvidual. Niemand an der Schule hat dieses Konto von Hand angelegt. Es kommt über eine Kette von Systemen, von denen nur das letzte Glied in der Hand der Schule ist.

```mermaid
flowchart LR
    SV["Schulverwaltung<br/>(z. B. Sokrates)"] --> DV["Datenverbund<br/>Schulen"]
    DV --> BIP["Bildungsportal<br/>(Identität, Anmeldung)"]
    BIP -- "ID Push (optional)" --> AD["Lokales Verzeichnis<br/>der Schule (AD DS)"]
    SV -. "Export + Skript<br/>(ohne ID Push)" .-> AD
    AD --> PC["Schul-PCs, Freigaben,<br/>Drucker, WLAN"]
    BIP -- "Anmeldung (SSO)" --> M365["Microsoft 365"]
    BIP -- "Anmeldung (SSO)" --> EDU["eduvidual,<br/>weitere Partner-Apps"]
```

| Glied | Was es ist | Wer betreibt es | Was die Schule tut |
|---|---|---|---|
| **Schulverwaltung** | Verwaltungssoftware der Schule (z. B. Sokrates): Schüler, Klassen, Lehrende | Bund bzw. Land, je nach Schulart | Daten aktuell halten (Aufnahme, Klassenwechsel, Austritt) |
| **Datenverbund Schulen** | Register darüber, wer an welcher Schule Schülerin oder Lehrer ist, gespeist aus der Schulverwaltung | BMB | nichts direkt, die Qualität kommt aus der Schulverwaltung |
| **Bildungsportal** | Zentrale Identität und Einstieg für Schulen; Anmeldung mit **ID Austria** bzw. **Portal Austria** | BMB | Rollen vergeben (z. B. Systemadministrator), Funktionen wie ID Push aktivieren |
| **ID Push** (optional) | Schreibt die zentralen Identitäten in das **lokale Verzeichnis** der Schule | Client von BMB, läuft **auf einem Server der Schule** | entscheiden, ob ID Push genutzt wird; wenn ja: Client installieren, Schlüssel erzeugen, Zuordnung der Felder, geplanter Task, Überwachung. Ohne ID Push: Konten selbst pflegen, z. B. per Skript aus einem Export der Schulverwaltung |
| **Lokales Verzeichnis** | Active Directory der Schule (Kapitel 4) | Schule bzw. Schulerhalter | Betrieb, Sicherung, Gruppen, Richtlinien |
| **Partner-Apps** | Microsoft 365, eduvidual, digitales Klassenbuch u. a. melden über das Bildungsportal an | jeweilige Anbieter | Anbindung freischalten, Datenschutz prüfen |

{{% callout style="info" title="Datenverbund Schulen" %}}
Der Datenverbund ist eine **Registerschicht** und kein Programm, das ihr bedient. Für die IT ist nur eines wichtig: **Fehler in der Schulverwaltung wandern durch die ganze Kette.** Ist eine Schülerin in der Schulverwaltung noch in der falschen Klasse, ist sie es auch im Bildungsportal und nach dem nächsten ID-Push-Lauf in eurem Active Directory.
{{% /callout %}}

### Bildungsportal

Das **Bildungsportal** ([bildung.gv.at](https://www.bildung.gv.at)) ist der verbindliche Identitäts-Knoten der Schulen. Lehrende und Schüler melden sich dort an, mit **ID Austria**, Lehrende auch über **Portal Austria**, und Partner-Apps lassen die Anmeldung über das Bildungsportal laufen (**Single Sign-on**). Rechtsgrundlage für das Identitätsmanagement ist § 6 der IKT-Schulverordnung. Das BMB hat dazu das **Rundschreiben 12/2023** „Identitätsmanagement und SingleSignOn gemäß § 6 IKT-Schulverordnung“ veröffentlicht. Darin wird Single Sign-on so beschrieben: Man meldet sich **einmal** an einer Fachanwendung an und wird von dort zu anderen Anwendungen weitergeleitet. Diese Weiterleitung leistet das Bildungsportal. Was das Rundschreiben verbindlich vorgibt (Fristen, Pflichten der Schulen), lies im Original (Link in den [Quellen]({{% relref "sources" %}})).

Für das IT-Team heißt das:

- **Eine** führende Identität pro Person, nicht ein Konto pro Dienst.
- Neue Dienste werden, wo möglich, **über das Bildungsportal** angebunden und nicht mit eigenen Konten.
- Wer im Bildungsportal welche Rolle hat (Schulleitung, Administratorin, Systemadministrator), ist eine Sicherheitsfrage und gehört dokumentiert.

### ID Push

**ID Push** ist eine **optionale** Funktion des Bildungsportals, die die zentralen Identitäten in das **lokale Verzeichnis** der Schule schreibt. Danach melden sich die Personen auch an den Schul-PCs mit ihren Bildungsportal-Zugangsdaten an. Eine Schule **muss** ID Push nicht verwenden: Viele Schulen legen ihre Konten weiter selbst an, meist mit einem Skript aus einem Export der Schulverwaltung. Laut den Unterlagen des BMB zu ID Push läuft das so ab:

1. Die **Schulleitung** (oder eine Administratorin im Bildungsportal) lädt die IT-Betreuung in den Bereich der Schule ein, gibt ihr die Rolle **Systemadministrator** und **aktiviert** die Funktion ID Push.
2. Die IT-Betreuung **erweitert das lokale Active Directory** um die Attribute, die ID Push braucht.
3. Sie **lädt den ID-Push-Client herunter**, installiert ihn auf einem Server der Schule und **erzeugt ein Schlüsselpaar**. Der **öffentliche** Schlüssel wird im Bildungsportal hochgeladen, der private bleibt auf dem Server.
4. Sie legt fest, welche Felder des Bildungsportals in welche **LDAP-Attribute** geschrieben werden (Feldzuordnung), und wo die Konten landen (Organisationseinheiten).
5. Ein **geplanter Task** startet den Client regelmäßig. Verwaltet wird ID Push über ein Widget im Bildungsportal.

Was ID Push bei Konten tut, die schon im AD stehen (Zuordnung, Umbenennung), und welche Verzeichnisse außer Active Directory es unterstützt, steht in der technischen Dokumentation in der Infobox des Bildungsportals. **(ungeprüft:** ob ID Push auch Samba AD oder OpenLDAP beschreiben kann. Die Feldzuordnung über LDAP deutet darauf hin, belegt ist es nicht. Für die Entscheidung „ID Push oder eigenes Skript?“ ist das wichtig, siehe den ADR im [Capstone]({{% relref "/06-it-security-data-protection/capstone" %}}).)

{{% callout style="info" title="Im Labor und in der Demo" %}}
Im Lab kommen die Konten **per Skript** aus einer CSV-Datei, so wie an einer Schule ohne ID Push. ID Push selbst zeigt die Lehrperson in der [Demo]({{% relref "demo" %}}).
{{% /callout %}}

### Microsoft 365 und eduvidual

- **Microsoft 365:** Viele Schulen nutzen Microsoft 365 (Teams, OneDrive, Office). Die Anmeldung läuft über das Bildungsportal. Für die IT bedeutet das: Die Identität in der Microsoft-Cloud muss zur Person im Bildungsportal und im lokalen AD passen. Schulen, die lokale Konten mit der Cloud abgleichen, müssen die Konten eindeutig zuordnen. Manche Bundesländer bieten dafür eigene Werkzeuge an (Beispiel in den Quellen).
- **eduvidual** ([eduvidual.at](https://www.eduvidual.at)) ist eine Moodle-basierte Lernplattform für österreichische Schulen. Für dieses Kapitel ist sie ein **Ziel der Identität**: Die Anmeldung kommt über das Bildungsportal **(ungeprüft:** genauer Anmeldeweg je Schule), die Schule legt keine eigenen Konten an.

### Konten in Microsoft 365 und Google

Ein Konto im **lokalen** Verzeichnis ist noch kein Konto in der **Cloud**. Damit eine Schülerin Teams oder Google Classroom nutzen kann, muss es im **Mandanten** (*Tenant*) der Schule ein Konto für sie geben. Wie es dorthin kommt, heißt **Kontobereitstellung**. Es gibt drei Wege:

| Weg | Microsoft 365 | Google Workspace for Education | Passt zu |
|---|---|---|---|
| **Von Hand oder per CSV-Datei** | Microsoft 365 Admin Center, Massenimport | Google Admin-Konsole, CSV-Upload | sehr kleinen Schulen, einmaligem Start |
| **Aus der Schulverwaltung** | **School Data Sync** (Konten, Klassen, Klassenteams aus CSV-Dateien oder einer Schnittstelle) | Werkzeuge von Drittanbietern | Schulen ohne eigenes Verzeichnis |
| **Aus dem lokalen Verzeichnis** | **Microsoft Entra Connect** bzw. **Entra Cloud Sync** synchronisiert Konten und Gruppen aus dem AD | **Google Cloud Directory Sync** liest aus AD oder LDAP | Schulen mit eigenem AD (Kapitel 4), mit oder ohne ID Push |

Davon getrennt ist die **Anmeldung über das Bildungsportal**: Sie regelt, **wie** sich eine Person bei Microsoft 365 oder einer anderen Partner-App anmeldet. Ein **Konto im Mandanten** legt sie nicht an. Für die IT heißt das: Das Konto im Mandanten muss eindeutig zur Person im Bildungsportal (und im lokalen AD) passen, sonst landet die Anmeldung beim falschen oder bei keinem Konto. Manche Bundesländer schreiben dafür eine Kennung in ein Attribut des lokalen AD, die danach in die Cloud synchronisiert wird (Beispiel Vorarlberg in den [Quellen]({{% relref "sources" %}})). **(ungeprüft:** wie das BMB die Microsoft-365-Mandanten der Schulen bundesweit vorgibt.)

Für Chromebooks der Geräteinitiative liegen die Konten in Google Workspace for Education. Die Lehrperson zeigt in der [Demo]({{% relref "demo" %}}) nur den Microsoft-Weg (Entra Cloud Sync). Der Google-Weg ist Theorie und Lesestoff.

### Die Lehrenden-Sicht, je Dienst ein Satz

| Dienst | Was Lehrende davon sehen | Link |
|---|---|---|
| Bildungsportal | Ein Einstieg mit ID Austria bzw. Portal Austria zu allen angebundenen Anwendungen. | [bildung.gv.at](https://www.bildung.gv.at) |
| ID Push (wenn die Schule es nutzt) | Das Bildungsportal-Kennwort gilt auch am Schul-PC. | [Infobox](https://bip.gv.at/infobox) |
| eduvidual | Kurse und Aufgaben in einer Moodle-Plattform, Anmeldung ohne eigenes Konto. | [eduvidual.at](https://www.eduvidual.at) |
| Geräteinitiative, Technischer Kinderschutz | Die Kinder bringen verwaltete Geräte mit gefiltertem Internet in den Unterricht. | [digitaleslernen.oead.at](https://digitaleslernen.oead.at) |
| Eduthek | Geprüfte Lernmaterialien und Lern-Apps nach Fach und Schulstufe. | [eduthek.at](https://eduthek.at) |
| DPU / Next-Exam | Schularbeiten auf gesperrten Geräten, siehe [Kapitel 6]({{% relref "/06-it-security-data-protection/lab" %}}). | [next-exam.at](https://next-exam.at) |

## 2. Berechtigungskonzept

Ein **Berechtigungskonzept** legt fest, **welche Gruppe** auf **welche Ressource** (Ordner, Freigabe, Drucker) **welchen Zugriff** hat. Festgehalten wird es in einer **Berechtigungsmatrix** (siehe [Dokumentationsskript]({{% relref "/00-documentation/vlan-permission-matrices" %}})). Drei Regeln tragen fast jedes Konzept an einer Schule:

1. **Berechtigungen an Gruppen, nie an Personen.** Wechselt ein Kind die Klasse, ändert man **eine** Gruppenmitgliedschaft, nicht zwanzig Ordner.
2. **So wenig wie nötig.** Schüler lesen Material, Lehrende ändern es. Wer nichts braucht, bekommt nichts (die Verwaltung bleibt unter sich).
3. **Einfach halten.** Wenige Gruppen, wenige Ausnahmen, Vererbung nur dort unterbrechen, wo es einen Grund gibt.

### Ordner: NTFS-Berechtigungen

Jeder Ordner unter Windows hat eine **Zugriffssteuerungsliste** (ACL) aus einzelnen **Berechtigungen** (Einträgen). Die wichtigsten Stufen: **Lesen, Ausführen** (öffnen, Ordnerinhalt anzeigen), **Ändern** (zusätzlich anlegen, ändern, löschen), **Vollzugriff** (zusätzlich Berechtigungen ändern). Unterordner **erben** die Berechtigungen ihres Elternordners. Wo ein Unterordner anders sein soll (Abgabeordner, Verwaltung), wird die **Vererbung unterbrochen** und die Liste neu gesetzt. Einträge mit *Verweigern* braucht man an einer Schule fast nie: Sie machen Konzepte schwer durchschaubar.

### Freigaben: zwei Schichten

Über das Netz greift man über eine **Freigabe** (SMB) auf einen Ordner zu. Die Freigabe hat **eigene** Berechtigungen (Lesen, Ändern, Vollzugriff). Beim Zugriff über das Netz gelten **beide**, und es gewinnt die **strengere**:

| Freigabe | NTFS | Ergebnis über das Netz |
|---|---|---|
| Ändern | Lesen | Lesen |
| Lesen | Ändern | Lesen |
| Ändern | Ändern | Ändern |

Eine verbreitete Praxis: Die Freigabe großzügig (z. B. *Ändern* für alle betroffenen Gruppen), die eigentliche Steuerung über NTFS. Mit **zugriffsbasierter Aufzählung** (*Access-based Enumeration*) sieht man in einer Freigabe nur die Ordner, auf die man auch zugreifen darf.

### Drucker

Auch ein freigegebener Drucker hat eine Berechtigungsliste: **Drucken**, **Dokumente verwalten** (fremde Aufträge anhalten und löschen) und **Drucker verwalten** (Einstellungen, Treiber, Berechtigungen). Ab Werk darf **jeder** drucken. Für den Drucker im Lehrerzimmer wird das auf die Lehrenden eingeschränkt.

### In der Linux-Welt

Samba-Freigaben, POSIX-Berechtigungen und ACLs (`setfacl`) und CUPS-Druckerberechtigungen leisten dasselbe mit anderen Werkzeugen. Siehe [Vergleich Linux-Welt]({{% relref "linux" %}}).

## 3. Gruppenrichtlinien in fünf Minuten

Im Lab verteilt ihr Laufwerk und Drucker mit **Gruppenrichtlinien** (*Group Policy Objects*, GPO). Das Prinzip:

- Eine **GPO** ist ein Paket von Einstellungen, das im Active Directory liegt.
- Sie wird mit einer **Organisationseinheit** (OU) **verknüpft** und wirkt auf die Computer bzw. Benutzer **in dieser OU und darunter**.
- **Computereinstellungen** gelten beim Start für den Rechner, **Benutzereinstellungen** bei der Anmeldung für die Person.
- Viele Einstellungen sind am Ende **Registry-Werte** unter `HKLM\Software\Policies\…` bzw. `HKCU\Software\Policies\…`. Programme wie Microsoft Edge lesen dort ihre Richtlinien.
- Der Client holt GPOs etwa alle 90 Minuten, sofort mit `gpupdate /force`. Was wirkt, zeigt `gpresult /r`.

- **Einstellungen** (*Group Policy Preferences*) sind ein Teil der GPO für Dinge wie **Laufwerkszuordnungen** und **Drucker**. Sie lassen sich auf eine Sicherheitsgruppe einschränken (*Zielgruppenadressierung*).

Samba AD kann GPOs ebenfalls speichern und an Windows-Clients ausliefern. Bearbeitet werden sie mit den Windows-Werkzeugen (RSAT).

## 4. Geräteinitiative „Digitales Lernen“ und MDM-Pflicht

Mit der **Geräteinitiative „Digitales Lernen“** bekommen Schüler der **5. Schulstufe** (1. Klasse Mittelschule bzw. AHS-Unterstufe) an teilnehmenden Schulen ein digitales Endgerät, gegen einen Eigenanteil der Eltern. Rechtsgrundlage ist das **Schulunterrichts-Digitalisierungs-Gesetz** (SchDigiG). Abgewickelt wird die Initiative von der OeAD ([digitaleslernen.oead.at](https://digitaleslernen.oead.at)).

Das Gesetz verlangt, dass die Geräte **sicher in die IT-Infrastruktur der Schule eingebunden** werden, damit die Sicherheit der Verarbeitung nach Art. 32 DSGVO gewährleistet ist. In der Praxis heißt das: **Die Geräte werden mit einem MDM verwaltet.** (Wortlaut und Paragraf im RIS nachlesen, siehe [Quellen]({{% relref "sources" %}}).)

**MDM** (*Mobile Device Management*) heißt: Ein zentraler Dienst kennt jedes Gerät, schickt ihm Profile (WLAN, Einschränkungen, Apps), prüft, ob es sie einhält, und kann es sperren oder zurücksetzen. Die Geräte melden sich **über das Internet** beim MDM, nicht nur im Schulnetz. Das ist der große Unterschied zu GPOs, die einen erreichbaren Domänencontroller brauchen.

| | Gruppenrichtlinien (GPO) | MDM (z. B. Intune, Apple School Manager mit MDM, Google Admin) |
|---|---|---|
| Wirkt auf | Windows-Rechner in der Domäne | Windows, iPadOS, macOS, Android, ChromeOS (je nach Produkt) |
| Braucht | Verbindung zum Domänencontroller | Internet und Registrierung (*Enrollment*) beim MDM |
| Außerhalb der Schule | nur zwischengespeicherte Einstellungen | ja, Profile gelten überall |
| Typisch für | feste PCs im EDV-Raum, Lehrerzimmer | Schülergeräte der Geräteinitiative, Tablets |

**Enrollment** (Aufnahme) bedeutet: Das Gerät wird beim MDM registriert und einer Schule bzw. Gruppe zugeordnet. Bei den Geräten der Geräteinitiative ist das in der Regel vorbereitet, damit das Gerät nach dem ersten Einschalten mit der Anmeldung automatisch im MDM der Schule landet **(ungeprüft:** Ablauf je Gerätetyp und Lieferant).

### Drei Schulwelten

| Welt | Verwaltung | Anmeldung |
|---|---|---|
| **Windows** | Microsoft Intune (Teil von Microsoft 365 Education), Autopilot für die Erstinbetriebnahme | Konto in Entra ID (Microsoft-Cloud), an Schulen über das Bildungsportal |
| **Apple (iPad)** | Apple School Manager plus ein MDM (z. B. Jamf, Intune, Mosyle) | Verwaltete Apple-Accounts |
| **Google (Chromebook)** | Google Admin-Konsole | Google-Konto der Schule |

## 5. Technischer Kinderschutz

Auf Geräten der Geräteinitiative ist der **Technische Kinderschutz** ab Werk aktiv. Laut den Elterninformationen von BMB und OeAD umfasst er:

- **Webfilter:** Schutz vor ungeeigneten Inhalten, standardmäßig auf allen Geräten aktiv, **auch außerhalb des Schulnetzes**,
- **gesperrte App-Installation:** Schüler können nicht selbst beliebige Apps installieren.

Durchgesetzt wird beides über das **MDM**: Das Gerät eines Kindes ist Mitglied einer **Kinderschutz-Gruppe** (Intune-Gruppe, beim Chromebook eine OU in der Google Admin-Konsole), an der die Richtlinie hängt. **Erziehungsberechtigte** können den Kinderschutz für ihr Kind **abwählen** (Opt-out). Wie das bei der Schule ankommt, hängt davon ab, was die Schule eingerichtet hat:

| Weg | Wann | Was passiert |
|---|---|---|
| **Automatisch über das Bildungsportal** | Die Schule hat den **automatischen Weg** eingerichtet. | Die Eltern wählen im **Bildungsportal** ab. Das Gerät des Kindes kommt **ohne Handgriff der Schule** aus der Kinderschutz-Gruppe. Die Schule prüft nur, ob es geklappt hat. |
| **Manuell durch die Schule** | Der automatische Weg ist **nicht** eingerichtet. | Die Schule bekommt eine **Mail-Nachricht**, dass die Eltern abwählen wollen. Die IT-Managerin bzw. der IT-Manager nimmt das **betroffene Kind** (bzw. sein Gerät) **aus der Kinderschutz-Gruppe** und trägt die Änderung ins Änderungsprotokoll ein. |

Wie die Schule den automatischen Weg einrichtet, beschreibt das Handbuch des BMB zum Technischen Kinderschutz (siehe [Quellen]({{% relref "sources" %}})). Der [Praxisleitfaden für Chromebooks]({{% relref "sources" %}}) zeigt den manuellen Weg: eine eigene OU für Geräte ohne Kinderschutz. Bei Windows-Geräten bekommen die Eltern laut Elterninformation zusätzlich die Zugangsdaten eines voreingestellten Administrator-Kontos.

Für das IT-Team folgt daraus:

- Der Kinderschutz ist eine **Richtlinie im MDM** mit zwei Zuständen (an / von Eltern abgewählt). Die Gerätegruppen müssen das abbilden.
- Ohne automatischen Weg ist jede Opt-out-Mail ein **Auftrag**: Wer liest das Postfach, wer setzt um, bis wann? Das gehört in die Schul-IT-Dokumentation. Wird das falsche Kind aus der Gruppe genommen, ist ein Kind ohne Schutz, das ihn haben sollte.
- Jede Änderung an dieser Richtlinie betrifft Minderjährige und gehört ins **Änderungsprotokoll** ([Dokumentationsskript]({{% relref "/00-documentation/change-logs" %}})).
- Eltern brauchen eine **verständliche Information**: was gefiltert wird, was nicht, und welcher der beiden Wege zum Abwählen an dieser Schule gilt.

In der [Demo]({{% relref "demo" %}}) zeigt die Lehrperson den Kinderschutz als Intune-Profil und **auf GPO-Art**: Webfilter als Browser-Richtlinien (Sperrliste, SafeSearch), gesperrte Installation als Windows-Installer- und Browser-Richtlinien. Die GPO-Variante ist eine **Annäherung**: Ein echter Webfilter arbeitet meist über DNS oder einen Filterdienst und gilt für alle Programme, nicht nur für einen Browser.

**Zwei Schichten:** Der Kinderschutz filtert **am Gerät**, auch zu Hause. Daneben verlangt das BMB für Bundesschulen im Sicherheitskonzept einen Schutz **im Schulnetz**: Hardware-Firewall und Webfilter (Rundschreiben 29/2024, siehe [Kapitel 6]({{% relref "/06-it-security-data-protection/theory" %}})). Ein Gerät ohne Kinderschutz ist im Schulnetz also trotzdem gefiltert, zu Hause nicht.

Rechtliche Seite (wer entscheidet, was dokumentiert werden muss): [Kapitel 6]({{% relref "/06-it-security-data-protection/theory" %}}).

## 6. Eduthek

Die **Eduthek** ([eduthek.at](https://eduthek.at)) ist die Sammlung von Lernmaterialien und Lern-Apps des BMB, nach Schulstufe und Fach geordnet. Für die IT ist sie **kein** Dienst, den man betreibt oder anbindet: Wichtig ist nur, dass Webfilter und App-Sperren der Schule die dort empfohlenen Angebote nicht versehentlich blockieren. Eine Freigabeliste („Was muss erreichbar sein?“) ist deshalb Teil jeder Kinderschutz-Richtlinie.
