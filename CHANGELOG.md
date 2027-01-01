# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

### Added

- Durable notes (`.notes`, HMAC-chained) and durable login-limiter
  buckets (`.limiter`): both survive restart, fail closed on
  tamper, and restore `next_note_id` past deleted ids.
- `compact_state(app)`: compaction/expiry for notes, revoked,
  outbox, limiter, CSRF epochs, and an audit checkpoint line.
- Real loopback HTTP/1.1 transport (`http.blood`,
  `serve_loopback`, `BLOODSTACK_REFERENCE_APP_PORT`): strict
  parser/form decoder, 127.0.0.1 only, `http://` origin accepted
  only for loopback hosts.
- Durable clock floor from notes/limiter timestamps at boot.
- Integrated `main` (0.1.1, Blood 0.0.29, r8-r10 vendor/test
  updates) into `hardening/qc-pass` without dropping tests.

## [0.1.1] - 2027-01-01

### Changed

- Workspace toolchain pin moved from Blood 0.0.28 to Blood 0.0.29; package patch version bumped for the 0.0.29 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.0] - 2027-01-01

### Added

- Initial reference application: end-to-end composition of the vendored Bloodstack packages (template, auth, security, i18n, queue, orm, otel) in one binary, with NOTICE and SHA256SUMS release-gate preparation.
