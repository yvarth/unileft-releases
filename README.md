# Unileft Releases

Official release hub for the Unileft application.

This repository publishes:
- Public release notes and version history.
- Android APK downloads attached to official GitHub Releases.
- User-facing changes, fixes and improvements.
- Selected technical notes safe for public disclosure.

**Application:** https://unileft-app.be  
**Website:** https://www.unileft.be

## Download the application

Download the latest stable Android APK from the [Releases page](https://github.com/yvarth/unileft-releases/releases).

Install only APKs attached to official releases in this repository.

## Versioning

Unileft uses Semantic Versioning: `MAJOR.MINOR.PATCH`.

- **MAJOR**: incompatible changes or major platform milestones.
- **MINOR**: new functionality delivered compatibly.
- **PATCH**: bug fixes, security fixes and small improvements.

Pre-release identifiers:
- `-alpha.N`: early internal testing.
- `-beta.N`: beta testing.
- `-rc.N`: release candidate.

Examples: `v0.4.0-beta.1`, `v0.4.0-rc.1`, `v0.4.0`.

Until the first stable major release, versions remain in the `0.y.z` series. Version numbers describe public application releases, not individual internal deployments.

### Android build numbers

Every Android APK must have a monotonically increasing Android `versionCode`. The user-facing `versionName` should match the release tag. Never reuse a versionCode, including for rebuilt APKs.

## Release channels

| Channel | Purpose | Distribution |
|---|---|---|
| Beta | Pre-release testing | Clearly labelled pre-release |
| Release Candidate | Final validation | Clearly labelled pre-release |
| Stable | General availability | Latest non-prerelease release |

A beta release must never be presented as stable.

## Release contents

Each release should include:
1. Version, publication date and release channel.
2. Compatibility information.
3. User-facing summary.
4. New features, improvements and fixes.
5. Known issues, if any.
6. APK attachment, when available.
7. Appropriate public technical notes.

Never publish credentials, API keys, personal data, private endpoints, security-sensitive implementation details or internal moderation information.

## Repository structure

```text
.
├── README.md
├── CHANGELOG.md
├── VERSIONING.md
├── RELEASE_TEMPLATE.md
└── TECHNICAL_NOTES/
    └── README.md
```

Binary APKs should be attached to GitHub Releases, not committed to repository history.

## Integrity

Where possible, publish a SHA-256 checksum alongside each APK and verify it after downloading.

## Scope

This repository is a public distribution and release-information channel. It is not the source-code repository for the Unileft application.