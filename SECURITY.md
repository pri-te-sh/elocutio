# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

**Preferred:** use GitHub's private vulnerability reporting on the **Security** tab of
<https://github.com/pri-te-sh/elocutio> ("Report a vulnerability"). This creates a
private advisory visible only to the maintainers.

If private reporting is unavailable, open a public issue that says only that you
have a security report and asks a maintainer to contact you, without any
details. A dedicated address, `security@elocutio.app`, is planned, but the
domain is not registered yet, so **that address does not receive mail**.

Include in your report:

- a description of the issue,
- steps to reproduce,
- affected version/commit,
- impact assessment,
- any suggested fix.

We aim to acknowledge within **72 hours** and provide a remediation plan within
**7 days**. Please give us reasonable time before public disclosure.

## Scope

In scope:

- API key storage and exposure
- Voice-sample storage, encryption, deletion, and excerpt leakage
- Local bridge authentication and origin checks
- Prompt injection leading to data exfiltration
- Update signature verification
- Text injection that corrupts user data
- Permission bypass (secure fields, blocked apps, excluded sites)
- Dependency vulnerabilities in shipped code

Out of scope:

- Issues requiring an already-compromised macOS or Windows system
- Social engineering
- Provider-side outages, pricing, or policy decisions
- Vulnerabilities in third-party models or providers
- "The model hallucinated an edit" (quality issue, not a security issue)
- Trademark or naming disputes (contact the maintainers directly)

## Design commitments

These are the guarantees the project holds itself to. The **Status** column
says which ones the current build actually provides, so this file never claims
a protection the code does not have yet.

| Commitment | Status |
| --- | --- |
| API keys are stored in the OS credential store (macOS Keychain, Windows Credential Manager), never in the config file or logs | **Implemented** (login Keychain, not the Data Protection keychain) |
| Keys are read only by the provider layer; the overlay and other webviews never receive them | **Implemented** — the overlay now runs in the main process, so this is enforced by code, not by a process boundary |
| The app makes network requests only to user-configured provider hosts | **Implemented** |
| No telemetry or third-party analytics by default | **Implemented** |
| Secure input fields (macOS) and password fields (Windows) are never read or modified | **Implemented** |
| Apps on the block list are never read or sent to a provider | **Implemented** in the backend; the list is empty by default and the Studio UI has no control for it yet |
| The usage log records metadata only, never your text | **Implemented** |
| Every outbound request is recorded in a local network log | **Partial** — chat requests and key checks are logged; the preset model-list lookup is not, and the Studio UI has no log viewer yet |
| The local bridge binds to `127.0.0.1`, requires a pairing token, and checks the `Origin` | **Planned (M3)** — no browser bridge exists yet. The macOS Apple on-device bridge on `127.0.0.1:11535` refuses browser requests but has no token |
| Updates are signed and verified before installation | **Planned (M5)** — the updater is removed for now, so there is no unsigned-update path |
| Voice samples are encrypted at rest | **Planned** — the current build stores only the aggregate style card, in a plain local file |
| Deleting a sample/profile cascades to derived data | **Implemented for the profile**; per-sample deletion arrives with M3 uploads |
| Only the style card is sent to providers, with a preview | **Partial** — only the style card is sent and no excerpts; the preview exists as a backend command but not in the Studio UI |

The inherited Harper code has been reviewed: see
[`docs/SECURITY-REVIEW.md`](docs/SECURITY-REVIEW.md). It found and fixed three
high-severity defects in the write path — clipboard data loss, a paste
read-back that accepted a corrupted result, and a default request the default
model rejected with an HTTP 400 — and left one medium item open for the M3
browser bridge: it needs a frame-size limit and a version envelope. The
Windows shell has not been reviewed yet (§10 of that document).

## Threat model

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) §14 for the threat table and
mitigations, and [`docs/PRIVACY.md`](docs/PRIVACY.md) for the data-flow model.

## Safe harbor

We will not pursue legal action against researchers who act in good faith, avoid
privacy violations and service disruption, and report findings privately. We will
credit reporters in the advisory unless they prefer to remain anonymous.
