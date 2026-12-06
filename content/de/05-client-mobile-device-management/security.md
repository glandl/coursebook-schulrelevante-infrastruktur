+++
title = "Sicherheit und Datenschutz"
weight = 80
+++

{{% callout style="warning" title="Keine Rechtsberatung" %}}
Dieser Abschnitt gibt eine technische Orientierung. Rechtliche Fragen (Rechtsgrundlage, Verantwortlicher, Auftragsverarbeitung) klärt die Schule mit der bzw. dem Datenschutzbeauftragten, der Bildungsdirektion und dem Schulerhalter. Die rechtliche Seite der BMB-Dienste behandelt [Kapitel 6]({{% relref "/06-it-security-data-protection/theory" %}}).
{{% /callout %}}

## Das Wichtigste in Kürze

| Thema | Maßnahme |
|---|---|
| **Rollen im Bildungsportal** | Die Rolle *Systemadministrator* bekommen nur Personen, die ID Push wirklich betreuen. Wer welche Rolle hat, steht in der Dokumentation, und beim Ausscheiden wird sie entzogen. |
| **Privater Schlüssel von ID Push** | Er liegt nur auf dem Server, auf dem der Client läuft, ist nur für die Administration lesbar und kommt **nicht** in ein Repository oder eine E-Mail. Wer ihn hat, kann sich gegenüber dem Bildungsportal als eure Schule ausgeben. |
| **Konto für den Client** | Der ID-Push-Client läuft mit einem eigenen Dienstkonto, das nur die nötigen Schreibrechte in den Ziel-OUs hat, **nicht** als Domänen-Administrator. |
| **Fehler wandern durch die Kette** | Ein falscher Eintrag in der Schulverwaltung landet im AD. Neue Gruppenzuordnungen (z. B. Zugriff auf Freigaben nach Klasse) erst nach einem Abgleich mit der Schulverwaltung freigeben. |
| **Richtlinien testen** | Jede GPO und jedes MDM-Profil zuerst an einer Pilotgruppe, mit Änderungsprotokoll und Rollback. Eine falsche Richtlinie trifft hunderte Geräte gleichzeitig. |
| **MDM-Administration** | Mehrfaktor-Anmeldung für alle MDM-Administratoren, getrennte Rollen (Helpdesk darf sperren, nicht löschen). Fernlöschen ist **nicht** umkehrbar. |
| **Grenzen des Filters** | Ein Webfilter ersetzt keine Aufsicht und keine Medienbildung. Das gehört in jede Information an Eltern und Lehrende. |

## Datenschutz im Schulkontext

- **Identitäten Minderjähriger:** ID Push schreibt Namen, Klassen und eindeutige Kennungen von Kindern in das lokale Verzeichnis. Das ist eine eigene Verarbeitungstätigkeit im [Verarbeitungsverzeichnis]({{% relref "/00-documentation/processing-register-adr" %}}), mit Löschfrist (was passiert mit dem Konto nach dem Austritt?).
- **Was ein MDM sieht:** Gerätename, Seriennummer, Betriebssystem, installierte Apps, Konformität, je nach Einstellung auch Standort. Nicht alles, was technisch geht, ist nötig: Standortabfrage und Inventar privater Apps nur mit Begründung.
- **Eltern und Kinderschutz:** Die Entscheidung der Eltern, den Kinderschutz abzuschalten, ist selbst ein personenbezogenes Datum. Sie wird in der Gerätegruppe sichtbar und darf nicht im Unterricht offengelegt werden.
- **Cloud-Dienste:** Intune und Microsoft 365 verarbeiten Daten bei Microsoft. Ob und wie das durch Verträge des Bundes abgedeckt ist, klärt die Schule mit der Bildungsdirektion. Nicht selbst annehmen.
- **Labor:** Nur erfundene Konten aus der CSV-Datei. Kein Intune-Testmandant mit echten Namen oder echten Schülergeräten.
