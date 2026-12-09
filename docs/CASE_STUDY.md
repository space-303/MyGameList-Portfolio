# MyGameList — product support case study

## The challenge

A useful game collection tracker must organize a library across multiple consoles and surface relevant games quickly. When catalog search becomes unreliable, users cannot easily find or add games. Crowded settings and profile screens also add friction to common tasks.

## My role

I direct the project with AI-assisted coding tools. I identify usability issues, define expected behavior, prioritize features, test Android builds and communicate problems and desired changes. I review GitHub build results and guide iterations. I do not claim to have independently authored every line of code.

## Example: improving catalog search

The v1.0.4 development update incorporates search reliability work that addresses empty precise results and console platform pagination. It retains exact-title-first matching, offers broader suggestions when appropriate, and keeps the number of Explore search requests bounded.

The project continued to use RAWG after its service recovered, rather than adding an unnecessary second catalog provider.

## Example: improving usability

Settings were grouped into consistent sections. Two large community-comparison lists on the profile were replaced by compact entries with counts and separate drill-down screens.

## Verification and limitations

The candidate (version 1.0.4, build 115) passed GitHub Actions static analysis, automated tests and Android APK compilation on December 4, 2026 (Mountain Time). Automated coverage includes search fallback and comparison navigation. Third-party service availability and physical-device behavior require separate validation.

## Transferable skills

- Describing defects, expected behavior and user impact.
- Translating requirements into actionable changes.
- Prioritizing usability and avoiding unnecessary complexity.
- Reviewing automated validation and documenting release limitations.
- Collaborating with AI-assisted development tools and using GitHub.

## Technologies

Flutter, Dart, SQLite, RAWG API and GitHub Actions.
