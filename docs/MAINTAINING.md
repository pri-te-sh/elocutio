# Maintaining Elocutio

This is the repository and release checklist for maintainers. Product scope and
architecture live in [`PLAN.md`](PLAN.md) and [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Repository settings

- **Visibility:** public once the first public milestone is ready. The project is
  meant to be open source; do not keep it private after launch.
- **Description:** `An open-source, bring-your-own-key writing assistant for macOS.`
- **Website:** `https://elocutio.app` once the domain and site are live.
- **Topics:** `macos`, `writing`, `grammar-checker`, `ai`, `llm`, `openrouter`,
  `byok`, `privacy`, `tauri`, `rust`, `open-source`.
- **Social preview:** upload `assets/icons/social-preview.png` (1280×640).
- **License:** GitHub should detect Apache-2.0 from `LICENSE`; keep `NOTICE` visible.

## Security

- Enable **private vulnerability reporting** (Settings → Code security and analysis).
- Enable **Dependabot alerts** and **Dependabot security updates**; the version
  update config is in `.github/dependabot.yml`.
- Enable **secret scanning** and **push protection** if available.
- Do not enable third-party analytics or telemetry in the app.
- Read [`SECURITY.md`](../SECURITY.md) before responding to a report.

## Actions and branch protection

- Enable GitHub Actions for the repository. The CI workflow is
  `.github/workflows/ci.yml`.
- Require the `Rust (fmt, clippy, test)`, `Docs`, and `Web (Prettier,
  Svelte check/build)` jobs before merging to `main`.
- The app workflows run on pull requests, but only when their paths change,
  so do **not** make them required checks (a required check that never runs
  blocks the merge):
  - `macos-app.yml` runs on pull requests that touch `apps/macos/`,
    `crates/`, `packages/desktop-ui/`, `vendor/harper/`, the workflow, or
    `rust-toolchain.toml`, and can be started by hand.
  - `windows-app.yml` runs on pull requests that touch `apps/windows/` or the
    same shared paths, on pushes to `feat/windows-*` branches, and by hand. It
    checks, tests, and builds debug NSIS and MSI bundles on `windows-latest`.
- Protect `main`: require a pull request, at least one review, passing checks,
  and conversation resolution. Allow administrators to bypass only in an
  emergency.
- Prefer squash merges; keep the PR title as the commit subject.
- Require signed commits only if every contributor can sign; DCO sign-off is the
  baseline.

## CI minutes (GitHub Free)

The repository is public, so GitHub Actions minutes on standard runners are
free, macOS included. On a private repository GitHub Free includes 2,000
minutes a month and **macOS runners count at 10×**. Either way, keep runs to
what catches problems:

- `ci.yml` runs only on Ubuntu (root Rust checks, docs, Prettier, Svelte
  check/build) on pull requests and pushes to `main`, and skips changes that
  only touch the website (`index.html`, `assets/site`, `assets/video`,
  `assets/screenshots`).
- `macos-app.yml` runs once per change: on pull requests that touch the app,
  the shared crates, or the toolchain. It does not re-run on the merge to
  `main` or on release tags (the release workflow builds the app itself). Run
  it by hand from Actions → macOS app → Run workflow.
- `release.yml` runs only on `v*` tags, or by hand for a dry run.
- Run `just macos-check` locally before opening a macOS PR.
- Keep `timeout-minutes` on every job; superseded runs are cancelled by the
  concurrency groups.
- Do not add macOS matrix builds or a macOS job to routine CI without a budget
  review.
- Dependabot checks monthly, one grouped PR per ecosystem, and does not rebase
  open PRs when `main` moves (each rebase would re-run CI). Comment
  `@dependabot rebase` on a PR to refresh it before merging.

## Discussions

Enable Discussions with these categories:

- **Announcements** — releases and roadmap updates.
- **Ideas** — feature requests that are not yet issues.
- **Q&A** — setup, providers, and usage.
- **Show and tell** — voice profiles, style guides, workflows.
- **Development** — architecture and contribution discussion.

Link the roadmap issue from Announcements.

## Labels

Create these labels (the defaults `bug`, `enhancement`, `documentation`,
`good first issue`, and `help wanted` already exist):

| Label | Use |
| --- | --- |
| `needs-triage` | New issue, not yet reviewed |
| `area:macos` | Accessibility, overlay, menu bar, packaging |
| `area:voice` | Voice profiles, samples, style cards |
| `area:providers` | OpenRouter and other provider adapters |
| `area:extension` | Browser extension and bridge |
| `area:docs` | Documentation and website |
| `privacy` | Data flow, keys, samples, permissions |
| `blocked` | Waiting on an external decision or upstream |
| `good first issue` | Scoped, with pointers to the relevant files |

## Issue triage

1. Label new issues `needs-triage` within a few days.
2. Ask for a redacted diagnostics export, macOS version, app, and provider/model.
3. Reproduce in at least one Tier A app.
4. Convert accepted work into a scoped issue with acceptance criteria.
5. Mark `good first issue` only when the change is small and the files are known.
6. Close duplicates with a link; do not close "won't fix" without an explanation.

Never ask users to paste API keys, private text, or voice samples.

## Pull requests

- Use the PR template; require a test plan and a docs update when behavior changes.
- Run `just check` before merging.
- Keep [`progress/tracker.json`](../progress/tracker.json) current when a
  milestone gate moves; the live dashboard (`just progress-serve`) is the
  status of record. See [PROGRESS.md](PROGRESS.md).
- For UI changes, require a screenshot or short recording.
- For prompt changes, require golden-set metrics.
- For dependency additions, check license compatibility and maintenance status.
- Keep the `NOTICE` and Harper attribution intact.

## Platform releases

| Platform | Distribution | Gate |
| --- | --- | --- |
| macOS | Developer ID DMG + notarization + Tauri updater | M5 |
| Chrome/Edge | Chrome Web Store / Edge Add-ons | M3 |
| Windows | Signed installer/MSIX + updater | post-v1 |
| iOS | App Store / TestFlight | planned |
| Android | Google Play / direct APK for dev | planned |
| Safari/Firefox | App Store / AMO | later |

Do not announce a platform until its app matrix and store review are complete.

## Releases

Releases are built and published by `.github/workflows/release.yml`:

1. Update `CHANGELOG.md`.
2. Bump the version in `apps/macos/src-tauri/tauri.conf.json` (and keep the
   workspace and `package.json` versions in step).
3. Tag `vX.Y.Z` on `main` and push the tag. The workflow refuses a tag that
   does not match the app version.
4. The workflow builds a universal app, packages `Elocutio-macOS.dmg` plus a
   SHA-256 file with `scripts/package-macos.sh`, and creates the GitHub
   Release with install notes. Re-run it for an existing tag from Actions →
   Release → Run workflow.
5. The website and README link to
   `releases/latest/download/Elocutio-macOS.dmg`, so they pick up the new
   release without an edit. Keep the asset name, and do not mark releases as
   pre-releases: GitHub's "latest" link skips them.
6. Announce in Discussions.

**Signing.** With these repository secrets set, Tauri signs the app with
Developer ID and notarizes it, and users open it without a warning:
`APPLE_CERTIFICATE` (base64 of the Developer ID Application `.p12`),
`APPLE_CERTIFICATE_PASSWORD`, `APPLE_SIGNING_IDENTITY`, `APPLE_ID`,
`APPLE_PASSWORD` (an app-specific password), and `APPLE_TEAM_ID`. Without them
the app is ad-hoc signed: macOS shows "cannot verify" on first launch, users
approve it once in System Settings → Privacy & Security → Open Anyway, and the
Accessibility grant resets with every update.

Pre-alpha releases may ship ad-hoc signed, with those instructions in the
release notes. v1.0 must be Developer ID signed and notarized, and adds signed
Tauri updater artifacts and a Homebrew cask.

## Privacy and security invariants

These must remain true for every release:

- API keys are in the OS credential store (macOS Keychain or Windows
  Credential Manager, through `keyring`), never in `config.json`, SQLite, or
  logs.
- API keys are read only by the provider layer and never returned to a
  webview.
- A provider key is sent only to the host it was saved for, over HTTPS unless
  the host is loopback.
- Any loopback listener binds to `127.0.0.1` and refuses browser requests
  (`Origin` header) and foreign `Host` headers. Today that is the macOS Apple
  on-device bridge on port 11535; the planned browser bridge must add a
  pairing token as well.
- The app contacts only configured provider hosts. There is no update
  endpoint yet.
- No telemetry.
- Raw voice samples are never written to disk, and deleting the voice profile
  deletes its files and SQLite rows.
- Secure input fields (macOS) and password fields (Windows) are never read or
  written.
- Google Docs is not claimed as supported.
- `docs/PRIVACY.md` describes what the code does. A privacy property the code
  does not have yet goes under its Known gaps heading, not in the main text.

Targets that are **not** met yet, and must not be claimed until they are: the
Data Protection keychain (device-only, non-synchronizable), voice data
encrypted at rest, retention limits on usage and learned-edit data, and a
default block list for sensitive apps. See the Known gaps in
[`PRIVACY.md`](PRIVACY.md).

## Naming and trademark

- The product name is **Elocutio** (ADR-020).
- Complete US/EU/UK trademark clearance in classes 9 and 42 before launch.
- `elocutio.app` is planned but not yet registered; do not claim it until it is.
  `SECURITY.md` names `security@elocutio.app` only as a future fallback and
  says it does not receive mail yet; GitHub private vulnerability reporting is
  the working channel. Update both files when the domain and mailbox exist.
- Do not use Grammarly, Superhuman, or Harper logos or imply endorsement.
- Keep the "built on Harper" attribution and Apache-2.0 notices.

## Maintainer checklist (weekly)

- [ ] Triage new issues and PRs.
- [ ] Review Dependabot PRs; merge safe updates.
- [ ] Check CI and security alerts.
- [ ] Update `CHANGELOG.md` if `main` has user-visible changes.
- [ ] Verify the roadmap and pinned issues are current.
- [ ] Check that no secrets or private samples were committed.
