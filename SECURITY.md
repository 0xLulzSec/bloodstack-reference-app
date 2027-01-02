# Security Policy

`bloodstack-reference-app` (`bloodstack_reference_app`) — A reference
notes application in pure Blood composing the vendored Bloodstack
packages in `vendor/` into one request flow, with a loopback-only
HTTP/1.1 transport (`http.blood`).

This package follows the
[Bloodstack umbrella security policy](https://github.com/0xLulzSec/bloodstack/blob/main/SECURITY.md).
Where this file is stricter, this file wins for this package.

Blood is early pre-alpha, and this package inherits that reality.
This is a reference for wiring the pieces together, not a deployable
service, and **nothing here is audited or certified**. The HTTP
transport binds `127.0.0.1` only, sequentially, with no TLS; anything
non-loopback needs a TLS-terminating proxy in front. Production boot
requires operator-supplied secret, user table, clock, and state path
and refuses the public demo accounts; the demo accounts exist only
behind the explicit `App.new_demo` boot for tests and throwaway local
runs — never expose an app booted that way to a network. Do not treat
a green test or lint result from this package as a security audit of
your own code.

## Reporting a vulnerability

**Do not open a public issue for a security vulnerability.**

Report it privately. If this repository's GitHub private
vulnerability reporting form is enabled (Security tab → Report a
vulnerability), use it. Otherwise use the private contact below.

> Private security contact: **anonymous@rebirth666.com**.

A useful report includes:

- the package name and exact version, and the Blood toolchain version
  (`blood --version`);
- the affected component and the security property that fails;
- a minimal reproduction: code, configuration, and steps;
- the impact you observed, and the conditions needed to trigger it.

Please do not include real credentials, tokens, or private data from
third parties. Redact secrets and use synthetic values.

## Responsible disclosure

- Coordinated-disclosure window: **90 days** from the private report,
  or until a fix is released, whichever comes first. If a fix needs
  longer, maintainers will say so in the private thread and agree a
  new date with the reporter.
- Do not access, modify, or exfiltrate data that is not yours while
  testing. Test against your own installation and your own data.
- Do not run denial-of-service tests against infrastructure you do
  not own.
- Good-faith reporters are credited in the advisory and changelog,
  unless they ask not to be named.
- There is currently **no paid bug-bounty program**.

## What to expect from maintainers

Targets for an independently maintained project, not an SLA:

| Step | Target |
|---|---|
| Acknowledge a private report | within 7 days |
| Confirm or dispute the issue, with reasoning | within 14 days |
| Fix released, or a dated plan shared with the reporter | within 90 days |
| Public advisory with the fix | together with the fixed release |

## Supported versions

| Scope | Supported |
|---|---|
| This package | The **latest released version**, on the Blood toolchain version stated in its release notes. |
| Older releases | **Not supported.** Security fixes land in a new release; upgrade to the latest. |
| Unreleased branches and forks | Not supported. |
| Before the first tag | Only the current `main`; no version is labeled shipped. |
| Blood itself | Upstream — report toolchain vulnerabilities to the Blood project. |

## Declared surface

- Capabilities (`caps`): `[.Stdio, .Fs, .Random, .Env, .Clock, .Net]`
  in the manifest — the app reads operator configuration from the
  environment, persists queue/notes/limiter state to operator-chosen
  paths, and binds a loopback socket only when a port is configured
- FFI / native bridges: none
- Dependencies: the vendored packages under `vendor/` (path deps,
  pinned by `vendor.lock`); no network-fetched dependencies
- External services / data leaving the machine: none — welcome mail
  is drained into an in-process `mail_log`, not sent; traces are
  exported as OTLP JSON values to the caller

Operator secrets (session secret, account passwords, state paths)
are supplied at boot and must be protected like the data they guard;
the durable state files contain note contents and login-limiter
state. Anything beyond this declared surface is a defect; report it
as above.

## Scope

In scope: this package's code and its published release artifacts.
Out of scope: the Blood toolchain itself (report upstream),
third-party services this package merely connects to, and
vulnerabilities that require an attacker to already control the
machine, the deployment environment, or the application's own
secrets. When in doubt, report privately and let maintainers triage.
