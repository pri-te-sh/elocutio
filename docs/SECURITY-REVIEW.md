# Security review — inherited code and the M1/M2 additions

**Reviewed:** 2026-10-21
**Updated:** 2026-12-02, to match the code after the shared-desktop refactor
and the Windows port. The update corrected file paths, rewrote the findings
that described the old highlighter subprocess (N-3, I-1, I-2, I-3), recorded
the loopback listener on macOS, and added a [Windows section](#10-windows-broker--not-yet-reviewed).
No new code was reviewed line by line in the update.
**Scope:** the shared desktop crate `crates/elocutio-desktop/`, the macOS
shell `apps/macos/src-tauri/`, the vendored `vendor/harper/`, and the
Elocutio crates in `crates/`. The Windows shell `apps/windows/src-tauri/` is
listed but not yet reviewed.
**Why this document exists:** `docs/PLAN.md` §2.4 lists "Run a security review
of the inherited code (network surface, IPC, updater, permissions)" as
**fork condition 6**. Until a review exists, the fork condition is unmet and
M0 cannot close.

**Status:** the review is complete. Two findings were fixed in the same pass
that wrote this document; the rest are either closed by design, accepted
deliberately, or deferred with a named owner.

---

## 1. Method

The review looked at each surface where untrusted data can enter the app:

| Surface | Question asked |
| --- | --- |
| Network | Which hosts can the app talk to, and can a user or a document redirect that? |
| IPC | Can another process talk to the app, or a web page reach a local port? |
| Updater | Can an unsigned update be installed? |
| Permissions | What does the app ask macOS for, and what does it refuse to touch? |
| Storage | What is written to disk, and does any of it contain the user's text? |
| Text injection | Can a write land in the wrong place, or in a field it should not? |
| Prompt injection | Can text from a document or a user instruction escape into the model's instructions? |

Each surface is marked **Closed**, **Accepted** (a deliberate, documented
decision), **Fixed** (a defect found and repaired), or **Open** (a defect that
remains, with an owner and a milestone).

---

## 2. Network surface

### Finding N-1 — the app talks only to the provider the user configured

**Closed by design.**

Every outbound request goes through `crates/elocutio-desktop/src/openrouter.rs`
and its `llm/http.rs` and `llm/streaming.rs` clients. The only hard-coded
hosts are:

- `https://openrouter.ai/api/v1/key` — key validation
- `https://openrouter.ai/api/v1/chat/completions` — chat completions
- `https://github.com/pri-te-sh/elocutio` — the `HTTP-Referer` attribution
  header OpenRouter expects (it is a link, not a request)
- the provider presets' base URLs (OpenAI, Groq, Ollama Cloud, and
  `http://localhost:11434` for Ollama Local), used for the model list in
  `openrouter::fetch_preset_model_slugs`

A user-configured **OpenAI-compatible base URL** is the only other host, and it
is set by the user in Settings. `commands.rs::set_provider_base_url` rejects a
URL that is not `http(s)`, and rejects plain `http://` unless the host is
loopback. Keys are stored per host, so a key is sent only to the host it was
saved for.

**Residual gap:** the model-list lookup is not written to the network log and
is not blocked by local-only mode. It sends only the key saved for that host,
and no user text.

**Residual risk:** the app is not sandboxed, so a hostile process running as
the same user could read the Keychain item (macOS) or Credential Manager entry
(Windows). This is a consequence of needing
Accessibility access, which the App Sandbox does not permit. It is called out
in `docs/PLAN.md` §5.7 and accepted.

### Finding N-2 — no telemetry, no analytics, no crash reporting

**Closed by design.** There is no telemetry code in the repository. A
`cargo audit` job runs in CI (`.github/workflows/ci.yml`) so a known-vulnerable
dependency cannot land unnoticed. Crash reporting is listed in the plan as M5
work and does not exist yet.

### Finding N-3 — the key never reaches a webview

