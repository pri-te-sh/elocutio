# Roadmap

Elocutio is pre-alpha. The detailed scope and acceptance criteria live in
[`docs/PLAN.md`](docs/PLAN.md); this is the short version. Task-level execution
status, evidence, and the live dashboard live in
[`docs/PROGRESS.md`](docs/PROGRESS.md) and [`progress/tracker.json`](progress/tracker.json).

| Phase | Status | Outcome |
| --- | --- | --- |
| **Planning** | ✅ Done | Audit, plan, architecture, feature matrix, ADRs, prompt library, voice design |
| **M0 — Fork & spike** | 🚧 Partial | Rebranded app builds; TextEdit/Notes/Safari pass the overlay; OpenRouter key works; the system-wide rewrite works in TextEdit, Safari, and Chrome. The Chrome/Mail overlay remains; the inherited security review is done ([`docs/SECURITY-REVIEW.md`](docs/SECURITY-REVIEW.md)). |
| **M1 — LLM MVP** | 🚧 In progress | Local + LLM suggestions, card, accept/dismiss, onboarding, Keychain, usage log. Tone detection, the provider abstraction, and the golden-set harness are landing now. |
| **M2 — Inline + voice v0** | 🚧 Started | Widget count/AI action, tone presets, style card, accepted-edit learning; live mode, diff rewrite, the voice copy guard, and the 10-app matrix remain. |
| **M3 — Everywhere + uploads** | Planned | Chrome/Edge extension, assistant panel, compose/reply/summarize, multi-provider; voice sample uploads |
| **M4 — Personal + voice v2** | Planned | Style guide, brand voice, glossary, snippets, provenance, history; per-context voices |
| **M5 — v1.0** | Planned | Notarized DMG, signed updates, Homebrew, docs, security review |

## Platforms

macOS is the first target. The shared Rust core is designed for the rest from day one.

| Platform | Status | Notes |
| --- | --- | --- |
| **macOS** | v1 target | Menu-bar app, inline suggestions, Accessibility overlay |
| **Chrome/Edge** | M3 | Gmail, Notion, Slack, Linear; no Google Docs |
| **Windows** | Pre-release | Builds from source; Windows port milestones 1–3 merged, milestone 4 in review ([#23](https://github.com/pri-te-sh/elocutio/pull/23)). Checked in Notepad only; no signed installer yet. See [apps/windows](apps/windows/README.md) |
| **iOS** | Planned | Keyboard + share extensions; no cross-app access |
| **Android** | Planned | IME and/or AccessibilityService; Play policy review |
| **Safari/Firefox** | Later | WebExtension adaptation |

## Not in v1

Google Docs (canvas), plagiarism detection, AI-detector scores, enterprise
SSO/SCIM/DLP, Safari extension, cloud sync, cloud fine-tuning of user writing.
iOS and Android are planned after the macOS release. A contributor-led Windows
port is already on `main` as a pre-release; it is not part of the macOS v1
scope and will be released when it has a signed installer and a tested app
matrix.

## Brand and identity

The name, tagline, palette, typography, logo rules, and platform icons are in
[`docs/BRAND.md`](docs/BRAND.md). The source artwork is in `assets/brand/source/`;
regenerate platform icons with `python3 scripts/build-assets.py`.

## How to influence the roadmap

- 👍 React to issues that matter to you.
- Open a feature request with the problem, not just the solution.
- Join the discussion on the pinned roadmap issue (once Discussions is enabled).
