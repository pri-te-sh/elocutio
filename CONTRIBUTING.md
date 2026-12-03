# Contributing to Elocutio

Thanks for being here. Elocutio is an early, open-source project, and the highest-leverage contributions are **product feedback, platform testing, prompts/evaluation, and docs** — not only code.

> **Status: pre-alpha.** The desktop app is being scaffolded on a fork of Harper. Expect the architecture and interfaces to move. For anything larger than a small fix, open an issue first so we can agree on the approach.

## Ways to help

- **Product feedback:** which apps, writing tasks, and tones matter most to you?
- **Platform testing:** try builds in Mail, Word, Pages, Slack, Chrome, Notion, Obsidian, and tell us what breaks.
- **Voice testing:** upload a few writing samples and tell us whether the style card sounds like you.
- **Rule packs:** style-guide YAML, glossaries, and AI-phrase lists.
- **Prompts and evaluation:** golden-set items, prompt improvements with measured results.
- **Code:** Rust (providers, analysis, macOS platform), TypeScript/Svelte (UI, extension), docs.
- **Docs:** fixes, screenshots, tutorials, and translations.

Look for issues labelled `good first issue` and `help wanted`.

## Development setup

Prerequisites on every platform:

- Rust 1.98+ via rustup (the pinned version is in `rust-toolchain.toml`)
- Node.js 22+ and pnpm 11+
- Python 3.11+ (docs and progress checks)
- Tauri 2 prerequisites for your OS: <https://tauri.app/start/prerequisites/>
- `just` (optional, recommended; the recipes assume a Bash shell)

For the macOS app:

- macOS 14+ with Xcode Command Line Tools
- Full Xcode (recommended; required for signing/notarization)

For the Windows app (pre-release, see [`apps/windows/README.md`](apps/windows/README.md)):

- Windows 11 with the Microsoft C++ Build Tools and WebView2 (both covered by the Tauri prerequisites)

The root workspace checks (`just check`) run on macOS, Linux, or Windows. Each
app can only be built on its own OS.

```bash
git clone git@github.com:pri-te-sh/elocutio.git
cd elocutio
./scripts/bootstrap.sh   # check tooling, install JS deps, run the tests
just check               # fmt + clippy + tests + docs + prettier
```

Useful tasks:

| Command | What it does |
| --- | --- |
| `just bootstrap` | Check tooling, install dependencies, run tests |
| `just check` | Every check CI runs |
| `just test` | Rust tests |
| `just fmt` | Format Rust and JS/JSON/YAML |
| `just build` | Build the Rust workspace |
| `just macos-check` | Type-check the macOS frontend and Tauri backend |
| `just macos-build` | Build an unsigned debug `Elocutio.app` |
| `just macos-dev` | Run the macOS shell in development mode |
| `just macos-release` | Build an optimized app and DMG for this Mac |
| `just assets` | Regenerate app/platform icons from brand sources |
| `just fetch-upstream` | Shallow-clone Harper v2.13.0 into `.upstream/` |
| `just dev-cert` | Create a stable self-signed certificate for TCC |
| `just progress` | Build the static progress dashboard snapshot |
| `just progress-serve` | Serve the live progress dashboard |
| `just progress-check` | Validate the progress ledger and run its tests |

Without `just`, the root workspace checks are:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all
python3 scripts/check_docs.py
python3 scripts/progress.py validate
python3 -m unittest discover -s scripts -p "test_*.py"
pnpm format:check
```

`crates/elocutio-desktop` and the app shells are separate cargo projects,
excluded from the root workspace, so `cargo test --all` does not build them.
Check them on the OS they target:

```bash
# Shared desktop backend (macOS or Windows)
cargo test --manifest-path crates/elocutio-desktop/Cargo.toml

# macOS app
pnpm --filter @elocutio/macos check
pnpm --filter @elocutio/macos build
cargo clippy --manifest-path apps/macos/src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test --manifest-path apps/macos/src-tauri/Cargo.toml

