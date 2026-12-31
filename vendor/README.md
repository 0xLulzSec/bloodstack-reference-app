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
| `bloodstack-otel/` | `traces.blood`, `export.blood`, `metrics.blood`, `logs.blood`, `propagation.blood` | example program, tests |
| `bloodstack-orm/` | `query.blood` | schema/model/connection/SQLite modules, example program, tests |

Notes on the selection:

- `webauthn.blood` is present because `auth.blood` and `crypto.blood`
  call helpers defined there; without it the auth package does not
  compile on its own.
- The ORM schema module references the connection type and its
  SQLite service, and the SQLite driver is C code behind FFI, so the
  query builder is the part that composes in pure Blood here.
- `bloodstack-auth/` and `blood-security/` are at 0.4.0: both carry
  the canonical v1 session/CSRF primitives (`primitives.blood` plus
  the session/CSRF sections of `auth.blood` / `security2.blood`), so
  a session or CSRF token minted through one package verifies
  through the other. The app mints and verifies through
  `bloodstack_auth`; passwords and headers go through
  `blood_security`.
- Updating a vendored package means re-copying its modules and
  re-running `blood test` at the root; there is no lockfile pinning
  these copies to an upstream revision.
