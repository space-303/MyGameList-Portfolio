# API setup and privacy

MyGameList uses your own provider credentials rather than a shared developer key. The public Android build is not yet available; this guide describes the planned setup.

## RAWG (optional for local use)
1. Visit [RAWG API](https://rawg.io/apidocs) and register for your own key under the provider's terms.
2. In MyGameList, open **Settings → Game Catalog → RAWG game database**.
3. Paste the key and save. Online search, console browsing and metadata require a working key and internet access.
4. Use the eye icon to reveal or hide the key and Remove key to disconnect.

## SteamGridDB (optional artwork)
1. Sign in to [SteamGridDB](https://www.steamgriddb.com/) and obtain an API key from [API preferences](https://www.steamgriddb.com/profile/preferences/api).
2. Open **Settings → Library Tools → Cover artwork** and enter the key.
3. Save it; use the visibility control or remove it when desired.

Build 116 passed automated checks for Android-backed encrypted credential storage and default masking; device testing remains outstanding. The next candidate groups both keys under Settings → Catalog & providers. Provider requests necessarily send the relevant credential to that provider. Never share your key, screenshot it, or include it in a repository or library export. No developer API key is supplied.

## Without API keys
Manual game entry, local collection management, ratings, statuses, statistics and local backups are designed to work without online catalog access. External artwork requires connectivity and is subject to availability and provider rights. Users are responsible for their own accounts, limits and applicable provider terms. MyGameList is not affiliated with RAWG or SteamGridDB. No third-party cover collection is planned to be bundled in the APK.