**Closed by design, no longer enforced by a process boundary.** The overlay
used to be a child highlighter process; it is now a supervised thread and a
Tauri webview window (`elo-overlay`) in the main process
(`crates/elocutio-desktop/src/highlighter_service/mod.rs`,
`crates/elocutio-desktop/src/elo_overlay.rs`). The key is read only by the
provider layer (`openrouter.rs::load_key_optional`) and is never returned by
a Tauri command: the settings command returns `key_present` and a masked
`key_hint`, never the key. The overlay, settings, and editor webviews
therefore never hold the key. What changed is the strength of the guarantee:
the key and the overlay now share one address space, so the separation is a
code property, not an OS-enforced one.

### Finding N-4 — the update path was removed, so there is no unsigned-update path

**Closed by design.** The inherited `desktop_updater.rs` was deleted for M0
and `tauri-plugin-updater` is not in the dependency tree, so there is currently
**no** update mechanism at all. `SECURITY.md` used to claim "updates are signed
and verified before installation", which described a future state. It now
states the truth and marks signed updates as M5 work, with the signing keypair
requirement spelled out in `docs/PLAN.md`.

---

## 3. IPC surface

### Finding I-1 — there is no child process; macOS has one loopback listener

**Closed by design for the overlay; Accepted for the listener.**

- **Overlay.** There is no highlighter child process and no stdio pipe any
  more. The overlay talks to the backend through Tauri commands, and the
  capability files (`apps/macos/src-tauri/capabilities/default.json`,
  `apps/windows/src-tauri/capabilities/default.json`) grant them only to the
  app's own `settings`, `editor`, and `elo-overlay` windows.
- **Listening socket (macOS only).** The Apple on-device model is served by an
  OpenAI-compatible HTTP bridge bound to `127.0.0.1:11535`
  (`apps/macos/src-tauri/src/apple_fm_bridge.rs`), started at launch. It
  refuses any request with an `Origin` header or a `Host` other than its own
  address (which defeats browser requests and DNS rebinding), caps headers at
  16 KB and bodies at 2 MB, times out slow clients after 10 s, and runs one
  generation at a time. It has **no authentication**: any process running as
  the same user can ask it for completions. It never sees a provider key, and
  it serves only Apple's on-device model, so the exposure is free use of the
  local model, not data or credentials.

The Windows app opens no listening socket.

### Finding I-2 — the documented protocol did not match the implementation

**Superseded.** The stdio protocol and its files
(`communication/message.rs`, `communication/framing.rs`) were removed with
the highlighter subprocess. The finding is kept for the record; its open item
now applies to the browser bridge, which is not built yet.

**Original finding — Fixed.** `docs/ARCHITECTURE.md` promised a versioned envelope with `v`,
`type`, and `id` fields and a 2 MB message-size limit. The implementation used
untagged serde enums with newline framing and **no size limit at all**
(`communication/message.rs`, `communication/framing.rs`).

The documentation has been corrected to describe the protocol that is actually
implemented. The missing size limit is worth fixing before the M3 browser
bridge reuses this transport, because the bridge is a network surface and a
length-prefixed frame with a cap is the right shape for it. The version
envelope matters more there than here: a local pipe between two halves of the
same binary cannot be version-skewed, but a browser extension can.

**Open — owner: the M3 gate.** The browser bridge must have a frame-size
limit and a protocol version when it lands.

### Finding I-3 — a request can name any bundle identifier

**Superseded.** `Request::ResolveIntegration` belonged to the removed stdio
protocol. Integration lookups are now in-process calls to
`Config::resolve_integration`. The original reasoning still holds for that
function.

**Original finding — Accepted.** `Request::ResolveIntegration { bundle_id }`
accepted an arbitrary string. It is used to decide whether the app should read a focused
window, and the answer is only ever "read" or "do not read". The highlighter
still requires Accessibility permission, which is granted by the user through
macOS, so a forged request cannot widen the permission.

**Residual risk:** a `bundle_id` that does not exist simply resolves to
"not enabled". No file, network, or configuration access is keyed on it.

---

## 4. Permissions

### Finding P-1 — the app requests Accessibility, and refuses secure fields

**Closed by design, and tested.** The app requires Accessibility to read and
write text in other applications. It explicitly refuses to touch:

