# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [2.1.2] - 2026-12-26

### Security

- Runtime dependency `ws` updated to 8.23.4 (GHSA-37g9-w4hg-h9qr: memory exhaustion through unbounded automatic pong replies).

### Fixed

- Memory growth: date formatters are now built once and reused instead of at every call.

## [2.1.1] - 2026-12-24

### Security

- Runtime dependency `ws` updated to 8.23.4 (GHSA-37g9-w4hg-h9qr: memory exhaustion through unbounded automatic pong replies).

## [2.1.0] - 2026-10-26

### Changed

- Requires Gladys 5.3.0 or later: the manifest declares search keywords for
  the new catalog of Gladys 5.3. Listed under the **Leisure, sport & games** and **Services** catalog categories.
- Integration SDK 0.16.

## [2.0.1] - 2026-10-22

### Security

- The image is rebuilt on the latest `node:24-alpine` (Node.js and Alpine
  security patches); development tools and CI actions up to date.

## [2.0.0] - 2026-10-15

## [1.0.0] - 2026-10-15

### Added

- Garmin Connect sign-in with your email and password, two-step verification
  (MFA) included, through the "Sign in" action. The session is kept in the
  integration volume and refreshed without the password.
- A "Garmin Connect" device per account with the values of the day: steps,
  step goal, distance, active calories, floors, intensity minutes, resting
  heart rate, average stress, Body Battery, SpO2, respiration, sleep duration
  and score, HRV, training readiness, weight, body fat and BMI.
- A device per Garmin product registered on the account (watches, bike
  computers, Index scales...): last synced device and time since its last
  sync.
- Scene triggers: activity completed (filter by activity type), daily step
  goal reached, Body Battery low, night of sleep recorded, new weigh-in,
  Garmin device synced.
- Scene actions: synchronize now, get the daily summary, get the last
  activity.
- Dashboard widgets: daily summary (live tiles), recent activities, health
  trend chart.
- Configuration actions: sign in, test the connection, synchronize now, sign
  out.
- English, French, German and Spanish texts and documentation.

[Unreleased]: https://github.com/gboulvin/Gladys-GarminConnect/compare/v2.1.2...HEAD
[2.1.2]: https://github.com/gboulvin/Gladys-GarminConnect/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/gboulvin/Gladys-GarminConnect/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/gboulvin/Gladys-GarminConnect/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/gboulvin/Gladys-GarminConnect/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/gboulvin/Gladys-GarminConnect/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/gboulvin/Gladys-GarminConnect/releases/tag/v1.0.0
