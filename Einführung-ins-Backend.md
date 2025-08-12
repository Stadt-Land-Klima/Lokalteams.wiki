# Einführung ins Backend

Als Backend bezeichnen wir die Website (https://www.stadt-land-klima.de/backend/), in der man Daten eingibt, die einzelnen Seiten und Daten verwaltet, Daten aufbereitet, User Interface erstellt und Zugriffsrechte vergibt. Diese werden danach im Frontend (https://www.stadt-land-klima.de/) öffentlich sichtbar. Verwendet wird im Backend das CMS "Directus".

Dafür sind bestimmte Tätigkeiten und Zugriffsberechtigungen notwendig. Man spricht von Rollen. Dabei kann eine Person auch mehrere unterschiedliche Rollen einnehmen. Im folgende gibt es eine Aufstellung zu den wichtigsten Rollen im Backend und den dazugehörenden Rechten.

## Rollen

### Administrator
Systemadmin / Darf alles.

### AdminLokalteam
Verantwortliche Person (Ersteller) für ein Lokalteam. Jedes Lokalteam hat genau einen AdminLokalteam und beliebig viele Teammitglieder (mit der Rolle "EditorLokalteam")
Der LokalteamAdmin hat dieselben Rechte wie EditorLokalteam und kann zusätzlich (im Reiter "Team") neue Personen in das Lokalteam einladen.

### EditorLokalteam
Mit dieser Rolle können alle Mitglieder eines Lokalteams u.a. folgendes tun:
* ihre Kommune bewerten (mit den Maßnahmenbewertungen im Reiter "Bewertungen")
* die Details ihrer Kommune ausfüllen (im Reiter "Kommune")
* Artikel zu Erfolgsprojekten schreiben, sie aber nicht selbst veröffentlichen (im Reiter "Erfolgsprojekte")

### EditorArticle
Das ist die Rolle vom Redaktionsteam, die z.B. Artikel von Erfolgsprojekten erstellt und administriert. Sie können u.a.:
* Artikel zu Erfolgsprojekten schreiben
* Artikel von sich selbst und anderen veröffentlichen oder archivieren

### Maßnahmenteam
Diese Rolle gibt Read-Only Zugriff auf u.a. Maßnahmen, Bewertungen, Kommunen und unsere Dashboards. Sie hat explizit _**keinen**_ Zugriff auf persönliche Daten (kann also z.B. keine Nutzer sehen).

### Planungsteam
Diese Rolle gibt Read-Only Zugriff auf alle Daten, aber ohne die Möglichkeit, irgendetwas zu verändern.