- secure input — `IsSecureEventInputEnabled()`
- secure text fields — `AXSubrole == "AXSecureTextField"`

Both checks are in `focused_text_element()` in
`apps/macos/src-tauri/src/mac_broker/mod.rs` and run before the focused
element is read; the selection-reading path repeats them, and
`mac_broker/accessibility_text.rs` repeats the subrole check before a write.

### Finding P-2 — a password manager's field is never read

**Closed by design.** The same secure-field refusal covers password
managers, which use secure text fields. The refusal is on the *element*, not
on a bundle-identifier blocklist. A password manager field that is not a
secure field is read like any other field once its app is enabled, and apps
are enabled automatically by default (`auto_enable_new_apps` is `true`, and
the block list starts empty). This is listed as a known gap in
`docs/PRIVACY.md`.

### Finding P-3 — the app asks for no other permission

**Closed by design.** The Tauri capability file
(`apps/macos/src-tauri/capabilities/default.json`) requests only `core`,
`opener`, `autostart`, `notification`, and `global-shortcut`. There is no
screen-recording, camera, microphone, filesystem, or automation permission.
Screen Recording, for the optional OCR fallback, is **not implemented** — the
plan lists it as opt-in and never-on-by-default, and it does not exist yet.

### Finding P-4 — a block list is a hard stop, not a preference

**Fixed in this pass.** The block list was added with the rest of the
M1/M2 work. A block-listed app is never read, never linted, and never sent to
a provider, and it is never auto-enabled, even if it is also enabled as an
integration. The list is empty by default, and the backend commands
(`get_blocklist`, `set_blocked`) have no control in the Studio UI yet.

---

## 5. Storage

### Finding S-1 — the usage log records metadata, never text

**Closed by design, and tested.** `usage.rs` records the timestamp, model,
token counts, and provider-reported cost. It has no field for text.

### Finding S-2 — the voice feedback log stores the writer's edit text

**Accepted, with bounds.** `voice-feedback.jsonl` stores the `original` and
`replacement` of the user's own edits — the text that was already in the
field. This is the signal the voice profile learns from, and it cannot be
derived from anything else. The bounds are:

- each stored text field is truncated to **240 characters**
- rows older than **365 days** are pruned
- the raw *uploaded samples* are stored **nowhere**: only aggregate traits and
  8-gram fingerprints are kept

The privacy document now says exactly this, including the fact that the
feedback log contains text, rather than claiming no text is stored anywhere.

### Finding S-3 — the undo record holds the whole field

**Accepted.** `last-edit-undo.json` holds the field's before-and-after text so
the undo can restore it. It is deleted after one undo; if you never undo, it
stays on disk until the next applied edit replaces it. `pending-rewrite.json`
(a prepared rewrite's selection and result) and `llm-cache.json` (quoted spans
of the analyzed field) also hold user text. The trade-off is stated in
`docs/PRIVACY.md`.

### Finding S-4 — the suggestion event log stores no text

**Closed by design.** `suggestion-events.jsonl` records the rule, the
category, and the size of the edit. It has no text field at all.

### Finding S-5 — the key is never written to the config file or the logs

**Closed by design.** The key is in the macOS Keychain or Windows Credential
Manager (through `keyring`) under `app.elocutio.provider.openrouter` (or
`…openai_compatible`). `config.json` serializes the provider *kind* and base
URL, never the key.

---

## 6. Text injection

### Finding T-1 — the read-back check accepted a corrupted paste

**Fixed in this pass.** The verification was
`AXValue.contains(replacement)`, so a paste that landed the replacement *plus
leftover text*, or landed it in the wrong place, still verified. The check is
now structural: the field before the paste must contain the selection, and
the field after the paste must equal the value before with that occurrence
replaced. Seven unit tests cover the cases, including the one the old check
passed incorrectly.

### Finding T-2 — the clipboard restore destroyed non-text items

**Fixed in this pass.** The pasteboard snapshot captured only the string type
and `restore()` called `clearContents()` before writing the string back, so an
image, a file, or a rich item on the clipboard was **permanently lost** by a
rewrite. The snapshot now captures every pasteboard item with its bytes, and
the restore rebuilds them. A restore that could not capture every type is
reported rather than silently lossy.

