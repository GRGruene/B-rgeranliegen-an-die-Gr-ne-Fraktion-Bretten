Bürgeranliegen an die Grüne Fraktion Bretten
============================================

Diese ZIP enthält eine fertige statische Website mit Netlify-Formular.

ENTHALTENE DATEIEN
------------------
index.html              Startseite
anliegen.html           Formular für Bürgeranliegen
so-funktioniert-es.html Ablauf-Erklärung
kontakt.html            Kontaktseite
danke.html              Bestätigungsseite nach Formularversand
impressum.html          Impressum mit Platzhaltern
datenschutz.html        Datenschutzhinweise mit Platzhaltern
style.css               Design
netlify.toml            Netlify-Konfiguration
bilder/                 Ordner für spätere Bilder

WICHTIG VOR VERÖFFENTLICHUNG
----------------------------
1. In allen Dateien HIER_EMAIL_EINTRAGEN ersetzen.
2. Impressum vollständig ausfüllen.
3. Datenschutzerklärung rechtlich prüfen und finalisieren.
4. Speicherfrist für Bürgeranliegen festlegen.
5. Prüfen, an welche E-Mail-Adresse Netlify Formularbenachrichtigungen senden soll.
6. Keine sensiblen Daten öffentlich machen.

FORMULAR
--------
Das Formular in anliegen.html nutzt Netlify Forms:

<form name="buergeranliegen" method="POST" data-netlify="true" ...>

Nach dem Absenden wird auf danke.html weitergeleitet.

NETLIFY E-MAIL-BENACHRICHTIGUNG EINRICHTEN
------------------------------------------
1. Netlify öffnen.
2. Projekt öffnen.
3. Forms prüfen: Formularname sollte buergeranliegen sein.
4. Project configuration > Notifications > Form submission notifications.
5. Add notification.
6. Formular buergeranliegen auswählen.
7. Empfänger-E-Mail-Adresse der Fraktion eintragen.
8. Speichern.

GITHUB / NETLIFY UPLOAD
-----------------------
1. ZIP entpacken.
2. Inhalt des Ordners in ein neues GitHub-Repository hochladen.
3. Wichtig: index.html muss direkt im Hauptordner liegen.
4. Netlify mit dem GitHub-Repository verbinden.
5. Build command leer lassen.
6. Publish directory: .
7. Deploy site.

PLATZHALTER SUCHEN
------------------
Suche in allen Dateien nach:
HIER_EMAIL_EINTRAGEN
HIER_NAME_VERANTWORTLICHE_PERSON
HIER_STRASSE_HAUSNUMMER
HIER_PLZ_ORT
HIER_TELEFON_OPTIONAL
HIER_ADRESSE
HIER_SPEICHERFRIST_EINTRAGEN

Diese Platzhalter müssen vor Veröffentlichung ersetzt werden.
