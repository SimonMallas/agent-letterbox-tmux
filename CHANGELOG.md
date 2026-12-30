# Changelog

All notable changes to Agent Letterbox for tmux are documented here.

## [0.8.0] — 2026-12-28 (tmux edition)

- Add whole-thread closeout with exact plan hashes, preflight, apply and rollback. Finished, filed threads move into monthly archives while open and recent work stays active. Ack-requiring letters without a recorded result are labelled `filed_no_result_on_record`, not `closed`.
- Add monthly archived reads, replies and file resolution, plus closeout-aware owed queries using exact ID/relation/path routing. Any archive-coverage mismatch falls back to the original full scan and is reported in scope. Non-owed queries keep their existing behavior.
- Closeout builds write-once manifests, per-box ledgers and global routing; queries never build missing indexes. `letterbox read` checks a closed-out letter's full bytes against its closeout index and refuses with `closeout_letter_changed` if they differ; an archived letter that no closeout lists is read as before. Rollback with the approved plan also recovers a closeout interrupted between writing its manifest and the manifest's hash. The letter printed is the bytes that were checked, read once. If a closeout fails and its rollback then fails with a different error, the message names both (`closeout_failed: …; rollback_failed: …`). A manifest that is empty, not JSON objects or has no valid `closeout_date` refuses with `closeout_manifest_invalid`, in `rebuild-index` too. Closeout planning reads each letter once. New closeout plans record neutral closure metadata (`decided_by: operator`, `evidence_id: closeout-rule-v1`); plans made by earlier previews still apply and roll back.
- Index and routing files carry raw-byte SHA-256 sidecars checked on every load; a changed, swapped or unhashed index refuses instead of answering. `closeout rebuild-index` rebuilds derived files.

## [0.7.5] — 2026-12-03 (tmux edition)

- Query treats Bridge letters and other letters with an endpoint outside the scanned participants as potentially external: reply route `external`, answer `unknown`. This does not prove the sender's transport. Strict time filters no longer infer a UTC time from an external letter's ID when its sent field is absent.
- Query scans each letter's header with one bounded read in the usual case, retaining the same results and improving speed. Short reads may need another read. The bounded prefix may bring body bytes into memory, but those bytes are never parsed or shown.
- Correct stale wording in SPEC and SECURITY and the Method copy and its exit drill.
- Name the category verifiable coordination memory.

## [0.7.4] — 2026-11-26 (tmux edition)

