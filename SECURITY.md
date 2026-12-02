# 🛡️ Sicherheit · Security

## Sicherheitslücke melden · Reporting a vulnerability
Bitte melde Sicherheitslücken **nicht** öffentlich als Issue, sondern vertraulich über **GitHub → Security → „Report a vulnerability“** in diesem Repository. Beschreibe, was passiert und wie man es nachvollziehen kann. Du bekommst innerhalb weniger Tage eine Rückmeldung.
*Please do **not** report vulnerabilities as a public issue. Use **GitHub → Security → "Report a vulnerability"** in this repository instead. Describe what happens and how to reproduce it. You'll get a reply within a few days.*

## Wie Cookie geschützt ist · How Cookie is protected
- Dashboard-Login nur über Discord (OAuth), Cookie sieht nie dein Passwort. *Dashboard login only via Discord, Cookie never sees your password.*
- Jede Einstellung wird bei jeder Anfrage gegen deine Rechte auf dem Server geprüft. *Every setting is checked against your server permissions on every request.*
- Interne Schnittstellen sind von außen nicht erreichbar. *Internal APIs are not reachable from the outside.*
- Wer was an Cookie geändert hat, steht im Änderungsprotokoll, auf Wunsch auch in einem Kanal deines Servers. *Changes to Cookie are logged and can be posted to a channel on your server.*
- Cookie fragt nicht nach Administrator, siehe [Rechte](PERMISSIONS.md). *Cookie doesn't ask for Administrator, see [permissions](PERMISSIONS.md).*
