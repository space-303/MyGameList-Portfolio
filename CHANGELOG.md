# MyGameList changelog

This page records development milestones. An entry is not a claim that a version has been publicly released.

## v1.0.6 — build 117 · December 8, 2026

**Status:** development candidate; CI pending, not distributed.

- Six selectable dark theme presets with local persistence and previews.
- Consolidated Settings, including a shared category for provider API keys.
- Public release checks from the app, linking to release notes and Android APK downloads.
- Separate personal/public builds with permanent signing and certificate checks required for releases.

## v1.0.5 — build 116 · December 8, 2026

**Status:** automated analysis, tests and Android APK compilation passed; not distributed.

- Added user-managed API key setup links, masking, reveal and removal controls.
- Moved credentials to Android-backed secure storage with migration support.
- Introduced a separate public Android package to avoid replacing personal installations.

Device testing, permanent signing and distribution review remain outstanding.

## v1.0.4 — build 115 · December 4, 2026 (Mountain Time)

**Status:** development candidate; automated analysis, tests and Android APK build passed.

### Added
- Dedicated lists for community-rating comparisons, reached through compact profile entries displaying game counts.

### Improved
- Reorganized Settings into consistent functional sections.
- Preserved RAWG as the catalog provider after service recovery, avoiding an unnecessary additional integration.
- Incorporated the search and console-browsing reliability improvements from build 114.

### Fixed
- Search fallback for empty precise results and supported request failures.
- Console catalog pagination using supported page sizes.
- Settings navigation syntax and automated profile-navigation test assertions.

### Compatibility
- No database schema migration in this update. Existing library records are intended to remain intact.
- Existing private installation signing and backup requirements remain separate from future public distribution.

### Verification
- Flutter static analysis, automated tests and APK compilation passed in CI.
- Physical-device and live-provider verification are separate checks.
- No public APK has been published.

## v1.0.3 — build 114 · November 6–7, 2026

- Improved search fallback and console catalog loading.
- Added regression coverage for empty exact results, HTTP 400 recovery and pagination.
- Limited Explore search to at most two RAWG requests.

## Earlier v1.0.3 development

- Exact-title-first game search with optional broader suggestions.
- Catalog classification, edition grouping and optional DLC/duplicate review.
- Artwork previews and optional last-resort RAWG cover fallback.

## Earlier v1.0.2 development

- DLC tracking within base games with ownership and play status.
- Backup/export support and reversible moves of existing DLC entries.

Earlier version dates and distribution status have not been fully reconstructed.

## December 8, 2026 — portfolio launch

- Published the project overview, development case study and this changelog.
- No application code or Android build changes.
- Future public updates will distinguish added, improved, fixed and removed functionality, compatibility, test evidence and actual release availability.