# Windows app
pnpm --filter @elocutio/windows check
pnpm --filter @elocutio/windows build
cargo clippy --manifest-path apps/windows/src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test --manifest-path apps/windows/src-tauri/Cargo.toml
```

Build the frontend (`pnpm --filter @elocutio/<os> build`) before the app's
cargo commands: Tauri embeds the built UI. The `macos-app.yml` and
`windows-app.yml` workflows run these on pull requests that touch the app or
the shared code.

The macOS app builds and runs. macOS will prompt for Accessibility at runtime; development builds should use the stable self-signed certificate so TCC does not reset on every rebuild. The overlay is not yet supported in Chrome or Mail — see [M0 verification](docs/M0-VERIFICATION.md). The Windows app builds from source as a pre-release; see [`apps/windows/README.md`](apps/windows/README.md).

## Repository layout

```text
crates/elocutio-core       domain types and the suggestion model
crates/elocutio-analysis   span resolution and chunking
crates/elocutio-llm        provider-agnostic request/response types
crates/elocutio-voice      local voice profiles and style cards
crates/elocutio-store      SQLite schema and repositories
crates/elocutio-bridge     browser-extension protocol
crates/elocutio-platform   shared capture/injection/overlay traits
crates/elocutio-desktop    shared Tauri backend for macOS and Windows (own cargo project)
packages/desktop-ui        shared Svelte UI (@elocutio/desktop-ui)
apps/macos                 macOS shell: Accessibility broker, pasteboard, Apple model bridge
apps/windows               Windows shell: UI Automation broker, clipboard (pre-release)
apps/ios                   iOS app + keyboard extension (planned)
apps/android               Android app + accessibility service (planned)
vendor/harper              vendored harper-core subset (Apache-2.0)
extensions/chrome          Manifest V3 extension (planned, M3)
docs/                      audit, plan, architecture, prompts, privacy
progress/                  progress ledger and dashboard
research/                  source material and citations
scripts/                   bootstrap, docs check, signing, upstream fetch
```

## Code guidelines

- **Rust:** `cargo fmt`, `cargo clippy -- -D warnings`, typed errors instead of `unwrap()` in library code.
- **TypeScript/Svelte:** strict mode, no `any` unless justified.
- Keep provider-specific logic inside `elocutio-llm` adapters; the analysis pipeline must be provider-agnostic.
- Never log user text, API keys, voice samples, or full provider payloads. Log hashes, token counts, and status.
- New user-visible behavior needs a test and a docs update.
- Do not add a dependency without checking its license (Apache-2.0-compatible) and maintenance status.
- Prefer small, reviewable changes over large rewrites.

## Prompt changes

Prompts are code:

1. Bump `prompt_version` in the affected task.
2. Run the golden set (the eval harness lands in M1).
3. Include before/after metrics (span F0.5, resolution rate, over-edit rate, cost) in the PR.
4. Do not merge a prompt change that drops F0.5 by more than 2 points or resolution by more than 5 points without discussion.

## Commits and pull requests

- Small, focused commits with a clear message.
- One logical change per PR; include a test plan.
- Link the issue; describe user-visible changes and risks.
- Add or update tests and docs.
- Sign off your commits: `git commit -s` (DCO). By contributing, you agree your contribution is licensed under Apache-2.0 and that you have the right to submit it.
- UI changes need a screenshot or short recording.
- Never include API keys, private text, or voice samples in a PR or issue.

## Maintainer docs

Repository settings, labels, triage, and release steps are in [docs/MAINTAINING.md](docs/MAINTAINING.md).

## Upstream (Harper) changes

Elocutio is a fork of Harper. Keep patches small and documented in [`UPSTREAM.md`](UPSTREAM.md). If a fix is generic (Accessibility, overlay geometry, highlighter), consider sending it upstream first — it reduces our merge burden and supports the project we depend on.

## Code of conduct

All participation is covered by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Security

Do not report vulnerabilities in public issues. See [SECURITY.md](SECURITY.md).
