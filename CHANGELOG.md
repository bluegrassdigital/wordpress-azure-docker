# Changelog

All notable changes to this project are recorded here.

The format follows Keep a Changelog. Semantic Versioning is used where it fits the release process.

#### [Unreleased]

#### v2026.12.10

- Updated Apache to the Debian Bookworm security release that fixes CVE-2026-137827 and the other Apache 2.4.72 vulnerabilities.
- Refreshed Debian packages on every publish build and blocked publication if Apache is older than the patched Bookworm package.
- Added production and development images for PHP 8.5 and 8.6, with CI coverage for PHP 8.3 through 8.6.
- Removed the APCu extension from production and development images.

#### v2025.08.25

- Weekly maintenance release with the latest upstream updates

#### v2025.08.21

- CI: Build on pushes to `main` or `master` and tag `:latest` variants
- CI: Keep weekly scheduled rebuilds in place
- CI: Add Trivy scanning in report-only mode for prod and dev images
- Docs: Add `LICENSE` and the initial `CHANGELOG.md`
