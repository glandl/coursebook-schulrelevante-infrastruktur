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
| **Berechtigungen an Gruppen** | Nie an einzelne Personen. Klassenwechsel und Austritte ändern dann nur Gruppenmitgliedschaften. |
| **So wenig wie nötig** | Schüler lesen, Lehrende ändern, Verwaltungsdaten sind für Schüler und Lehrende unsichtbar. Vollzugriff hat nur die Administration. |
| **Freigabe und NTFS zusammen prüfen** | Über das Netz gilt die strengere Berechtigung. Wer nur eine Schicht prüft, übersieht Lücken oder sperrt sich aus. |
| **Abgabeordner** | Schüler dürfen ablegen, aber nicht auflisten. Sonst sieht jede Abgabe die der anderen. |
| **Rollen im Bildungsportal** | Die Rolle *Systemadministrator* bekommen nur Personen, die ID Push wirklich betreuen. Wer welche Rolle hat, steht in der Dokumentation, und beim Ausscheiden wird sie entzogen. |
| **Privater Schlüssel von ID Push** (wenn genutzt) | Er liegt nur auf dem Server, auf dem der Client läuft, ist nur für die Administration lesbar und kommt **nicht** in ein Repository oder eine E-Mail. Wer ihn hat, kann sich gegenüber dem Bildungsportal als eure Schule ausgeben. |
| **Konto für den Client** (wenn genutzt) | Der ID-Push-Client bzw. der Cloud-Sync-Agent läuft mit einem eigenen Dienstkonto, das nur die nötigen Schreibrechte in den Ziel-OUs hat, **nicht** als Domänen-Administrator. |
| **Fehler wandern durch die Kette** | Ein falscher Eintrag in der Schulverwaltung landet im AD. Neue Gruppenzuordnungen (z. B. Zugriff auf Freigaben nach Klasse) erst nach einem Abgleich mit der Schulverwaltung freigeben. |
| **Richtlinien testen** | Jede GPO und jedes MDM-Profil zuerst an einer Pilotgruppe, mit Änderungsprotokoll und Rollback. Eine falsche Richtlinie trifft hunderte Geräte gleichzeitig. |
| **MDM-Administration** | Mehrfaktor-Anmeldung für alle MDM-Administratoren, getrennte Rollen (Helpdesk darf sperren, nicht löschen). Fernlöschen ist **nicht** umkehrbar. |
| **Grenzen des Filters** | Ein Webfilter ersetzt keine Aufsicht und keine Medienbildung. Das gehört in jede Information an Eltern und Lehrende. |

## Datenschutz im Schulkontext

- **Identitäten Minderjähriger:** Skript oder ID Push schreiben Namen, Klassen und eindeutige Kennungen von Kindern in das lokale Verzeichnis. Das ist eine eigene Verarbeitungstätigkeit im [Verarbeitungsverzeichnis]({{% relref "/00-documentation/processing-register-adr" %}}), mit Löschfrist (was passiert mit dem Konto nach dem Austritt?).
- **Was ein MDM sieht:** Gerätename, Seriennummer, Betriebssystem, installierte Apps, Konformität, je nach Einstellung auch Standort. Nicht alles, was technisch geht, ist nötig: Standortabfrage und Inventar privater Apps nur mit Begründung.
- **Eltern und Kinderschutz:** Die Entscheidung der Eltern, den Kinderschutz abzuwählen, ist selbst ein personenbezogenes Datum. Sie wird in der Gerätegruppe sichtbar und darf nicht im Unterricht offengelegt werden. Beim manuellen Weg liegt sie zusätzlich als **Mail** im Postfach der Schule: nur die IT-Managerin bzw. der IT-Manager liest es, und die Mail wird nach der Umsetzung nicht länger aufbewahrt als nötig.
- **Cloud-Dienste:** Intune und Microsoft 365 verarbeiten Daten bei Microsoft. Ob und wie das durch Verträge des Bundes abgedeckt ist, klärt die Schule mit der Bildungsdirektion. Nicht selbst annehmen.
- **Druckprotokolle und Abgaben:** Wer was druckt und wer was abgibt, sind personenbezogene Daten. Festlegen, wer die Warteschlangen und Abgabeordner einsehen darf und wann Abgaben gelöscht werden.
- **Labor:** Nur erfundene Konten aus `konten.csv`. Kein Intune-Testmandant mit echten Namen oder echten Schülergeräten.