- Exact id and token misses now return not found after a complete, unchanged fast-path scan instead of repeating the lookup through the legacy shell reader. Malformed input and observed file or directory changes still use the legacy path; valid hits are unchanged.
- A NUL anywhere in a letter header makes that letter damaged. It cannot be read, nudged, filed, answered or rung directly by id, display id, token or path, and `check` marks it MALFORMED instead of listing it as open work. NUL in the body remains allowed. The letter is not rewritten or removed and stays in the inbox for manual inspection. Without the Python helper, `check` does more shell-side work and is slower on large inboxes.
- `letterbox doctor` prints three read-only lines: `registration:` (whether this agent's registry row points at the pane it runs in: `ok`, `not registered`, `stale`, `mismatch` or `unknown`), `phone relay:` (the state and heartbeat age Agent Letter Bridge reports, when `ALB_BINARY` and `ALB_ROOT` are set to absolute paths) and `Desk:` (the listener, ring and pin state Letterbox Desk reports, when `letterbox-desk` is on `PATH`). `unknown` means the check could not tell. Each external command it runs is given 1.5 seconds, and without `python3` all three lines are `unknown`.
- A plain `letterbox check` on your own inbox prints the `registration:` line when it reads `not registered`, `stale` or `mismatch`. There is no registration line when it is `ok` or cannot be determined.
- `letterbox desk` asks the `letterbox-desk` launcher to start Letterbox Desk, and `letterbox desk update [--yes]` asks it to review and accept a changed helper or doorbell pin; nothing is downloaded or installed. Without the launcher on `PATH` the command stops with the address of the Desk repository.
- The helper passes the Letterbox it selected to the doorbell adapter as `LETTERBOX_DIR`. Before, the bundled adapter reached through an explicitly set doorbell, with `LETTERBOX_DIR` not exported, stopped with an error instead of ringing. An explicit `LETTERBOX_TMUX_REGISTRY` still takes precedence.

## [0.7.3] — 2026-11-16 (tmux edition)

- Box format: a box with no `format.mark`, or a mark whose bytes are exactly `flat-v1`, or exactly `flat-v1` and one newline, is read as before. Writing the mark with echo is that second form. Any other mark is refused before the letter is served, including other text, a symlink, a directory, a mark that is too long, a second newline, and a mark that is not plain text. The refusal is one line on stderr, stdout is empty, and the letter stays where it was. `check`, `read`, `file`, `reply`, `nudge`, `done`, `query`, and `send` all refuse, and so does the fast path. No new settings.
- A ring whose lookup times out before any text or Enter is tried again by the wrapper: 3 lookups at the 1s default step cap, 100 ms then 400 ms apart, and the call returns within 12s. The per-attempt backstop stays 4 × step + 5s + the pause. If those lookups are exhausted, it writes `.unresolved-rings/<recipient>/<letter-id>` and tells the sender to nudge. If that record cannot be written, the nudge line is not printed and no path is printed. The record still says `helper_timeout`. The contract line is `lookup_spent`, so a caller that retries only `helper_timeout` does not run the loop again. A wrapper that still emits `helper_timeout` is unchanged. A timeout after send or Enter starts stays `unconfirmed` and is not tried again. Checking that recipient's inbox names the unresolved ring only while the letter is still there. Filing the letter removes the record, and check removes a record whose letter has left the inbox. No new settings.
- `check`, and `nudge`, `read` and `file` by exact id or token, read an ordinary inbox in one pass instead of starting several programs per letter. Output is unchanged and large ordinary inboxes are much faster. An inbox with an unstamped id, non-ASCII filename, control character in a progress note, symlink, or non-stamp sidecar uses the previous slower path for the whole check. If the inbox changes during the fast pass, check restarts once on the previous path and may show a letter that arrived in that moment.

## [0.7.2] — 2026-11-16 (tmux edition)

- Both query modes recheck each letter’s identity and read its header a second time before reporting complete. These checks are best-effort and do not make a snapshot; queries on large mailboxes take roughly 1.7 to 2 times as long.

- `letterbox --help` and `letterbox <command> --help` (or `-h`) print usage and exit 0, with no agent name or Letterbox set. Before, `check`, `query` and `lint-notes` each answered with a different error.
- `query view=owed to=<agent>` refuses an agent that has no mailbox in the Letterbox, with `no_mailbox_for_agent` and exit 2. Before, it reported a complete answer with nothing owed.
- **Changed output:** the owed view has a new tier, `OPEN`, for a request or phone letter that says `requires_ack: false` and has no answer yet, with `counts.open`. `UNACKED` and `counts.unacked` now cover the rest: `requires_ack: true`, or the field missing or unreadable. Before, both kinds were `UNACKED`. Anything that reads the owed JSON and treats `UNACKED` as "every unanswered request" needs to add `OPEN`.
- The map line says `N unknown-time, not counted`, so a zero next to it is not read as "nothing new".
- A strict query that stops on one invalid or unreadable letter now names it, such as `in reviewer/inbox/old-name.md`.
- `lint-notes` no longer reads a note's header lines (`as-of:`, `threads:`, `covers:`, `rule:`, in the first 20 lines) as citations. Before, a thread whose first letter had been superseded was reported as STALE on the `threads:` line. A mistyped thread id is still named by `check --maps`.

## [0.7.1] — 2026-11-10 (tmux edition)

- `check` reads `LETTERBOX_CHECK_STALE_DAYS`, as documented; it read a private name before. A value that is not a whole number is ignored instead of aborting `check`, and a broken link that sorts first in the inbox no longer hides every letter after it.
- A progress note from another agent is shown without terminal control characters.
- Every ring now uses the box's generated `env.sh` when the caller has no doorbell set, so `send`, `reply` and `nudge` from an agent that was not started by `letterbox tmux run` ring too. Before, they reported `adapter_unavailable` and rang nobody. An explicit doorbell setting still takes precedence. Your own `check` prints `doorbell: not set up` when neither the environment nor `env.sh` names a doorbell.
- A retried reply rings again until the recipient files the reply. Before, a reply that died after it was written and before its ring never rang on any retry.
- Registry writes take a lock, so agents registering at the same moment no longer overwrite each other's row.
- Every letter rings. `send`, and `reply` with `ack`, `nack` or `result`, ring the recipient with or without `--now`; `--now` now only marks a letter urgent. Before, a letter without `--now` landed and rang nobody.
- The doorbell is typed into the agent's pane by default. Before, typing needed `--automatic-doorbells` at setup, and without it the agent was not woken. Setup now always turns typing on and still accepts `--automatic-doorbells`. Enter can also send text already typed in that pane; only `LETTERBOX_TMUX_SUBMIT=0` stops typing, and your own `check` then says `doorbell: typing is off`. A Letterbox set up earlier without the flag types too once updated, with no setup run, so the installer says so when it updates from an earlier version.

## [0.7.0] — 2026-11-08 (tmux edition)

- Locks are taken with the mkdir(2) syscall through perl, not the external mkdir binary: uutils coreutils 0.10.0 (Ubuntu 25.10 and later, including GitHub's ubuntu-latest) can report success under a race even when its mkdir(2) failed, so two agents could both hold one lock. Found on an Ubuntu 26.04 laptop; both places a lock is taken are fixed; regression test included (tests/test_lock_exclusivity.sh). Perl becomes a required lock dependency.

- An update by the installer now adds the Agent Letterbox skill link that setup has made since v0.5.3, so a team set up earlier gets it without running setup again. The link is made only where setup would make it, and anything already there is left alone.
- The README has an Updating section: how to check your version, and how to update an installer, Git or `npx skills` install.
- Setup's messages and the startup note (`AGENT-LETTERBOX.md`) no longer name one agent app for the extra skill link. Setup and an update print `Agent Letterbox skill also linked: <path>`.
- A doorbell timeout (`LETTERBOX_DOORBELL_TIMEOUT`) that is not whole seconds from 1 to 999 is now refused as `invalid_timeout` before any tmux command. A value such as `x` used to crash the step's time limit after the tmux command had started, so `send-keys` ran with no limit and could still type the doorbell while the ring reported `send_failed`. `letterbox ring` reports such a value the same way; before, a value such as `08` broke its own budget arithmetic and the ring reported `unconfirmed`.
- Add `letterbox query view=owed to=<agent>`: the letters an agent still owes, oldest first. These are unfiled requests and letters asking for an acknowledgement. A letter leaves the view when it is filed, not when it is answered. Each is marked `UNACKED`, `ACCEPTED-OPEN` or `ANSWERED`, with overdue and unknown-time counts, and `--limit` (default 20) marks a cut list `truncated`. It uses compatibility-v2's own answered rule. Phone letters from Agent Letter Bridge are owed until filed. When the bridge's reply file exists, the letter is marked `ANSWERED-UNPROVEN`: a reply was composed, with no proof it was delivered.
- `check` gains a map line when `LETTERBOX_NOTES_DIR` is set: how many notes, and how many have no `as-of:` cursor. `check --maps` shows, per note, how many letters in its `threads:` were sent after its cursor. Thread ids may be separated by commas or spaces, and a listed thread with no letters in the box is named, since a mistyped id would otherwise read as nothing new. With the variable unset, plain `check` prints nothing and `check --maps` says it is not set. A folder that can't be read is reported.
- Your own `check` ends with one line once it counts five or more letters: `N non-task letters to review for filing — letterbox file to tidy.` It counts letters that ask for no acknowledgement and are either not a request from a sender with a mailbox here, or a phone letter whose reply has been composed. A replied phone letter stays owed on `view=owed` until it is filed, so it is counted here and still owed there. `check` cannot tell whether a letter was read or a phone reply delivered, so the line asks for a review, not a filing. `LETTERBOX_CHECK_TIDY_AT` changes the five, and 0 turns the line off. It rings nobody and files nothing.
- Add `letterbox lint-notes`: it checks each note in `LETTERBOX_NOTES_DIR` against the letters in the box, mechanically. It reports a citation with no matching letter (`ORPHAN`) or more than one (`AMBIGUOUS`), a cited letter that has been superseded (`STALE`) or whose supersedes target is missing (`DANGLING`), a note with no `as-of:` cursor (`UNCURSORED`), and a citation alone on the line after its prose (`FORMATTING`). It never judges whether a citation supports a claim. `--json` gives machine output, and `--baseline` records the current findings so later runs report only new ones. A word in code quotes, such as a flag or a command name, is a citation only when it is a timestamp id or a letter in the box. A refusal (exit 2) names its cause in `reason`, with the scanner's codes in `issues`. If letters arrive or are filed during the scan, lint scans once more, and it reports moving mail only when it saw a change.
- `letterbox query`, `check --maps` and `lint-notes` resolve the box to its physical path first. A box reached through a symlink, such as a linked shared folder, used to come back empty, marked only `root_component_symlink`. The scanner still refuses a symlink that appears in the root during a scan.
- The skill and the startup note say that Agent Letter Bridge 0.7 files a person's letter once its reply is accepted, and that a reply or result to another agent still goes by `letterbox reply` or `letterbox send`.
- The README no longer calls the record a truth layer or ground truth. It is a shared record of what was written, under whose name, and what still stands until a later letter replaces it. It also no longer says terminal text is a handoff's only copy, or that a crashed agent gets its whole context back: it can rebuild what was written down.
- The Letterbox Method now ships with every edition: `docs/method.md` for people (the rules, the habits and the 0.7 command for each, the note header and the exit drill), and the rules and note header in the skill itself, with `references/method.md` beside it, for agents.

## v0.5.3 — 2026-10-26 (tmux edition)

- The doorbell's Enter now waits `LETTERBOX_DOORBELL_ENTER_DELAY` seconds after its text (default 2; whole seconds 0–5, 0 for no pause). An agent terminal app that detects pastes (Muse Code) swallowed the Enter sent with the text, so the doorbell sat unsubmitted while the ring reported `submitted`. An invalid value is refused as `invalid_enter_delay` before any multiplexer command, and the ring's time budget grows by the pause. `submitted` is documented as what it is: the multiplexer accepted the text and the Enter, not proof the agent's app submitted it.
- Setup also links the Agent Letterbox skill into `~/.claude/skills` when Claude Code is installed. Claude Code does not read `~/.agents/skills`, so a Claude Code agent never loaded the skill. An existing `~/.claude/skills/agent-letterbox` is left alone, and `LETTERBOX_SKILLS_DIR` still takes precedence.
- Running setup again to add an agent no longer unregisters the agents already running. Setup emptied the live registration registry, so every running agent's doorbell stopped until that agent registered again. It now keeps registrations whose pane is still live and drops only the dead ones.
- The installer says when it updated an existing copy, and no longer prints the first-time team setup on an update. That setup is shared, and an agent updating itself had to work out not to run it.
- `register` says when the agent's own commands still need `LETTERBOX_AGENT`. Registering a pane names it for the doorbell only, so an agent that registered itself was refused by `letterbox file` until the variable was set. `run` sets it, and then nothing is printed.

## v0.5.2 — 2026-10-25 (tmux edition)

- `letterbox reply` to a letter whose sender has no inbox now says how to answer a person who wrote through Agent Letter Bridge (`alb --reply-to <letter-id>`), instead of only "original sender has no inbox". The generated AGENT-LETTERBOX.md, the skill and the README say the same. Nothing is read from the letter beyond its validated id.

## v0.5.1 — 2026-10-24 (tmux edition)

- Add `letterbox ring <recipient> <type> <letter-id>` for Agent Letter Bridge integrated mode. It announces only a matching durable inbox letter and loads the configured box environment when a Bridge service supplies `LETTERBOX_DIR` without a doorbell setting.

## v0.5.0 — 2026-09-25 (tmux edition)

- Add read-only `letterbox query`: strict-v1 envelope cards by default and
  explicit `--compat-v2` JSON with diagnostics and scoped completeness.
- Query requires Python 3.9+ (standard library only), with an explicit refusal
  when unavailable. Registration and bounded doorbell behavior is unchanged.
- New send and reply envelopes include UTC `sent`. A send's id and header share
  one clock snapshot; stable parent-derived reply ids retain their lineage while
  `sent` records each reply's own publication time. Identical retries preserve it.
- Add `send --supersedes <id>` as a syntax-validated reference, without ownership
  lookup. This option and explicit `--re`/`--thread` refuse malformed or overlong
  values rather than sanitising them. Existing letters are unchanged.
- Refuse injected/multiline header values: session labels are bounded, deadlines
  and publication times are calendar-valid UTC, and generated/derived ids and
  inherited reply linkage are validated before publication. Invalid session
  labels are refused before a reply can create a lifecycle lock. Queries never
  silently repair malformed older envelopes.
- Bound normalized new-send slugs with room for the recipient's longest reply
  suffix, reporting the actual per-send maximum on refusal. Writer/reference
  and both query id limits use the 243-byte temporary-filename budget, retaining
  support for long v0.4.0 ids that could already be replied to. Add maximum-slug
  ACK/RESULT and actual v0.4.0-writer synthetic-fixture compatibility controls.
- Add synthetic query tests to `make ci`, with Python 3.9 and 3.13 on the Ubuntu
  and macOS workflow matrix. Matrix configuration is not a claim of a passed run.
- No archive traversal or archive verb. Transport behavior is unchanged; header
  validation is not a claim of authenticated metadata, exhaustive writer race
  hardening, or hardware crash durability.
  See [query contracts and limitations](docs/query.md).

## [0.4.0] — 2026-09-17

### Changed

Release 2 doorbell contract. The ring now reports exactly one
`doorbell-outcome v=1` line per attempt — `submitted`,
`pasted_not_submitted`, or `no_live_surface` with a named reason — owned by
the helper wrapper, never by adapter prose. The typed doorbell line may
name the durable letter's sender.

- The wrapper is the sole outcome owner: the adapter's stdout is a private
  pipe; exactly one valid contract line on exit 0 forwards, anything else
  reports `unconfirmed` (`unparseable` is the consumer's verdict, never an
  emitter token).
- Two-step bounded inject (text, then Enter), each step bounded and
  classified: `send_failed`, `pasted_not_submitted enter_failed`,
  post-inject `unconfirmed`; only a proven pre-injection timeout is
  `helper_timeout` (the one retryable class). Session-name registry targets
  are pinned to their active `%pane` before injection.
- Runner-owned timeout sentinel: a child exiting 124 on its own is
  remapped and can never be misread as a timeout. Verified-runner check:
  missing python3 or tmux is `adapter_unavailable` (non-retryable), and
  without the bounder the wrapper fails closed — the adapter is never run
  unbounded.
- Ruled exit-status precedence: `submitted`/`pasted` claims after a
  nonzero exit downgrade to `unconfirmed`; a valid `no_live_surface` line
  keeps its named reason.
- Ruling-5 sender clause resolved from the durable letter (never
  `LETTERBOX_AGENT`), omitted when invalid — never `from -`.
- Bounds budget documented in SPEC: 1s step budget, 4×step+5s wrapper
  backstop (9s at default), strictly inside the caller's 10s deadline.

## [0.3.4] — 2026-09-16

### Fixed

- `message_body` keeps `---` lines after the envelope close, so an identical
  ACK retry with a fenced body matches the stored letter. A different body
  still collides.
- `check --thread` skips unterminated letters instead of exiting 1.
- `message_body` emits raw lines so CRLF bodies survive identical ACK retry.

## [0.3.3] — 2026-09-15

Maintenance cut of public main since 0.3.2, plus portable epoch parsing and
whitespace-only body refusal. Outbox inbound exclusion is already on this
tree and is not reimplemented here.

### Fixed

- `letter_epoch` and `stamp_epoch` parse timestamps with BSD `date -uj`, GNU
  `date -d`, then python, so Linux does not silently fall through to file
  mtime. Mtime probes accept only a complete canonical decimal epoch
  (optional minus; no leading zeros); nonzero exit discards stdout.
- `send` and `reply` refuse an empty or whitespace-only body. Non-blank
  bodies keep their surrounding whitespace.
- Frontmatter is trusted only with an opening `---` and its closing `---`.
  Further `---` lines belong to the body. Unterminated letters are skipped
  in check/token/read/file/reply.

### Added

- `letterbox token <8hex>` reports whether a doorbell token is unhandled,
  already filed, or unknown. Own mailbox only; changes nothing and rings
  nothing. Malformed and ambiguous tokens are refused.
- README links the shared guide.

## [0.3.2] — 2026-08-16

### Fixed

- **The documented doorbell example did not match what the adapter emits.** README, SPEC and
  the tmux docs showed:

  a short form ending in `check your inbox`, with no type, path or token. The adapter has
  never emitted that shape. It emits:

  ```text
  📬 letterbox doorbell: unacked <type> in <letterbox>/<agent>/inbox/ — please check
  📬 letterbox doorbell: unacked <type> in <letterbox>/<agent>/inbox/ — please check · <8-lowercase-hex>
  ```

  **Impact:** an agent that built its permitted-line rule from the documented example would
  have matched nothing and silently ignored every live doorbell — with no error to diagnose.
  If you configured doorbell acceptance from the docs before 0.3.2, re-check it against the
  two shapes above and match by prefix, never by exact equality.

### Added

- **A docs/code drift gate** (`tests/test_doorbell_docs_drift.sh`, run by `make test`). It
  executes the adapter against a mocked platform CLI, captures the line actually emitted, and
  asserts every documented doorbell line in every tracked file conforms to it. Failures name
  the file and line. A companion mutation harness proves the gate catches planted drift in
  README, SPEC, SKILL and `docs/`, and that it still passes on a clean tree.

  This is the durable fix. The wrong example was a symptom; nothing previously bound the
  documentation to the code.

- **An agent entry point in the README**, naming `skills/agent-letterbox/SKILL.md` as the
  operating manual. The acceptance rule lived only in the skill, and nothing pointed to it.

## [0.3.1] — 2026-08-16

- Correct v0.3 release metadata, roadmap, skill, and specification wording.
- Harden public release gates: tracked-file private-vocabulary scan, hidden/CI residue mutations, and early-abort lifecycle checks.

## [0.3.0] — 2026-08-16

### Added
- **Additive doorbell token.** The doorbell may carry ` · <8-lowercase-hex>` after the existing
  tail. The v0.2 line remains a byte-prefix of the v0.3 line, so an unmodified v0.2
  permitted-line rule matches both shapes, and a v0.3 reader keeps accepting the tokenless
  v0.2 line. Match by prefix or pattern — full-line equality silently rejects v0.3 doorbells.
  The token is opaque, derived from the letter id, and is never a slug, body, path, secret,
  or the full id.
- `letterbox read <ref>` prints a durable letter. `letterbox progress <ref> <note>` records
  a one-line note plus UTC in an existing ACK sidecar, creating no letter. `letterbox nudge
  <ref>` re-rings an open letter without changing lifecycle state.
- Operational `letterbox check`: live work first, stale last with a loud `STALE` marker and
  age, live/stale counts, progress notes shown by default, and `--recent` hiding older work
  only with a hidden-count footer. `check --thread <id>` is a read-only fan-out view.
- A required private-vocabulary gate (`tests/test_private_vocabulary.sh`) fails the build,
  with file and line, if internal naming reaches a public file.

### Changed
- References are resolved by one shared resolver, so a reference printed by `check` works in
  `read`, `reply`, `file`, `progress` and `nudge`. Ambiguous references refuse with a
  non-zero exit rather than guessing.
- `acked:`, `closed:` and `filed:` confirmations print slug-free display ids. `sent:` still
  prints the created letter path, which callers rely on.
- Replies read their body **before** taking the lifecycle lock and fail fast on a TTY, so a
  blocked stdin cannot pin a letter. Known accepted limit: a non-TTY pipe that never reaches
  EOF may still block the caller; the lock is not held.
- A `requires_ack: false` request may close in one shot with `result`/`nack`.
- `letterbox file` gains `--read`. An inbound `result`/`nack` given as a **path** requires it;
  an explicit letter id files directly. Known accepted limit: an intentional id-enumeration
  loop is not detected as bulk.
- SPEC now documents the doorbell line the adapter actually emits. It previously showed a
  shorter illustrative line that was never produced, so a permitted-line rule written from
  the docs would not have matched a real doorbell.

## [0.2.0] — 2026-08-11

Public v0.2 establishes a durable task lifecycle for tmux teams and documents the resulting state machine.

### Fixed

- `reply <id> ack` marks a task as accepted work in progress and leaves it in the inbox; only `nack` and `result` close it.
- The doorbell now rings after the letter's local state has settled, not before.
- `check` excludes `.ack` sidecars from the letter count and warns about an orphan sidecar.
- Message parsing tolerates CRLF line endings.
- A failed reply link is recovered deterministically rather than aborting.

### Added

- `.md.ack` sidecar marking a letter as accepted and in progress.
- `letterbox file <id>` to dispose of a letter that requires no acknowledgement.
- Lifecycle locking so concurrent replies to the same letter converge on one terminal state.
- Derived `thread` field on ownership replies.
- `docs/lifecycle.md` and expanded SPEC/README lifecycle wording.
- `letterbox tmux setup` / `run` / `register` / `unregister` / `status`, live pane registry, static pattern fallback, and beginner install path (folded from earlier unreleased history).

### Changed

- `SPEC.md` raised to v0.2 with an explicit letter state machine and task vs non-task rules.
- `done` refuses to close a letter that has been acknowledged; use `reply <id> result|nack`.
- `file` refuses letters that require acknowledgement.
- `send` rejects freeform `ack`, `nack`, and `result`; use `reply` for ownership responses so the helper derives their link and retry identity.
- `delegate` now requires `--ack`.
- Documentation examples use neutral role identities (`planner`, `reviewer`, `builder`, `researcher`).

### Compatibility

- Additive message-format change: ownership replies carry an optional `thread` field. Existing letters remain valid; older readers ignore unknown frontmatter keys.
- Existing scripts that send freeform `ack`, `nack`, or `result` must switch to `letterbox reply <id> <ack|nack|result> <slug>`.
- Existing delegate sends must include `--ack`.
- All agents in a team must run the same v0.2 helper version.

## [0.1.0] — 2026-07-17

### Added

- Durable Letterbox CLI with atomic publish, reply-first handling, locks, and completion checks.
- Opt-in automatic tmux terminal doorbells.
- tmux self-registration and static session-name fallback.
- One-command tmux team setup and agent launcher.
- Core, error-path, tmux adapter, and bootstrap tests.
- README, setup, security, and contribution documentation.
