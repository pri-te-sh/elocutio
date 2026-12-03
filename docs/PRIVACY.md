# Privacy

**Principle:** local-first, provider-optional, and verifiable.

Elocutio is a desktop app, not a service. There is no Elocutio account, no Elocutio inference backend, no telemetry, and no update check. The only network requests go to the model provider you configure: chat requests, a key check, and a model-list lookup when you pick a provider preset.

This page describes **what the code on `main` does today**, not a target state. Where the code falls short of what a privacy page should promise, the shortfall is listed under [Known gaps](#known-gaps) rather than written up as if it were done.

---

## Where data lives

Everything Elocutio stores is in one folder, `dirs::config_dir()/elocutio`:

| OS | Folder |
| --- | --- |
| macOS | `~/Library/Application Support/elocutio/` |
| Windows | `%APPDATA%\elocutio\` (the **Roaming** AppData folder) |

API keys are the exception: they are in the OS credential store, never in this folder (see [Keys](#keys)).

## Data flows

| Data | Where it goes | When | User control |
| --- | --- | --- | --- |
| Text being checked | Your chosen provider, or nowhere in local-only mode / Apple Foundation Models / Ollama Local | When you trigger analysis, or after a typing pause if you turn on Analyze as I write | Per-app on/off, the auto-enable-new-apps toggle, local-only mode |
| Selected text / context | Your chosen provider | When you use Rewrite Selection | Tone preset, voice toggle, local-only mode |
| API keys | macOS Keychain or Windows Credential Manager, service `app.elocutio.provider.*`, one item per provider host | When you enter a key | Replace in Studio → Privacy & AI |
| Settings | `config.json`: provider kind, base URL, model, custom instruction, budget and cost cap, the list of apps Elocutio has seen and whether each is on, and the block list | When you change a setting, or when an app is auto-enabled | Edit in Studio |
| Usage & token ledger (time, model, tokens, cost) | `usage.jsonl`, copied into the `ai_token_usage` table in `elocutio.sqlite3`. **No user text.** | After each request | No reset control yet ([gap](#known-gaps)) |
| Network log (time, host, provider, model, tokens, cost, success) | `network-log.jsonl`, the newest 1,000 entries. **No user text.** | After each chat request and key check | No viewer in the Studio UI yet ([gap](#known-gaps)) |
| Personal dictionary & rule overrides | `user_dictionary.txt` and `config.json`, copied into the `personal_dictionary` and `editorial_rules` tables | When you add words or toggle rules | Search, edit, bulk-import, or delete in Lexicon |
| Suggestion events (rule, category, edit sizes, times seen) | `suggestion-events.jsonl`, the newest 5,000 events. **No user text.** | When you act on a suggestion | Clear command exists; no Studio control yet |
| Learned edits (the original and replacement text of edits you accept, dismiss, or change) | `voice-feedback.jsonl`, copied into the `learned_edit_events` table | Only while voice learning is on | Deleted with the voice profile |
| Voice samples (uploads/pastes) | Never stored raw; analyzed in memory, then discarded | When you add them | — |
| Voice style card & traits | `voice-profile.json`, copied into the `voice_dna_traits` table; the style card is sent to your provider on voice-aware rewrites | When you use "Use my voice" | Deleted with the voice profile |
| Undo snapshot | `last-edit-undo.json`: the **whole field's text** before and after the last applied edit | When a suggestion or rewrite is applied | Deleted when you undo; otherwise kept until the next applied edit replaces it |
| Prepared rewrite | `pending-rewrite.json`: the **selected text** and its rewrite | When you preview a rewrite | Deleted when you apply or discard it |
| LLM suggestion cache | `llm-cache.json`: a hash of the field text, the model, and each suggestion's quoted text, replacement, and explanation | After each analysis | Overwritten by the next analysis; deleted the first time it is read after 24 hours |
| App matrix record | `app-matrix.json`: which apps passed which checks | When a verification is recorded | — |
| Crash reports | Nowhere. There is no crash reporter. | — | — |

**Not collected:** analytics, device identifiers, advertising IDs, location, contacts, calendar, screen contents, or keystrokes.

**Local SQLite database (`elocutio.sqlite3`).** It mirrors the files above so Studio can query them. Its tables are:

| Table | Contents |
| --- | --- |
| `personal_dictionary` | Your dictionary words |
| `editorial_rules` | Rules you turned off |
| `learned_edit_events` | The original and replacement text of learned edits, copied from `voice-feedback.jsonl` |
| `voice_dna_traits` | Learned voice traits and your overrides |
| `user_preferences` | Dialect, tone, custom instruction, provider base URL and model, budget, cost cap |
| `ai_token_usage` | Per-request time, model, token counts, and cost |
| `encrypted_credentials` | Legacy only. Older builds kept API keys here; the app moves any row it finds into the credential store and deletes it. New keys are never written here. |
| `schema_meta` | The schema version |

The database is not encrypted.

---

## Voice learning

Voice learning is **off by default**. When you enable it:

- **Samples stay on your computer during analysis and are then discarded.** v0 stores only the aggregate style card as a local JSON file; it is not encrypted at rest. Encryption at rest and a features-only mode remain roadmap work.
- **Only the style card is sent to your provider**, and only when a voice-aware rewrite runs. The current build sends no excerpts: exemplar retrieval is M3 work. Every rewrite is checked against a **copy guard** before it is applied, so a response that repeats your samples back at you is refused.
- **Deleting the profile** removes the style card, the feedback log, the voice events, and the learned rows in `elocutio.sqlite3`. The backend command exists; the current Studio UI has no button for it yet ([gap](#known-gaps)).
- **We never fine-tune a cloud model on your writing.** The profile is a local style card, not training.
- **We never infer sensitive attributes** (gender, age, ethnicity, personality) from writing.
- **Secure fields are never read**, so nothing is learned from them. Password managers and other sensitive apps are **not** excluded by default; see [Apps Elocutio reads](#apps-elocutio-reads).
- **AI-generated text you accept unchanged is down-weighted** so the profile does not converge on the model's voice. A model-authored edit carries one tenth the weight of your own.
- **Dismissing a suggestion is a negative signal.** Five dismissals in one category suppress that category's edits.

Voice is intended for your own writing or a brand you are authorized to represent. Uploading someone else's writing to impersonate them is prohibited by the acceptable-use policy.

## Voice retention

| Data | Default | Configurable |
| --- | --- | --- |
| Raw samples | Never stored; only 8-gram fingerprints are kept | Delete the profile |
| Style card / traits | Until the profile is deleted | Reset learned values, override any trait |
| Exemplars | Not stored, not sent | — |
| Voice feedback (`voice-feedback.jsonl`) | Your edits' text, truncated to 240 characters; entries older than 365 days are pruned; weighted with a 180-day half-life | Disable learning; delete the profile |
| Learned edits (`learned_edit_events` table) | The same text, **not pruned by age**: rows stay after the `.jsonl` entry is pruned ([gap](#known-gaps)) | Delete the profile |
| Voice events (`voice-events.jsonl`) | Rating, tone choice, or override key; no text | Delete the profile |

## Cross-device

There is **no cloud sync** and no export/import yet. The voice profile and settings are plain JSON files, so they can be copied by hand. If optional sync is added later, it will be end-to-end encrypted and opt-in; the server will never be able to read samples or profiles.

On Windows, the data folder is in Roaming AppData. On a PC with a roaming profile (common on managed work machines), Windows copies that folder, including the undo snapshot and the SQLite database, to the profile server at sign-out. Elocutio does not do this itself, but it does not prevent it either ([gap](#known-gaps)).

---

## Apps Elocutio reads

Elocutio reads the focused text field only in apps that are **enabled**. Two settings decide that:

- **Auto-enable new apps** is **on by default**. The first time you focus a text field in an app Elocutio has not seen, the app is added to the list and turned on. You can turn this off in Studio → Apps, or turn off any app individually.
- **The block list** is a hard stop. A blocked app is never read, never linted, and never sent to a provider, even if it is also enabled, and it is never auto-enabled. Blocking an app also turns it off. The block list is **empty by default**, and the current Studio UI has no control for it yet ([gap](#known-gaps)).

So today, **nothing excludes terminals, password managers, or other sensitive apps by default**. A field the OS marks as secure is always refused (see [Permissions](#permissions)), but a password manager's search box, a terminal, or a notes field holding secrets is read like any other app once it is enabled. Turn off auto-enable, or turn off such apps in Studio → Apps, if that matters to you.

---

## Permissions

### macOS

| Permission | Why | What it allows | What it does not allow |
| --- | --- | --- | --- |
| Accessibility | Read the focused text field and replace text | Reading the focused element's value/selection; setting the value or pasting | Reading keystrokes; Elocutio does not request Input Monitoring |
| Screen Recording | Not requested | — | — |
| Input Monitoring | Not requested | — | — |
| Automation | Not requested | — | — |

Elocutio refuses to read or write when `IsSecureEventInputEnabled()` is true or the focused element's subrole is `AXSecureTextField`.

### Windows

Windows needs no permission prompt: UI Automation is available to any desktop app running as the same user.

- **Password fields are refused.** Before reading or writing, the broker checks the UI Automation `IsPassword` property and the Win32 `ES_PASSWORD` edit style, and refuses the field if either is set.
- **Clipboard writes stay out of clipboard history.** When a write falls back to the clipboard, the temporary text is marked `CanIncludeInClipboardHistory = 0`, `CanUploadToCloudClipboard = 0`, and `ExcludeClipboardContentFromMonitorProcessing = 1`, so Windows Clipboard History (`Win+V`) and Cloud Clipboard do not keep it. The previous clipboard contents are restored afterwards unless you copied something else in the meantime.

---

## Keys

- Stored in the operating system's credential store through the [`keyring`](https://crates.io/crates/keyring) crate:
  - **macOS:** the login Keychain, as a generic password (`keyring` with `apple-native`).
  - **Windows:** Windows Credential Manager (`keyring` with `windows-native`).
- The service is `app.elocutio.provider.openrouter` with account `api_key`, or `app.elocutio.provider.openai_compatible` with account `api_key@<host>` (for example `api_key@api.groq.com`). OpenAI-compatible keys are scoped to the endpoint host, so switching presets never sends one provider's key to another.
- Never written to logs, `config.json`, or `elocutio.sqlite3`.
- Sent only to the provider host it is saved for, in the `Authorization` header. A custom base URL must use `https://`; plain `http://` is accepted only for a loopback address (`localhost`, `127.0.0.1`, `[::1]`), such as Ollama or the Apple on-device bridge, where the request never leaves the computer.
- The overlay runs in the same process as the rest of the app; there is no separate highlighter process. The browser extension is not built yet.
- Switching provider kind leaves the previous provider's key in place, so you can switch back. Saving a new key replaces the old one. The current Studio UI has no "clear key" button yet ([gap](#known-gaps)); remove the item in Keychain Access or Credential Manager.

---

## Providers

When you use a cloud provider, your text is processed under that provider's terms and data-retention policy. Elocutio cannot change those policies, and it sends no provider-specific privacy options: it does not set OpenRouter's `data_collection` or zero-data-retention preferences. Configure those in your provider account if you want them.

- **Cloud:** OpenRouter (the default), OpenAI, Groq, Ollama Cloud, or any OpenAI-compatible endpoint.
- **Local:** Ollama, LM Studio, or (on macOS 26) Apple's on-device model through the built-in bridge on `127.0.0.1:11535`. No request leaves the computer.
- **Local-only mode** blocks every chat request (manual analysis, Analyze as I write, widget AI, and rewrites) and keeps Harper's local checks running. It does not block the model-list lookup when you pick a preset ([gap](#known-gaps)).

**Learn from my accepted edits** is off by default. When enabled, accepted replacements are stored in the local `voice-feedback.jsonl` file (and its copy in SQLite) and folded into the style card; disabling it stops new records, and deleting the voice profile removes them. Raw uploaded samples are never stored.

**Analyze as I write** is off by default. When enabled, it waits for a typing pause and analyzes each distinct focused-field text once; turn it off to return to explicitly triggered analysis only.

**The network log** records each chat request and key check: the time, the host, the provider, the model, the token counts, the cost, and whether it succeeded. It never holds the text that was sent. It keeps the newest 1,000 entries. Two gaps: the model-list lookup is **not** logged, and the current Studio UI has no screen for the log; read `network-log.jsonl` in the data folder directly.

**The request preview** is a backend command that returns the request the app is about to make: the host, the model, the estimated cost, and the text exactly as it will be sent, with the API key redacted. The current Studio UI does not call it yet.

---

## Retention

| Data | What is kept | How long |
| --- | --- | --- |
| Text you analyze | The whole field in `last-edit-undo.json` after an applied edit; the selection in `pending-rewrite.json` while a rewrite is prepared; quoted spans in `llm-cache.json` | Until undone, applied, or overwritten by the next one |
| Suggestion cache | `llm-cache.json` on disk | Until the next analysis, or until it is next read after 24 hours |
| Usage/cost | `usage.jsonl` and `ai_token_usage` | Forever; never pruned |
| Network log | `network-log.jsonl` | The newest 1,000 entries |
| Suggestion events | `suggestion-events.jsonl` | The newest 5,000 events |
| Learned edits | `voice-feedback.jsonl` / `learned_edit_events` | 365 days in the `.jsonl` file; the SQLite copy is never pruned |
| Provenance | Not recorded | — |

There is no "Clear all data" action yet. Today: deleting the voice profile removes the style card, the feedback and event logs, and their SQLite rows; replacing a key overwrites the credential-store item. Everything else is removed by quitting Elocutio and deleting the data folder.

---

## Verifiable claims

We say **"no first-party inference backend"**, not "no network calls." The app contacts your provider and nothing else. To verify:

1. Read the source (Apache-2.0). Outbound HTTP is in `crates/elocutio-desktop/src/llm/` and `crates/elocutio-desktop/src/openrouter.rs`.
2. Read `network-log.jsonl` in the data folder for each chat request and key check (the model-list lookup is not logged).
3. Use a network monitor (Little Snitch, `nettop`, Windows Resource Monitor) while the app runs.
4. Build from source and compare the bundle.

There is no hidden analytics endpoint, no crash SDK, no update check, and no remote configuration fetch.

---

## Known gaps

These are places where the code does less than this page should be able to promise. Each needs a code change, not a docs change.

1. **No default exclusions.** `auto_enable_new_apps` defaults to `true` and the block list is empty (`crates/elocutio-desktop/src/config/mod.rs`), so terminals, password managers, and other sensitive apps are read once focused. Only OS-marked secure/password fields are refused.
2. **Controls without UI.** The backend has commands for the block list, the network log, the request preview, clearing suggestion events, deleting the voice profile, voice trait overrides, the voice payload preview, clearing an API key, and Analyze as I write, but the shared Studio UI (`packages/desktop-ui`) does not call them.
3. **No retention limits.** `usage.jsonl`, `ai_token_usage`, and `learned_edit_events` are never pruned. The `learned_edit_events` copy outlives the 365-day pruning of `voice-feedback.jsonl`.
4. **Text at rest.** `last-edit-undo.json` keeps the whole field until the next edit; `pending-rewrite.json` and `llm-cache.json` keep text too. None of them is encrypted, and neither is `elocutio.sqlite3`.
5. **Unlogged request.** The model-list lookup in `openrouter::fetch_preset_model_slugs` is not written to the network log, is not blocked by local-only mode, and does not re-check the URL scheme.
6. **Roaming data on Windows.** The data folder is under Roaming AppData, so a roaming profile copies it off the machine.
7. **No export/import, usage reset, or clear-all action.**

---

## Children and sensitive data

Elocutio is a general writing tool, not a service that collects personal data. Do not use it to process data you are not permitted to send to your chosen provider. For regulated data, use local-only mode or a provider with an appropriate agreement.

---

## Changes

Material changes to this policy will be documented in the repository and, for released versions, in the app's release notes. The source of truth is this file.