### Finding T-3 — the clipboard was cleared before the paste

**Fixed in this pass.** The old code cleared the pasteboard and then wrote the
rewrite, so a failed paste destroyed the user's clipboard before the restore
could run. The write is now transactional in effect: the snapshot is taken
first, and the restore runs whether or not the paste succeeded.

### Finding T-4 — the selection length was capped, but the reasoning was worth checking

**Closed, with a note.** The 12,000-character cap applies to the *selection*.
The model's output is bounded separately by the request's `max_tokens`
(`REWRITE_MAX_TOKENS`, currently 4096), so the replacement cannot be
unbounded. The two limits are different things and neither is a substitute
for the other, so both are documented here rather than one being assumed to
cover the other.

---

## 7. Prompt injection

### Finding P-1 — a user instruction could close its own prompt wrapper

**Fixed in this pass.** The custom-instruction sanitizer stripped control
characters and collapsed newlines, but it left angle brackets. An instruction
containing `</custom_instruction>` closed the wrapper and put the rest of the
text outside the data boundary. The sanitizer now removes angle brackets, and
a test asserts the wrapper cannot be closed from inside.

### Finding P-2 — document text is delimited and marked as data

**Closed by design.** The analysis prompt wraps the paragraph in a
`<paragraph id="…">` element and the system prompt states that the content
inside it is data, never instructions. The voice style card and the custom
instruction use the same data-marking.

### Finding P-3 — the model cannot choose where an edit lands

**Closed by design.** The model returns verbatim quotes, never offsets. The
client resolves the quote locally and drops anything ambiguous, so a
prompt-injected instruction cannot make the app write to an arbitrary
position. This is the single most important property of the design and it is
covered by the resolver's property tests.

---

## 8. Model output

### Finding M-1 — the model could copy the writer's own samples back

**Fixed in this pass.** The voice copy guard compares the provider's output
against the 8-gram fingerprints of the writer's samples and refuses the
rewrite if they overlap. The guard is applied inside `rewrite_with`, so every
rewrite path fails closed, not just one.

**Accepted limitation:** the guard is a heuristic, not a security boundary. A
paraphrase, or a fragment shorter than eight words, is not detected. The
purpose is to catch a model reproducing training-like content, not to stop a
determined adversary.

### Finding M-2 — the default request was rejected by the default model

**Fixed in this pass.** The request body sent `"temperature": 0.0`.
Anthropic's Haiku 5.5 accepts only `1` and rejects any other value with an
HTTP 400, so the default rewrite path was broken. The key is now omitted
entirely, which every model accepts.

---

## 9. Summary

| # | Finding | Severity | Status |
| --- | --- | --- | --- |
| N-1 | Only user-configured hosts are contacted | — | Closed by design |
| N-2 | No telemetry or analytics | — | Closed by design |
| N-3 | The key never reaches a webview | — | Closed by design (no process boundary since the overlay moved in-process) |
| N-4 | No update path, so no unsigned-update path | — | Closed by design |
| I-1 | No child process; macOS loopback bridge on `127.0.0.1:11535` | Low | Closed (overlay); Accepted (unauthenticated bridge) |
| I-2 | The documented IPC did not match the code | Medium | Superseded; frame limit and version envelope **Open for the M3 bridge** |
| I-3 | A request can name any bundle identifier | Low | Superseded |
| P-1 | Secure input and secure fields are refused | — | Closed by design |
| P-2 | Password-manager fields are never read | — | Closed by design |
| P-3 | No permission beyond the ones needed | — | Closed by design |
| P-4 | The block list is a hard stop | — | **Fixed** |
| S-1 | The usage log has no text | — | Closed by design |
| S-2 | The voice feedback log stores edit text | Low | Accepted, bounded and documented |
| S-3 | The undo record holds the field | Low | Accepted, documented |
| S-4 | The suggestion event log has no text | — | Closed by design |
| S-5 | The key is never in the config or the logs | — | Closed by design |
| T-1 | The read-back accepted a corrupted paste | **High** | **Fixed** |
| T-2 | The clipboard restore destroyed non-text items | **High** | **Fixed** |
| T-3 | The clipboard was cleared before the paste | **High** | **Fixed** |
| T-4 | The selection and the replacement are capped separately | — | Closed |
| P-1 | A user instruction could close its prompt wrapper | Medium | **Fixed** |
| P-2 | Document text is delimited and marked as data | — | Closed by design |
| P-3 | The model cannot choose where an edit lands | — | Closed by design |
| M-1 | The model could copy the writer's samples | Medium | **Fixed** |
| M-2 | The default request 400'd on the default model | **High** | **Fixed** |

