# MyGameList

**A personal Android app for organizing, tracking and discovering video games.**

Flutter · Dart · SQLite · RAWG API · GitHub Actions

MyGameList is an offline-first game collection tracker designed around the needs of players with libraries spanning multiple consoles. This repository showcases the project, development process and verified build milestones.

## Features

| Area | Functionality |
| --- | --- |
| Game library | Cover-first browsing, play status, search, filters, sorting and personal ratings |
| Discovery | RAWG catalog search, console browsing and manual game entries |
| Downloadable content | Track owned and played DLC within its base game |
| Profile | Collection statistics, genre insights and personal versus community ratings |
| Play suggestions | Filtered recommendations from backlog and on-hold games |
| Data portability | JSON backup and restore, CSV export and local SQLite storage |

## My role

I'm Richard Allen, a customer support and operations professional with an interest in technology and product usability. I direct this personal project using AI-assisted development tools: defining requirements, prioritizing improvements, testing Android builds, reproducing and communicating issues, and reviewing build results.

This is hands-on personal project experience, not professional software engineering employment.

## Development spotlight

Version 1.0.4 focuses on improving catalog search reliability, organizing Settings, and making community-rating comparisons easier to navigate. Read the [project case study](docs/CASE_STUDY.md) for the problem, approach, and verification.

## Current build status

| Item | Status |
| --- | --- |
| Latest verified candidate | v1.0.5 (build 116) |
| Static analysis | Passed |
| Automated tests | Passed |
| Android APK compilation | Passed |
| Public APK | Not yet published |

Build 116 passed automated analysis, tests and APK compilation on December 8, 2026 (Mountain Time). Build 117 is in development; its checks are pending. These results do not establish that every interaction or external service has been tested on a physical device.

## Project documentation

- [API setup and privacy](docs/API_SETUP.md) — bring your own provider keys; offline use.
- [Changelog](CHANGELOG.md) — features, improvements, fixes and build status.
- [Product support case study](docs/CASE_STUDY.md) — development and troubleshooting approach.

## Availability

This is the public project showcase. The working source repository is private. A separate public demonstration candidate is in preparation. Build 116 passed CI with user-managed API keys and secure credential storage; build 117 adds the visual refresh and planned in-app update checks, pending verification. Publication remains subject to security, device testing, signing and third-party distribution review. No APK is available here yet.

MyGameList stores the collection locally. Catalog search and remote artwork depend on external services; metadata and artwork remain subject to their respective providers' rights and terms.

MyGameList is an independent personal project, not affiliated with RAWG or any game publisher.
