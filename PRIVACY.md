# Privacy policy

Ignite has no user account, no advertising and no telemetry. Your library, play time and settings stay on your PC.

## Stored locally

Everything Ignite stores is kept in the `Daten` folder of the installation (by default `%LOCALAPPDATA%\Programs\Ignite\Daten`): settings, play time, cached images and the logins of the platforms you connect. Login tokens are encrypted with Windows data protection (DPAPI). Ignite never stores passwords.

## Connections

- **Ignite server** (Cloudflare Worker) – game names or IDs are sent to look up game information and artwork from IGDB, TheGamesDB and ScreenScraper. The server sees your IP address for technical reasons; Ignite does not store or analyse it. It is only counted for a short time to prevent abuse (requests per minute).
- **Game platforms** – when you connect an account (Steam, Epic Games, GOG, Ubisoft, EA, Battle.net, Xbox …), Ignite communicates directly with that platform to load your library, play time and achievements. Their privacy policies apply.
- **GitHub** – checking for and downloading Ignite updates, downloading emulators.
- **Emulator websites and Sony** – downloading emulators from their official pages and the PlayStation 3 system software for RPCS3.
- **cdn.jsdelivr.net** – trailer playback (hls.js, dash.js).
- **SteamGridDB** – only if you enter your own API key.
- **Built-in store** – the store is the Instant Gaming website, opened with an affiliate link. Instant Gaming's privacy and cookie policies apply there.

## Your data

Ignite keeps no personal data on its own servers. You can delete everything yourself: disconnect accounts in the settings, or delete the `Daten` folder – the uninstaller asks whether to remove it.
