# Vendored packages

Each directory here is a verbatim copy of the listed modules from the
package of the same name, under that package's own `LICENSE` (copied
alongside). The only edits are to each `package.blood`: entry points
and example programs were dropped, capabilities were narrowed to what
the copied modules use, and the toolchain pin moved to the root
`workspace.blood`, which is where a workspace requires it.

| Directory | Modules copied | Left out |
|---|---|---|
| `bloodstack-template/` | `template.blood` | example program, tests |
| `bloodstack-auth/` | `auth.blood`, `crypto.blood`, `webauthn.blood`, `primitives.blood` | SAML module, example program, tests |
| `bloodstack-i18n/` | `i18n.blood`, `gettext.blood` | example program, tests, locale files |
| `bloodstack-queue/` | `queue.blood` | AMQP/Kafka/client/wire modules, example program, tests |
| `blood-security/` | `security.blood`, `security2.blood`, `security3.blood`, `argon2.blood`, `primitives.blood` | example program, tests |
| `bloodstack-otel/` | `traces.blood`, `export.blood`, `metrics.blood`, `logs.blood`, `propagation.blood`, `sanitize.blood` | example program, tests |
| `bloodstack-orm/` | `query.blood` | schema/model/connection/SQLite modules, example program, tests |

Notes on the selection:

- `webauthn.blood` is present because `auth.blood` and `crypto.blood`
  call helpers defined there; without it the auth package does not
  compile on its own.
- The ORM schema module references the connection type and its
  SQLite service, and the SQLite driver is C code behind FFI, so the
  query builder is the part that composes in pure Blood here.
- Resynced 2026-12-31 (audit) from the current sibling package
  checkouts: `bloodstack-template` 0.2.0→0.4.0 (contextual
  escaping/safe_url), `bloodstack-queue` 0.3.0→0.4.0 (lease
  fencing tokens; `drain_jobs` presents `job.lease_token`),
  `bloodstack-otel` gains `sanitize.blood`, and auth/security/
  i18n/orm modules are the current copies (no reverse drift).
  Packages were still being fixed in parallel at sync time, so
  this is the latest available snapshot, not a guarantee against
  further drift — re-copy and re-run `blood test` after those
  fixes land. (r8: the auth manifest label was realigned to the
  sibling's 0.5.0 bump; the copied modules were already
  byte-identical to the sibling checkout.)
- `bloodstack-auth/` is at 0.5.0 and `blood-security/` at 0.4.0: both carry
  the canonical v1 session/CSRF primitives (`primitives.blood` plus
  the session/CSRF sections of `auth.blood` / `security2.blood`), so
  a session or CSRF token minted through one package verifies
  through the other. The app mints and verifies through
  `bloodstack_auth`; passwords and headers go through
  `blood_security`.
- Updating a vendored package means running
  `scripts/sync-vendor.sh <siblings-dir>` from the repo root: it
  re-copies the modules above from clean sibling checkouts
  (dirty sources are refused), regenerates `vendor.lock` with
  each source commit/branch plus the SHA-256 of every vendored
  file, and CI verifies those hashes before check/test. Re-run
  `blood test` at the root after a sync.
- Last sync (2026-12-31, hardening/qc-pass): template
  7342b86, auth 4712d0e, i18n 19b4098, queue 70f696e (main),
  security 58b9784, otel 504d28a, orm b7fd776 -- full commits
  in `vendor.lock`. Source packages were still being fixed in
  parallel, so re-sync once their hardening branches land.
- r10: `bloodstack-template` and `bloodstack-queue` re-copied
  verbatim from the landed siblings (both 0.4.0, wave23 template
  url-assembly/context-lint fixes and queue differential WAL-tail
  classification with counter-advance fencing); the r9 in-flight
  note above is closed.
- r11: `blood-security` (`argon2.blood`, `security2.blood`),
  `bloodstack-i18n` (`i18n.blood`), `bloodstack-queue`
  (`queue.blood`), and `bloodstack-template` (`template.blood`)
  re-copied verbatim from the landed siblings (versions
  unchanged: security 0.4.0, i18n 0.3.0, queue 0.4.0, template
  0.4.0); all other vendored files were already byte-identical.
- Updating a vendored package means re-copying its modules,
  regenerating `../vendor.lock.json` (SHA-256 pin of every
  vendored file; modules/LICENSE verbatim, narrowed manifests
  pinned as-is), and re-running `blood test` at the root.
