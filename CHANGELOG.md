# Changelog

All notable changes to this project will be documented in this file.

The format loosely follows Keep a Changelog recommendations.

## [Unreleased]

### Fixed
- Payment callbacks keep working after a plugin update. The callback URL is now fixed (`/iftp_ff_callback`), and the URLs with a version number (such as `/iftp_ff_1_0_0`) still work.

## v1.0.1 - 2026-12-21

### Added
- Support for the ifthenpay dark logo variant (`SmallImageUrlDark`) of each payment method, shown automatically on the Fluent Forms dark theme.

### Changed
- Admin styling now follows the Fluent Forms 7 light and dark themes (borders, checkboxes, select and activate button).
- Admin script refactored to detect fields in both Fluent Forms 6 and 7.
- Updated WordPress.org screenshots.

### Fixed
- Compatibility with Fluent Forms 7 payment methods table and default method selector (thanks to @s3rgiosan in #4).
- Payload class namespace and file path to follow PSR-4 standards (thanks to @s3rgiosan in #5).
- Light and dark mode UI styling compatibility adjustments for Fluent Forms 7.

## v1.0.0 - 2026-07-16

- Initial stable release.

<!-- Future versions:
## [Unreleased]
### Added
### Changed
### Fixed
### Security
-->
