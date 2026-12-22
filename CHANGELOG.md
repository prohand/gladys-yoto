# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

## [Unreleased]

## [2.4.4] - 2026-12-22

- Maintenance release, no functional change.

## [2.4.3] - 2026-11-16

- Maintenance release, no functional change.

## [2.4.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [2.4.1] - 2026-11-16

- Maintenance release, no functional change.

## [2.4.0] - 2026-10-25

### Added

- Each Yoto player is now a read-only Gladys music player: its "now playing" is the card loaded — title, author and cover (served through Gladys, never loaded by the browser from Yoto) — on three new features (`title`, `artist`, `artwork`), cleared when the card is removed. Existing players get them with **Update** in the Discover tab. No play/pause control: the public Yoto API has no such command.
- Search keywords for the Gladys catalog (Yoto Mini, audio cards, audiobooks, bedtime stories…).

### Changed

- Gladys 5.3.0 or later is now required (search keywords, music players).
- `@gladysassistant/integration-sdk` updated to 0.16.0.
- Pull requests run the store admission checks without the image check, and the Release workflow ends with the full check (image included) once the image is published.

## [2.3.1] - 2026-10-23

- Maintenance release, no functional change.

## [2.3.0] - 2026-10-13

### Added

- German and Spanish translations (configuration screen, messages, widgets, documentation).

### Fixed

- The English documentation names the Gladys screens as the Gladys interface does.

## [2.2.2] - 2026-10-12

### Changed

- `@gladysassistant/integration-sdk` updated to 0.15.0.
- Unchanged values are now skipped by the SDK's `publishChangedStates` (same hourly heartbeat), and the accepted poll frequencies come from the SDK's `DEVICE_POLL_FREQUENCIES` instead of a hand-copied list.

## [2.2.1] - 2026-10-08

### Fixed

- The connection badge turns green again at the next successful read after a transient error, instead of staying red until "Test the connection".
- A container started before the network was up never published the players to the Discovery tab: the Yoto account is now read again after 1, 5, then every 15 minutes until it succeeds.
- An access token Yoto refuses before its expiry (HTTP 401) is refreshed and the call replayed once; a new link is only asked for when Yoto refuses the refresh too.
- A refreshed token that could not be saved in Gladys is saved again on the next poll, and saving the Configuration screen no longer brings back an older token than the one in use (Yoto rotates the refresh token: the old one asked for a new link after a restart). A new Client ID still empties the tokens.
- A player removed from the Yoto account but still in Gladys no longer re-reads the whole account every minute (once per configured interval), and no Yoto call is attempted while no account is linked (it logged an error every minute per device).
- The status request sent to a player before a read now waits one second for its answer to reach the cloud; read at once, it was a wasted call.
- A card title Yoto failed to return is asked again after 10 minutes instead of showing the card id until the next restart.
- An unhandled promise rejection is logged instead of crashing the container.

### Changed

- Node.js 22 or later is required (`engines`); CI tests on Node 22 and 24 and builds the Docker image on pull requests.
- The Docker image fails its build when `npm ci` fails (no more `npm install` fallback) and drops the npm cache.
- Dependabot also proposes updates of the Docker base image.

## [2.2.0] - 2026-10-07

### Fixed

- A poll no longer fails when saving a refreshed Yoto token in Gladys fails: the new token is in memory and valid.

### Changed

- CI runs the store admission checks on pull requests; Dependabot proposes npm and GitHub Actions updates.
- Every release publishes a GitHub Release.

## [2.1.0] - 2026-10-06

### Added

- `SECURITY.md`: how to report a vulnerability.
- `CHANGELOG.md`, rebuilt from the release history.
- `CLAUDE.md`: guide for contributors and coding agents (commands, architecture, invariants).

### Changed

- Development dependencies updated to their latest versions (ESLint 10.12, Prettier 3.9.9, globals 17.13).

### Fixed

- A player added in Gladys after a first read ("Refresh now", a widget, a scene) now gets all its values at once: it is read when Gladys creates it, with every value republished.
- Stable values (Online, volume…) are republished once an hour, so Gladys no longer shows them as "no recent value".
- A value whose publication failed is retried on the next poll instead of waiting for it to change.
- The Release workflow re-runs Prettier on the manifest after `jq`, so a release no longer leaves `main` with a failing CI format check.

## [2.0.1] - 2026-09-27

### Fixed

- Sortir "Charging" de la catégorie batterie

## [2.0.0] - 2026-09-23

### Added

- Widgets, déclencheurs et actions de scène de Gladys 5.1

## [1.1.1] - 2026-09-02

First public release.

### Added

- Intégration externe Yoto pour Gladys Assistant
- Nouvelle image de couverture de l'intégration

### Fixed

- Passer au flux navigateur PKCE, Yoto a abandonné le device code
- Publier une fréquence de polling acceptée par Gladys
- Utiliser des catégories de feature connues de Gladys
- Set min/max on the Card playing text feature
- Considérer le lecteur branché comme "en charge"

[Unreleased]: https://github.com/prohand/gladys-yoto/compare/v2.4.4...HEAD
[2.4.4]: https://github.com/prohand/gladys-yoto/compare/v2.4.3...v2.4.4
[2.4.3]: https://github.com/prohand/gladys-yoto/compare/v2.4.2...v2.4.3
[2.4.2]: https://github.com/prohand/gladys-yoto/compare/v2.4.1...v2.4.2
[2.4.1]: https://github.com/prohand/gladys-yoto/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/prohand/gladys-yoto/compare/v2.3.1...v2.4.0
[2.3.1]: https://github.com/prohand/gladys-yoto/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/prohand/gladys-yoto/compare/v2.2.2...v2.3.0
[2.2.2]: https://github.com/prohand/gladys-yoto/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/prohand/gladys-yoto/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/prohand/gladys-yoto/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/prohand/gladys-yoto/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/prohand/gladys-yoto/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/prohand/gladys-yoto/compare/v1.1.1...v2.0.0
[1.1.1]: https://github.com/prohand/gladys-yoto/releases/tag/v1.1.1
