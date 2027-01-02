# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

## [0.1.2] - 2027-01-02

### Changed

- Workspace toolchain pin moved from Blood 0.0.29 to Blood 0.0.30; package patch version bumped for the 0.0.30 retest. Vendored package versions aligned with their source packages and vendor.lock.json toolchain, versions, sizes, and hashes regenerated. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.1] - 2027-01-01

### Changed

- Workspace toolchain pin moved from Blood 0.0.28 to Blood 0.0.29; package patch version bumped for the 0.0.29 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.0] - 2027-01-01

### Added

- Initial reference application: end-to-end composition of the vendored Bloodstack packages (template, auth, security, i18n, queue, orm, otel) in one binary, with NOTICE and SHA256SUMS release-gate preparation.
