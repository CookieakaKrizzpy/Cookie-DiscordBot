# 🔐 Benötigte Rechte · Required permissions

Cookie fragt beim Einladen **nicht** nach „Administrator“, sondern nur nach den Rechten, die seine Funktionen wirklich brauchen. Fehlt ein Recht, funktioniert nur die betroffene Funktion nicht, Cookie sagt dir dann, was fehlt.
*Cookie does **not** ask for "Administrator", only for the permissions its features need. If one is missing, only that feature stops working and Cookie tells you what's missing.*

**Einladungslink / Invite link:** [Cookie einladen](https://discord.com/oauth2/authorize?client_id=1332667194412236892&permissions=2253294931537655&integration_type=0&scope=bot+applications.commands) (Rechte-Wert / permission integer `2253294931537655`)

## Allgemein · General
| Recht · Permission | Wofür · What for |
|---|---|
| Kanäle ansehen · View Channels | Grundlage für alles · basis for everything |
| Kanäle verwalten · Manage Channels | Ticket-Kanäle, Sprachräume, privater `#cookie`-Kanal, Kanäle sperren · ticket channels, voice rooms, private `#cookie` channel, channel lock |
| Rollen verwalten · Manage Roles | Level-, Reaction-, Start- und Voter-Rollen vergeben, Kanalrechte für Tickets und Sprachräume · give level, reaction, join and voter roles, channel permissions for tickets and voice rooms |
| Server verwalten · Manage Server | Einladungen zählen (wer wen eingeladen hat), Einladungen bei Notfall-Abriegelung pausieren · invite tracking, pause invites during lockdown |
| Audit-Log anzeigen · View Audit Log | In den Logs anzeigen, wer etwas getan hat · show in logs who did something |
| Einladung erstellen · Create Invite | Einladungslink für Bann-Einsprüche · invite link for ban appeals |
| Spitznamen verwalten · Manage Nicknames | Feste Spitznamen (Moderation) · locked nicknames (moderation) |

## Moderation
| Recht · Permission | Wofür · What for |
|---|---|
| Mitglieder kicken · Kick Members | `/mod kick`, Strafstufen, Quarantäne · `/mod kick`, punishment steps, quarantine |
| Mitglieder bannen · Ban Members | `/mod ban`, Massenbann, Bann-Einsprüche · `/mod ban`, mass ban, ban appeals |
| Mitglieder im Timeout · Timeout Members | `/mod timeout`, Auto-Moderation, Votekick · `/mod timeout`, auto moderation, vote kick |
| Nachrichten verwalten · Manage Messages | Aufräumen, Auto-Moderation, erledigte Panels löschen · purge, auto moderation, remove finished panels |
| Nachrichten anpinnen · Pin Messages | Anleitung im `#cookie`-Kanal anpinnen · pin the guide in `#cookie` |

## Text
| Recht · Permission | Wofür · What for |
|---|---|
| Nachrichten senden · Send Messages (+ in Threads) | Antworten, Logs, Ankündigungen · replies, logs, announcements |
| Links einbetten · Embed Links, Dateien anhängen · Attach Files | Bilder für Ranglisten, Statistiken, Automat, Log-Dateien · images for leaderboards, statistics, slot machine, log files |
| Nachrichtenverlauf lesen · Read Message History | Panels aktualisieren, Logs · update panels, logs |
| Reaktionen hinzufügen · Add Reactions, Externe Emojis · Use External Emojis | Reaction Roles, Anzeigen · reaction roles, displays |
| @everyone und alle Rollen erwähnen · Mention All Roles | Ping-Rollen für Events, Termine, Ankündigungen (nur eingestellte Rollen) · ping roles for events and announcements (only roles you set) |
| Threads verwalten und erstellen · Manage and Create Threads | Tickets und Streitfälle in Threads · tickets and disputes in threads |

## Sprache · Voice
| Recht · Permission | Wofür · What for |
|---|---|
| Verbinden · Connect, Sprechen · Speak, Sprachaktivierung · Use Voice Activity, Video · Video | Sprachräume steuern (Rechte weitergeben), Sprachausgabe · control voice rooms (pass on permissions), voice output |
| Mitglieder stummschalten · Mute, taubschalten · Deafen, verschieben · Move Members | Votekick, Voice-Kick, Sprachräume, Wartezimmer · vote kick, voice kick, voice rooms, waiting room |

> Wichtig: Cookies Rolle muss in der Rollenliste **über** den Rollen stehen, die er vergeben soll (Level-, Voter-, Start-Rollen).
> *Important: Cookie's role must be **above** the roles it should give (level, voter, join roles).*