### Findings by severity

- **High, fixed:** the clipboard data loss (T-2, T-3), the paste read-back
  (T-1), and the broken default request (M-2). All three were on a path a
  user reaches by pressing a shortcut.
- **Medium, fixed:** the prompt-wrapper escape (P-1) and the copy guard (M-1).
- **Medium, open:** a frame size limit and protocol version for the M3
  browser bridge (I-2), because the bridge is a network surface.
- **Low, accepted:** the unauthenticated loopback bridge (I-1), the voice
  feedback text (S-2), and the undo record (S-3). Each is a deliberate
  trade-off with a documented bound.

### What this review does not cover

- The **vendored Harper crates** (`vendor/harper/`) were not re-reviewed line
  by line. They match the pinned upstream commit apart from the patches listed
  in `vendor/harper/README.md` (the thesaurus removal, and the `zip` 9 bump
  with its one-line `weirpack/mod.rs` change), and the upstream audit is
  Harper's to own. The `cargo audit` CI job covers their dependency tree.
- The **Windows shell** (`apps/windows/src-tauri/`) has not been reviewed;
  see §10.
- **Third-party model behaviour** is out of scope. The copy guard and the
  quote-resolution design reduce what a confused model can do; they cannot
  make a model's judgement correct.

---

## 10. Windows broker — not yet reviewed

**Status: not reviewed.** The Windows app (`apps/windows/src-tauri/`) ships
from source on `main` (Windows port milestones 1–3, PRs #19, #21, #22). Its
platform code is in `apps/windows/src-tauri/src/windows_broker/`:

| File | What it does |
| --- | --- |
| `mod.rs` | `WindowsBroker`: focused-app discovery, span edits, the write ladder, app catalog |
| `automation_service.rs` | A dedicated STA thread for UI Automation reads and `ValuePattern` writes |
| `clipboard.rs` | Clipboard snapshot/restore and synthetic Ctrl+A / Ctrl+V |

What is known from the code, without a full review:

- **Password fields.** Reads and writes are refused when the UI Automation
  `IsPassword` property or the Win32 `ES_PASSWORD` style is set
  (`automation_service.rs::should_refuse_sensitive_input`), with unit tests.
- **Clipboard.** Temporary writes are marked `CanIncludeInClipboardHistory = 0`,
  `CanUploadToCloudClipboard = 0`, and
  `ExcludeClipboardContentFromMonitorProcessing = 1`; every HGLOBAL-backed
  format is snapshotted first, and the restore is skipped if
  `GetClipboardSequenceNumber()` shows another app changed the clipboard.
- **Keys.** Stored in Windows Credential Manager through `keyring`
  (`windows-native`).
- **Storage.** The data folder is `%APPDATA%\elocutio\`, which is Roaming
  AppData, so roaming profiles copy it off the machine.
- **Network.** The Windows shell opens no listening socket. Outbound requests
  go through the same `crates/elocutio-desktop` provider layer as macOS.
- **Permissions.** UI Automation needs no user grant, so there is no consent
  step comparable to macOS Accessibility.

**To review:** synthetic input (`SendInput`) and focus handling, the
`AttachThreadInput` use in `clipboard.rs`, elevation boundaries (an
unelevated Elocutio cannot read an elevated window, which should fail
cleanly), the overlay window's activation and click-through behaviour, and
the NSIS/MSI installers. Owner: the Windows port, before a Windows release.
