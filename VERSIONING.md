# Versioning Policy

Unileft uses a version format based on Semantic Versioning, adapted for the pre-1.0 development phase.

## Version format

`MAJOR.MINOR.PATCH`

Examples: `0.3.0`, `0.3.1`, `1.0.0`.

- **MAJOR:** incompatible changes or a significant product milestone once the product reaches 1.0.
- **MINOR:** new backward-compatible functionality.
- **PATCH:** backward-compatible bug fixes, small corrections and maintenance updates.

Before 1.0, the public API and product behaviour may evolve more rapidly. The `0.y.z` series communicates that the product is still in its initial development lifecycle.

## Pre-release identifiers

Use SemVer pre-release identifiers:
- `v0.4.0-alpha.1`
- `v0.4.0-beta.1`
- `v0.4.0-rc.1`

A pre-release is not a stable release. Mark it as a GitHub pre-release and clearly state its intended audience and limitations.

## Tag and display consistency

- Git tags use a leading `v`, for example `v0.3.0`.
- The application-facing version name should match the public release tag.
- Keep one canonical version string across the application, release notes and downloadable artifacts.
- The existing application history uses the display form `v0.3.00`. Before the next release, confirm whether this is intentional product formatting or a legacy format. Do not silently rewrite historical version identifiers. New Git tags should follow the canonical SemVer form once the team confirms the migration.

## Android build numbering

For Android packages:
- `versionName` should match the public application version.
- `versionCode` must be an integer that increases for every distributed build.
- Never reuse a previously distributed `versionCode`, including for test or hotfix builds.
- Record the package name, supported Android range and build number in the release description.

## Release assets

- Attach APKs and other distributable binaries to GitHub Releases, not to the Git repository.
- Do not commit generated binaries into the documentation repository.
- Provide SHA-256 checksums for downloadable assets whenever possible.
- Clearly label test, beta and production builds.
- Do not describe a build as production-ready unless it has passed the required release checks.

## Release readiness

Before publishing:
1. Confirm the deployed application version and release scope.
2. Verify each listed change against the deployed build.
3. Run relevant functional, regression, responsive and security checks.
4. Record known issues and incomplete validation honestly.
5. Check that release assets are correct and checksums match.
6. Review the release notes for personal data, secrets and internal-only details.
7. Publish the Git tag and GitHub Release only after approval.

## Historical compatibility

Existing release identifiers are historical records. Preserve them in the changelog even if they do not follow the canonical format. Any migration to a new format should be explicit and applied to future releases only.
