# Changelog

All notable changes to the engineering-toolkit (`etk`) plugin will be documented in this file.

## [2.20.0] - 2026-12-31 — the cmux and conduct skills are removed

### Removed

- **The `cmux` skill, because it started from GPL-3.0-or-later text and this repository is MIT.** It began as an adaptation of the skills that
  [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) publishes. For cmux, use the project's own skills.
- **`conduct`, with its command and its launcher, because it was built on the `cmux` skill.** Its license is not the reason. To choose how to run a
  piece of work, use `/etk:auto-research`, or `/etk:develop` for a feature and `/etk:fix-bug` for a bug.
- Older versions in this repository's Git history still contain the `cmux` skill.

## [2.19.1] - 2026-12-31 — credits for third-party text

### Added

- **`THIRD_PARTY_NOTICES.md` names the outside sources that we found in this plugin, with their licenses**: Matt Pocock's skills (`caveman`, `zoom-out`, `audit-skill`),
  loop-engineering (`agent-loops`, `auto-research`), OrchestKit (parts of `agent-loops` and `brainstorming`), and debug-skill and superpowers
  (approaches, no shared wording), all MIT. It also lists the texts that began in `ai-agent-hub`, with that
  project's license.

## [2.19.0] - 2026-08-05 — forking strips the interactive channel; Socratic mode restored (#134)

### Fixed

- **`brainstorming` no longer declares `context: fork`, restoring its primary mode.** Measured on
  CC 2.1.222: **a forked skill has no `AskUserQuestion` tool at all**, so Socratic questioning could
  not ask anything. Three-arm probe with a passing positive control — a non-forked skill reached the
  user; `context: fork` did not, in either background mode.
- **⚠ `background: false` does NOT fix an interactivity gap, despite how it reads.** It is a real,
  working key — the probe arm that set it demonstrably did not background — but it controls only
  **whether the parent waits**, not whether the fork can prompt. That arm still ran as a separate
  agent thread with no `AskUserQuestion`. Anyone reaching for it to restore a prompt will get a
  behaviour change and no channel.
- **The cause is `context: fork`, not the v2.1.218 background default.** v2.1.218 changed
  *visibility* by adding the "Running in the background" announcement that made the gap noticeable.
  ⚠ Whether the key stripped the channel on **pre-2.1.218 CC is NOT established** and is not
  claimed here.

### Added

- **No-Interlocutor Guard in `brainstorming`, `auto-research`, and `development-pipeline`.** A skill
  that cannot reach the user must say so, complete what does not depend on an answer, and return the
  open questions verbatim for the caller to relay — **never invent an answer or take a silent
  default**. In every measured run the model noticed the missing tool and declined to fabricate, but
  that was *discretionary*; nothing required it. The failure this prevents is not a crash: it is a
  confident design built on invented intent, a pipeline reporting six passed human checkpoints
  having asked nothing, or an expensive fan-out that self-approved its own cost gate.

### Changed

- `auto-research` and `development-pipeline` **keep `context: fork` deliberately.** Their gates are
  approve/reject, which a parent can relay faithfully; removing the fork would cost context
  isolation on the repo's highest fan-out route (~11 agents on a `design` route). Iterative Socratic
  dialogue cannot be relayed, which is why `brainstorming` was treated differently.
- `brainstorming --deep` was **not** exempt from the defect: its Phase 5 ("Interactive Refinement")
  also blocks on `AskUserQuestion` and re-runs Phase 2 agents from the answer — so the proposal to
  keep `--deep` forked rested on a false premise.

Full write-up: `docs/reviews/2026-08-05_134-fork-interactive-channel.md`.

## [2.18.2] - 2026-08-01 — hook logs no longer leak into the real ~/.claude (#105)

### Fixed

- **`getLogDir()`'s fallback now honors `CLAUDE_CONFIG_DIR`** before `$HOME/.claude`. Keying it off
  `HOME` alone meant the per-plugin `CLAUDE_CONFIG_DIR` isolation in every `vitest.config.ts` could
  never cover logging — that isolation (added during #82) made snapshot-writing hermetic and left
  log-writing exactly as leaky as before. Test runs wrote **28 MB across 6 directories** into the
  developer's real home, and this plugin's own `/etk:review-stats` read those fixtures back as real
  review history (#106, fixed in 2.18.1).
- **`shared/hooks-infra/vitest.config.ts` gained `CLAUDE_CONFIG_DIR`** — it was the one config of
  six without it, which is why `~/.claude/logs/plugin/` accumulated 1026 fabricated rows.

`CLAUDE_PLUGIN_DATA` still takes precedence, so **live hook logging is unchanged**. etk bundles the
shared library, so its `dist` changed and this bump ships it.

Pinned by 4 new cases in the symlinked `tests/lib/logging.test.ts`, including a guard asserting the
resolved directory is **not** under the real `HOME` when `CLAUDE_CONFIG_DIR` isolates it.


⚠ **Existing logs are not migrated.** For a user with `CLAUDE_CONFIG_DIR` set, prior logs stay at
`$HOME/.claude/logs/<plugin>/` while new writes go to `$CLAUDE_CONFIG_DIR/logs/<plugin>/` — chasing
history means reading both. The realistic path to hitting this is `bin/` scripts and manual `tsx`
invocations, which run with `CLAUDE_PLUGIN_DATA` unset. `/ctk:doctor` and `/etk:review-stats` were
updated in the same change to search the relocated tree (and to keep excluding the `logs/plugin/`
fixture directory, whose filter was `.claude`-anchored and would have missed a relocated one).
## [2.18.1] - 2026-08-01 — `/review-stats` read the wrong log tree (#106)

### Fixed

- **`/etk:review-stats` searched a directory live hooks never write to.** It ran
  `find "$HOME/.claude/logs"`, which cannot reach `$HOME/.claude/plugins/data/…` — where
  `review-logger` actually writes, because `getLogDir()` prefers `CLAUDE_PLUGIN_DATA` and CC sets
  that for real hook dispatch. **The two trees are disjoint**, so the command did not merely under-
  report: on a machine whose legacy tree held only test residue it reported **1026 reviews that
  never happened and zero real ones** — and read as a working feature.

  Now searches `$CLAUDE_PLUGIN_DATA`, `~/.claude/plugins/data`, and the legacy `~/.claude/logs`,
  skipping roots that do not exist so `find` needs no error suppression (a swallowed failure here
  would look identical to "no data").

- **`~/.claude/logs/plugin/` is excluded by construction.** Every production `run-hook-wrapper.sh`
  exports a real `CLAUDE_PLUGIN_NAME` (`continuity`/`devops`/`ai`/`frontend`/`engineering`);
  `'plugin'` is the fallback used only when that variable is unset — i.e. the test suite. Nothing
  that reached a user writes there.

  ⚠ **Deliberately not filtered by `session_id`.** Fixtures use many ids (`abc`, `s1`, `test`,
  `a5f8a1c4`, …), so an id blocklist would have been a guess that silently rots. Residual test rows
  in the *other* legacy directories are #105's to fix at the source.

- **The command now names its sources**, with a row count per file. The failure mode it replaced was
  a plausible number from an unnamed directory; printing what was read makes it self-diagnosing.
  The user-facing `Source:` footer, which documented the wrong path, is corrected.

Verified with a three-cell probe: the 1026 test rows are **not** surfaced (must-not-find); a
`CLAUDE_PLUGIN_DATA` override **is** found; and the real `~/.claude/plugins/data/<id>/logs/` shape
**is** found (both must-find). Probe artifacts removed and verified absent.

## [2.18.0] - 2026-07-31 — `/etk:fix-bug` reports to the tracker it read from

Closes #71, the remainder of #69. Release 2.16.0 (PR #70) shipped the GitHub **read** path and its
own body said so — but it also carried `Closes #69`, so the pinned remainder closed with it. This
completes the round trip.

### Added

- **GitHub write-back.** After opening the PR, `/etk:fix-bug` now comments on the GitHub issue it
  read from via `gh issue comment`, mirroring the Jira branch's `addCommentToJiraIssue`. If `gh` is
  unavailable or unauthenticated it says so and skips, rather than reporting success for a comment
  that was never posted.

### Fixed

- **The command advertised only Jira, so the read path shipped in 2.16.0 was undiscoverable.** The
  `description` frontmatter read *"Investigate and fix a bug from a Jira ticket"*; a user holding a
  GitHub issue had no reason to invoke it. The intro, the usage block (which showed no GitHub
  example at all) and the related-commands table had the same gap. **A description that
  misdescribes the tool is worse than a missing feature** — the capability existed and could not be
  found.
- **Investigation-step vocabulary.** Step 3's *"If the ticket has error messages"* now reads *"the
  bug report"*; after 2.16.0 the model could have read a GitHub **issue** and still be told to look
  at "the ticket".
- **Templating renders per tracker.** The commit trailer, `prepare-pr --closes`, and the Phase-6
  summary took a bare `<ticket>` that only ever rendered Jira-shaped. Now `<ref>` is `PROJ-123` for
  Jira and `#71` for GitHub, and the brackets are omitted entirely for free-text bugs instead of
  emitting an empty `[]`.
- **Tool table** now lists the GitHub verbs alongside the Atlassian MCP ones, and marks the Jira
  transition as having no GitHub analogue.

### Deliberately NOT added — both are decisions, not omissions

- **No GitHub status transition.** GitHub has no status field. An `in-progress` label errors unless
  it already exists in the repo, and an assignee signals ownership rather than progress. The PR
  that references the issue already appears on its timeline, so **the PR is the in-progress
  signal**.
- **No explicit `gh issue close`.** The `Closes #<n>` keyword closes the issue when the fix
  **lands**; closing here would fire when the PR **opens**, which is a different event. ⚠ This is
  the precise failure that created #71 — a keyword that closed more than its PR delivered. The
  lesson was to check what a PR actually completes before writing the keyword, **not** to add a
  second closing path that would race the first. Both reasons are recorded in the command body so
  they are not "fixed" later by someone reading the absence as an oversight.

Command and skill prose only. No hook, agent, or TypeScript source touched; skill/agent/command
counts unchanged at 27/5/21.

## [2.17.2] - 2026-07-31 — a fleet's sidebar state is teardown too

### Fixed

- **`agent-fleets.md` § Visibility told you how to paint the sidebar and never how to wipe it.**
  `set-status`, `set-progress` and `log` were documented as the fleet dashboard; the `clear-*`
  counterparts were not. Teardown covered panes and workspaces only, so a run that closed its lanes
  correctly still left a stale "3/3 done" pill and a full progress bar on a workspace doing nothing.
  Observed 2026-07-31 after a fleet whose pane teardown was otherwise clean.
- New **§ Sidebar teardown** in `agent-fleets.md` with the three verbs and two traps that are easy
  to hit:
  - **They are absent from `set-status --help`.** The setter documents no way to unset; the
    `clear-*` verbs appear only in top-level `cmux --help` and `cmux capabilities --json`.
  - **`clear-status` is key-scoped, `clear-log` is not.** cmux keeps its own hook-managed pills on
    the same workspace (`claude_code=Running`); clearing those reads as tidying and actually breaks
    cmux's display. `clear-log` wipes the workspace's entire activity log, so `list-log` first when
    anything else might be writing there.
  - Verify with `cmux sidebar-state` — `status_count` / `progress` / `log_count` are the checkable
    done-condition, the way `cmux tree` is for panes.
- **`conduct/SKILL.md` Phase 4 and `routing-map.md` pattern 4** now say teardown is not finished
  when the panes close, and cite the new section rather than restating it.

Docs only — no behavior change, no code touched.

## [2.17.1] - 2026-07-30 — `/etk:conduct` command description trimmed to house style

### Changed

- **`commands/conduct.md` `description` no longer narrates the skill's internals.** It listed the
  classification axes and enumerated all six topologies (`solo, pane, broadcast, shard, race,
  develop-fleet`) — a 230-char restatement of what the skill body already says, in the one field
  that exists to be a picker label. Now matches the house style of its closest sibling
  (`commands/auto-research.md`): what it does, plus one "Use when" clause.
- The same leak was fixed in the **skill** `description` at 2.17.0 under the `/etk:audit-skill`
  release gate; the command file was flagged in the same pass and deferred, because a command
  description is a user-invoked picker label rather than permanent per-turn model context, so the
  context-rent argument is weaker. Fixed here for consistency.

**Version bump rationale**: descriptions are user-visible, and CC only re-resolves an installed
plugin when the declared version differs — so an unbumped description fix is one no installed user
would ever receive. Same rule settled under #75 for CHANGELOG corrections.

## [2.17.0] - 2026-07-30 — new skill: conduct (the cmux Conductor) + the cmux fleet doctrine

Ports the cmux/conduct execution-orchestration line developed in the upstream work fork
(11 releases there: 2.17.0, 2.18.0, 2.19.0, 2.20.0, 2.21.0, 2.24.0–2.29.0), de-fingerprinted and
adapted to claude-forge conventions. Conduct and `/etk:auto-research` are **siblings, not nested**:
auto-research routes a goal to *which process*; conduct routes a work item to *what execution shape
that process runs in* — including "none".

### Added

- **New skill `conduct` + `/etk:conduct` command — the cmux Conductor.** Classifies a work item on
  four axes (scope · lanes · visibility · diversity) plus a fifth **Container** axis read from live
  cmux state, then routes to one of 7 execution patterns (race+verify · broadcast · pipeline solo ·
  develop-fleet · sweep · single watch pane · L0 solo). Core discipline is **the lowest rung that
  does the job** — a fleet must be *earned*, never assumed. Emit-first: conduct produces the
  ready-to-run invocation and confirms at a Phase-3 gate before driving anything.
- **`skills/conduct/references/routing-map.md`** — per-pattern emission templates, the Placement
  branch, and worked examples doubling as a routing mini-benchmark.
- **`skills/conduct/scripts/cmux-conduct.sh`** — cold-start launcher that boots a cmux workspace
  already running `/etk:conduct`. Deliberately thin (creates the container, hands off); refuses to
  run from *inside* cmux, where the Container axis already governs placement.
- **`skills/cmux/references/agent-fleets.md`** — the fleet doctrine: where tiers are legal, the
  job-title Identity roster (a lane is a teammate — `📊 Auditor·etk`, never `shard-2`), the sidebar
  Visibility layer, race dispatch, the **three-gate fan-in** reconcile, and the **give-up bound**
  for retries.
- **`skills/cmux/references/read-and-notify.md`** — event-driven waiting, and the collection
  contract: **collect from a result FILE, never from the screen.**

### Changed

- **`skills/cmux/SKILL.md` re-baselined against cmux 0.64.20** (191 → 316 lines): `identify` vs
  `current-workspace` semantics, nesting agents under the current workspace, `workspace-group`,
  agent-session surface opacity, `--placement dock`, per-workspace `todo`, and 8 new pitfalls.
- **`skills/agent-loops/references/dispatch-policy.md`** — adds the **cross-process carve-out**: the
  no-nested-agents constraint binds *within one session*, so independent CC sessions in cmux panes
  are each their own main loop and a third tier is reachable by composition across sessions, never
  by nesting. L2 mechanics now also name `.squad/locks/*.lock` for shared coordination state.
- **`skills/auto-research/SKILL.md`** — four improvements carried over from the fork: fan-out
  dispatch now specifies `run_in_background: false` (subagents are background-by-default as of CC
  v2.1.198+, and every fan-out route needs its agents' results before its next phase); the Recipe
  Presets table is **single-sourced** to `references/recipes.md` (which was already strictly
  richer) instead of restating it; Safety Rails cite the harness-level cost ceiling
  (`enforceAvailableModels` / `soft_deny`); and Related Skills now lists all four previously-missing
  routing targets.

### Fixed

- **The WKWebView trust boundary is preserved across the `cmux/SKILL.md` rewrite.** The 191 → 316
  line replacement initially dropped the paragraph declaring page text, DOM, `eval` results and
  console/network output **untrusted data, not instructions** — a prompt-injection guard on the one
  section that ingests attacker-controllable text, and one every peer browser skill carries
  (`ftk:agent-browser`, `ftk:browser-content-capture`, `ftk:stitch`). A fork-vs-destination diff is
  structurally **blind** to this class: the loss is against the *pre-existing forge file*, not
  against the port source, so nothing in the source could reveal it. Restored and extended to cover
  content a lane pipes into its result file. **Lesson: when a port REPLACES a file wholesale, diff
  the destination against its own previous version too — the port source cannot show you what only
  the destination had.**
- **Five dead cross-references removed** from the ported files: `§ Wait for Completion` (heading
  renamed to `§ Waiting on Agents`), three `playbook P1/P4/P5` citations (work-fork residue — no
  such document exists here), and `read-and-notify.md § dispatchers` (actual heading is
  `§ 7. Composed dispatchers`).
- **The `new-pane` invariant now states the same exception count everywhere.** `agent-fleets.md`
  and `routing-map.md` said "sole/one exception" while `conduct/SKILL.md` — and `agent-fleets.md`'s
  own § Visibility, which calls it "named exception 2" — described **two**. All three now name both
  (race dispatch, and the sidebar-dashboard tier).
- **etk's hook count and name corrected in four places.** etk registers exactly **one** hook,
  `continuity-recommendation` (verified in both `hooks/hooks.json` and `hooks/src/index.ts`).
  `review-logger` is a *shared* hook owned by **ctk**; root `CLAUDE.md` (both tables), etk
  `CLAUDE.md`, and etk `README.md` all wrongly attributed it to etk.
- **etk `README.md` count drift closed.** It declared `20 Commands` over a list of 19 against a
  truth of 21 (missing `audit-skill`, `post-mr-comments`, and `conduct` itself; listing a
  non-existent `review-mr` command), named a non-existent `logic-validator` agent instead of
  `adversarial-verifier`, and pinned `Version: 2.7.1` — ten minors stale.

### Notes on the port

- **De-fingerprinted**, per the same convention as the earlier `commands/fix-bug.md` pass: company
  ticket keys `NAPP-###` → `PROJ-###`, and company workspace/feature names replaced with neutral
  placeholders. Verified zero remaining hits.
- **`cotk:coordinate` reference removed** — that plugin exists only in the work fork. The point it
  illustrated (a race deliberately inverts dedup discipline) now cites
  `agent-loops/references/dispatch-policy.md` § Failure modes instead.
- **A ported line claiming ctk's `WorktreeCreate` hook seeds each agent worktree was NOT taken** —
  it is false here and is the exact claim **2.16.2 (below) exists to correct**. ctk deliberately
  registers no `WorktreeCreate` hook (issue #78): that event is a *provider*, and an observer-style
  hook there disables CC's own `git worktree add` for every user. Replaced with the correct
  statement.
- **Three cited measurement records ported** into `docs/reviews/` so the evidence behind the
  three-gate fan-in, the give-up bound, and the file-not-screen collection contract resolves. Each
  carries a provenance header: they were measured in the work fork, on **that** fork's etk version
  line, and have not been re-run here. Two `docs/plans/` citations were dropped instead of ported —
  that directory is gitignored in this repo, so those paths could never resolve.

## [2.16.2] - 2026-07-28 — correct a false claim about worktree continuity seeding (#78)

### Fixed

- **`/etk:start-parallel` Step 2 no longer claims ctk's `WorktreeCreate` hook seeds continuity state
  in each agent worktree.** That was wrong twice over: `git worktree add` run in a shell never fires
  CC's `WorktreeCreate` event at all (it fires only for `--worktree`, `isolation: "worktree"`,
  background sessions, and the `EnterWorktree` tool), and ctk's hook was itself broken and has been
  removed in ctk 2.11.0. Each agent does get its own continuity state — but because it is a separate
  session in a separate directory, not because of any hook. An inline correction note records the
  prior claim rather than silently deleting it.

**Note on the 2.10.0 entry below** (*"ctk's `WorktreeCreate` hook fires on each, seeding per-agent
continuity"*): that released entry carries the same false claim.

**Decision made 2026-07-30 (#75):** factual corrections to already-released CHANGELOG entries are
applied **in place, marked as corrections** — a reader landing on the old entry should not be handed
a false statement, and annotating beats rewriting. On versioning: a correction **rides whatever
release is already shipping**; when the correction is the *only* change, it **takes its own patch
bump**, because Claude Code re-resolves an install only when the version differs, so an unbumped
correction is one no user ever receives. The 2.10.0 entry below is corrected on that basis; etk
carries no bump here because this correction ships inside etk's existing unreleased entry.

## [2.16.1] - 2026-07-27 — one derivation for the log-level variable, and a CI check that docs match code

Shared library, tests and CI. No skill, agent or command behaviour changed.

### Fixed

**The log-level env var name was derived in two places, and the second had no tests** (closes #74).

`lib/logging.ts:122` and `getHookEnvironment()` in `types.ts:1070` each built `${CLAUDE_PLUGIN_NAME.toUpperCase()}_LOG_LEVEL` independently. The `types.ts` copy is **public API** — re-exported from all five plugins — and had **zero tests and zero callers**, so nothing constrained it. The two copies had already diverged in behaviour: it neither lower-cased nor validated the value, so `<PLUGIN>_LOG_LEVEL=BOGUS` returned `'BOGUS'` typed as a `LogLevel` while the logger itself fell back to `'warn'`. One variable, two answers.

Both readers now call `logLevelEnvVarName()` and `resolveLogLevel()`, exported from `lib/logging.ts`.

**Log-level validation accepted inherited prototype keys.** The check was `envLevel in LOG_LEVEL_VALUES`, which consults the prototype chain. Because the value is lower-cased first, the reachable inputs are only the prototype keys that are already lower-case: `constructor` and `__proto__`. Neither indexes to `undefined` — `in` returning true means the property is reachable, so they index to the Object constructor and to `Object.prototype` respectively. The damage is downstream in `shouldLog()`, where `number >= function` and `number >= object` both coerce to `NaN` and compare false, silencing **every** log line instead of falling back to `warn`. Now an own-property check.

(An earlier draft of this entry cited `<PLUGIN>_LOG_LEVEL=toString` as the trigger and said it indexed to `undefined`. Both halves were wrong — `toString` arrives as `tostring`, which is not a key under either check, so that input was never a bug. Corrected before release after an adversarial review refuted it.)

### Added

**CI enforcement of the log-level identity** — check 6 of `scripts/validate-versions.sh`, already wired to the `versions` job. Per plugin it asserts:

- `CLAUDE_PLUGIN_NAME` is a valid shell identifier
- `vitest.config.ts` runs under the **same** name as `run-hook-wrapper.sh` (this disagreement *is* #63)
- `CLAUDE.md` documents exactly `UPPER(name)_LOG_LEVEL` and no other `*_LOG_LEVEL` name

This is the signal that did not exist when #63 shipped: corrupting the documented name previously left the plugin suite, the shared suite and this script all at exit 0, and nothing under `scripts/`, `.github/` or `tools/` mentioned `LOG_LEVEL` at all. Guarded by three negative fixtures — `tests/fixtures/versions/bad-{logvar,plugin-id,test-identity}/` — so deleting the check cannot pass silently, since check 6 skips any plugin without a wrapper.

**29 tests for `getHookEnvironment()` and the identity helpers** — `tests/lib/hook-environment.test.ts`, linked into all five plugins. This surface previously had none.

### Changed

Plugin names are now **required** to match `[A-Za-z_][A-Za-z0-9_]*`, stated in root `CLAUDE.md`'s "Adding a New Plugin" procedure and enforced in CI. `export AI-TOOLKIT_LOG_LEVEL=debug` is rejected by POSIX `sh` as "not a valid identifier" while Node accepts the key, producing a knob that can be read but never set. The name is deliberately **not** normalised in code — normalising would let a violating name work by accident and re-open the gap between the log directory name and the variable name.

## [2.16.0] - 2026-07-27 — `/etk:fix-bug` can finally read the tickets it can already file PRs against

Command only — one file. No skill, agent or hook behaviour changed.

### Added

**A GitHub-issue input path for `/etk:fix-bug`** (closes #69). The command could already *open* a
GitHub PR — `prepare-pr` was made VCS-agnostic in 2.9.0 — but its input side had never followed.
Phase 1 recognised exactly a Jira key or free text, and Phase 2 branched two ways, neither of them
GitHub. A census of the whole command for `gh`/`github`/`glab`/`gitlab` returned two hits, both on
the output side.

The practical failure was silent, which is why it survived: `/etk:fix-bug 63` parsed `63` as *free
text*, skipped context-gathering entirely, and left the model reasoning from a two-character string
with no error to signal it. Phase 1 now reads `#123`, a bare number, or an issue URL as a ticket
reference, and Phase 2 gains an "If GitHub issue provided" branch using
`gh issue view <n> --json title,body,comments,labels,state,url` that extracts the same five fields
the Jira branch does.

Two deliberate refusals in that branch: **priority is not invented** when no label carries one
(GitHub has no priority field), and an unavailable or unauthenticated `gh` **says so and falls back**
rather than proceeding as though the issue had been read — the silent-degradation mode this fix
exists to remove.

Found while planning #47 (T4, Gate 1 pilot), which #58 had amended to run against a real GitHub
issue — making this a hard blocker on the pilot as scoped rather than a convenience.

**Verification caveat, stated rather than implied:** commands are markdown and no unit test can
cover this. It is verified by running it.

## [2.15.1] - 2026-07-19 — L3 promotion freeze, because a promotion gate that reads "correct on review" is unfalsifiable when reviews go missing

Docs only — one reference file. No skill, agent, command or hook behaviour changed.

### Added

**An active freeze on L2 → L3 promotions**, recorded in `auto-research/references/autonomy-ladder.md` beside the promotion gates it modifies, rather than left as a verbal agreement.

The trigger is measured, not precautionary. Dispatched reviewers reach `stop_reason: end_turn` carrying a complete report and that report **does not reach the caller** — observed at **1 of 4** in a single session and root-caused to a teammate delivery-path defect (naming an agent spawns `taskKind: in_process_teammate`, whose completion signal is *idle*, not a return value). A second and unrelated defect kills forked skills outright: a PreToolUse deny is terminal for a fork, so `/review-mr` can return empty having written nothing.

Why this blocks promotion specifically: the **L2 → L3** gate reads *"the proposals have been correct on review."* A silent reviewer makes that gate **unfalsifiable** — it looks passed and was never run. An L1 dispatch intended to buy independence degrades to L0 while still reporting success, which is the worst failure mode a trust boundary can have.

Scope is deliberately narrow. **L1 and L2 keep running**; L2 propose-don't-apply becomes the ceiling, and since a human reads every diff there, the broken reviewer costs coverage rather than safety. **Existing L3 routes are unaffected** — they were promoted on evidence predating the defect and are gated by non-agent checkers. That is also the standing exemption: *a gate enforced by something that cannot go silent* (tests, exit codes) is not affected by this freeze.

The lift condition is written down with the freeze: dispatched reports demonstrably reaching the caller, either by fixing the delivery defect or by adding a detector that makes non-delivery **loud instead of invisible**. Until then the operating rule is that a missing review is a *failed* gate, not a clean one.

## [2.15.0] - 2026-07-18 — dispatch ladder: per-route agent-dispatch policy + adversarial-verifier agent

The router (auto-research) knew *which skill* handles a goal, but each skill improvised *how many agents* to throw at it — only `review-mr` and `brainstorming --deep` had written dispatch rules, `develop --parallel` spawned "fresh subagents" with no specialist selection, and the adversarial refute-prompt that caught real defects in 4 consecutive PRs was re-typed by hand each time. Design vetted via a strategy-brief playground; decisions: phased A→D, read-only verifier agent, policy lives in agent-loops.

### Added

- **`agent-loops/references/dispatch-policy.md`** — the dispatch ladder (L0 solo default → L1 single specialist → L2 team fan-out → L3 dynamic `Workflow`), single-sourced: escalation criteria per rung, the route→rung map (pointing at the review-mr/brainstorm dispatch tables as exemplars, not duplicating them), the no-nesting structural constraint, model-economics pointers, and the fan-out failure modes (fan-out theater, silent-return orchestration, wrong-specialist dispatch). The orthogonal axis to the autonomy ladder: *how many minds*, not *how unattended*. L3 stays gated on explicit user opt-in — the ladder must not defeat the `Workflow` gate.
- **`agents/adversarial-verifier.md`** (etk's 5th agent) — codifies the refute-first verification pattern: read-only by construction (no Write/Edit), restates refutation targets, verifies against ground truth (never the author's narrative), cites `file:line` per finding, per-target CLEAN/finding verdicts, SHIP / FIX-FIRST (or CLOSED / NOT-CLOSED) overall.
- **`develop` Phase 4 domain→agent map** (`development-pipeline/SKILL.md` § Parallel Dispatch): tests→`etk:tdd-implementer` · frontend→`ftk:ui-developer` · backend→`dtk:devops-architect` · LLM→`atk:ai-ml-engineer`, honoring each agent's "Do NOT use for" clause, single-message dispatch, worktrees on file collision. **Phase 5 gains an L1 independent-review gate** (adversarial-verifier / quality-reviewer) for non-trivial builds.

### Notes

- Phase D (cheap-tier model pilot) is deliberately NOT shipped — it piggybacks the next planned review wave per the existing pilot-before-flipping rule.
- etk agent count 4 → **5** (CLAUDE.md, marketplace, README reconciled).

## [2.14.1] - 2026-07-17 — fix: /review-mr silently returned nothing (forked return contract)

`/etk:review-mr` runs `context: fork`, so the fork's **final message is the only thing the caller sees**. But the pipeline emitted the synthesized Phase-6 report mid-run and then ended on a terse Phase-7c hand-off block ("✓ Wrote findings… This skill is exiting now") — so the review was buried, not returned. In the common **zero-findings** case (a clean, low-risk PR) there were no artifacts to write and nothing to hand off, so the fork improvised its final message: sometimes the review (worked), sometimes an empty "Skill execution completed" — the review silently lost. This shipped as a real "the review skill returns nothing" failure (observed on PR #32 this session; noted in the 2026-07-17 handoff as a recurring loose thread).

### Fixed

- **Explicit forked return contract** (`review-mr/SKILL.md` § Output): the fork's final message **MUST** be the Phase-6 synthesized report; artifacts (when there are findings) are written *before* the report; the terse hand-off is never the last thing; a bare "completed" is a skill failure.
- **Zero-findings path** now returns the full report directly (empty Concerns + SHIP/APPROVE) and skips artifact-writing — reconciled across `SKILL.md` (§ Output + phase-table row 7), `references/phase-6-synthesis.md` § 6d, and `references/phase-7-artifacts.md` (intro, § 7c, hard-exit). Independent review verified all four spots agree and no "write artifacts → exit" residue remains.

> Docs/prompt-contract fix only — no code, no `dist`. Behavioral confirmation lands the next time `/etk:review-mr` runs on an installed build carrying this change.

## [2.14.0] - 2026-07-17 — unattended-run governance: two execution contexts, corrected settings-inheritance premise

The 2.13.0 routine docs pointed to a "pending governance-defaults effort" and implied the `.claude/settings.json` model/permission floor would govern routines. Grounding against Claude Code's routines + model-configuration docs proved that premise **false**: `/schedule` **cloud** routines run on Anthropic-managed VMs and do **not** read local `.claude/settings.json` — only server-managed settings reach them, and they run with no permission-mode picker or approval prompts. A governance doc written on the old premise would have shipped guardrails that never load.

### Added

- **`auto-research/references/unattended-governance.md`** — a two-context governance map. **In-session unattended** (`/loop`, `--unattended`, `CronCreate`) honors `.claude/settings.json`, so the `hard_deny` baseline + `enforceAvailableModels` apply (but `soft_deny` is "prompt before" → near-useless with no human). **Cloud routine** (`/schedule`) reads only server-managed settings and is governed by its creation-form scopes: per-routine model selector (cost pin), network access, connector minimization, "unrestricted branch pushes" OFF (→ `claude/` branches), and a propose-only prompt (no approval prompts exist). Includes a rung→control mapping per context and an explicit **"unverified — test before relying"** box for the CC behaviors the docs don't confirm (`autoMode.*` effect on routines, `soft_deny`-with-no-human, `enforceAvailableModels` on routines beyond the selector).

### Fixed

- **`routine-recipes.md` § Governance** — point 2 (shipped in 2.13.0) implied the settings.json floor becomes "the enforced default set for routines." Corrected to the two-context reality and repointed to `unattended-governance.md`.
- **root `CLAUDE.md` § Model & MCP governance** — added a note that those keys govern *local* sessions; cloud routines need **server-managed** settings + creation-form scopes.

## [2.13.0] - 2026-07-17 — routine recipes: skill→routine-safety classifier + BUY-NOT-BUILD scheduling

The autonomy docs mapped the ~6 auto-research *routes* to rungs, but never answered "can I run **this** skill as a scheduled routine, and how?" — the question an installer with ~85 skills actually asks. This adds that layer without adding machinery: routines ride Claude Code's native `/schedule` (persistent cloud routines) and inherit the existing rungs and rails unchanged.

### Added

- **`auto-research/references/routine-recipes.md`** — a new reference with four things that existed nowhere: (1) **buy-not-build** framing — `/schedule` (the claude.ai triggers API, persistent cloud routines) *is* the scheduler; we ship recipes over it, not a daemon; (2) a **skill→routine-safety classifier** — the rule ("produces a report/proposal from observable state with no human in the loop; writes only a ledger") plus the routine-worthy L1 shortlist (`audit-skill`, `verify`, `review-mr`, `doctor`, `check-maintenance`, `continuity-metrics`, `review-stats`, and the by-intent reporters `hipaa-compliance-checker`/`investigate-sentry`) and the three "not routine material" buckets (knowledge libraries, interactive orchestrators, setup/one-shot); (3) scheduled routine recipes with the **nightly `/etk:audit-skill` (L1, read-only)** flagship; (4) a governance handoff to the pending unattended-runs work.
- One pointer line each from `autonomy-ladder.md`, `recipes.md`, and `auto-research/SKILL.md` → the new file. Cite-don't-duplicate: the new file restates **zero** rung definitions, rails, or cadence numbers.

### Fixed

- **Doc-honesty correction** in `unattended-mode.md` and `auto-research/SKILL.md`: both claimed `CronCreate durable:true` persists "across sessions" via "the `/schedule` path". The live `CronCreate` schema is unambiguous — `durable` is a **no-op**, all jobs are session-only, and recurring jobs auto-expire after 7 days. Persistence comes from `/schedule` **cloud routines** (`RemoteTrigger`), a distinct substrate. Split the two flavors correctly so the sibling docs stop contradicting the new one.

## [2.12.0] - 2026-07-17 — four new router routes (ship · triage · compliance · audit-skill) + two tiebreaks

`/etk:auto-research` classified goals into 10 categories across 8 target skills. Four capabilities it should already have reached were unroutable: you could say *"ship it"* or *"is this HIPAA compliant?"* and the router had nowhere to send you. All four targets already carried the trigger vocabulary — no new keywords were authored, only wiring.

### Added

- **`ship` → `/prepare-pr`** (*"ship it"*, *"ready for review"*, *"open a PR"*). The highest-value addition and **the only write-route**: it commits, pushes, and opens the MR/PR. It **gates itself** — `prepare-pr/SKILL.md:17` requires human approval of the drafted body before creating anything — so the router must **not** pass `--no-confirm` through. The router's job is to reach the skill, not to defeat its safety.
- **`triage` → `/investigate-sentry`** (*"sentry issue"*, *"sentry triage"*). Writes an assessment doc; proposes a fix rather than applying one.
- **`compliance` → `/hipaa-compliance-checker`** (*"is this compliant?"*, *"PHI"*, *"BAA"*). Analysis-only.
- **`audit-skill` → `/audit-skill`** (*"skill quality"*, *"prune skill"*, *"sediment"*). The safest possible route — the skill declares `disallowed-tools: Edit/Write/NotebookEdit`, so it is structurally incapable of editing what it audits.
- **Four disambiguation rules**, because the table is applied top-down and three of the four new routes are shadowed by an earlier row on a bare keyword match:
  - **`ship` vs `review`** — the widest collision: `review` sits 6 rows earlier and owns "PR / pull request / review", substrings of nearly every `ship` signal. Does the MR/PR already exist? No → `ship`; yes → `review`.
  - **`triage` vs `fix`/`diagnose`** — `fix` is the **first row** and owns "error", which sits inside `triage`'s own "production error". **The Sentry ID is the tiebreak, not the verb** — present → `triage`, overriding both.
  - **`compliance` vs `verify`** — `verify` owns "check" and sits earlier. A HIPAA/PHI/BAA term present → `compliance`.
  - **`audit-skill` vs `improve-skill`** — both target a `SKILL.md`. *Judging* quality → `audit-skill` (read-only); *changing* the skill → `improve-skill` (mutates, 5-iter budget, human gate).
- Parameter-extraction sections for all four routes in `references/routing-rules.md`, plus disambiguation rules 10–12.

### Fixed

- **The routing map had leaked back into two more places** — the exact drift root `CLAUDE.md:381` names *this skill* as the cautionary example for ("auto-research once encoded its routing map in three places"). The 2.8.3 pass collapsed three encodings inside the skill body but left two outside it: the **frontmatter `description`** and the **command wrapper's `description`** both enumerated all 8 targets, and both went stale the moment a route was added. Neither drove discovery (the `Triggers on:` clause does that) and a model-invoked description is permanent per-turn context rent — so both are now generic ("routes it to the right etk/ctk skill"). The Intent Classification table is the only place the *routing map* exists.
- **A hardcoded route count** — Phase 1 step 2 said *"Classify into one of **10** intent categories"*, which this change would have silently falsified. Replaced with a pointer to the table; the count is no longer restated anywhere.

### Notes

- **Adding a route touches three tables, not one.** The routing *map* (category → target) is single-sourced in the Intent Classification table, but Phase 4 (heartbeat) and Phase 5 (report sections) are keyed **by target** and needed rows for all four new routes — they had silently gone stale, still listing exactly the pre-PR 8. Both now carry an explicit **fallback line** ("any route not listed: single-pass / delegate to the skill's own format") so the next route added is a one-place edit again.
- **Route count is now 14 categories → 12 distinct targets** (some categories share a target: `fix`/`diagnose` → `/fix-bug`, `optimize`/`improve-skill` → `/experiment`).
- **`zoom-out` was deliberately NOT routed.** *"What's the architecture here?"* maps to it perfectly, but it is the only skill in the corpus declaring `disable-model-invocation: true`, justified in-file and explicitly honored by `fix-bug/SKILL.md:59` ("surface the suggestion, don't auto-fire"). Routing to it would reverse a decision documented in two places.
- **No routes from atk (25 commands), dtk, or ftk.** Their commands are *knowledge libraries*, not processes — "build a RAG pipeline" should route to `/develop`, which then loads `atk:rag-retrieval` as context. A router dispatching to a reference doc is a category error, not a missing feature.

## [2.11.0] - 2026-07-17 — real worktree isolation for parallel agents; stop claiming a mitigation we didn't ship

`/etk:start-parallel` runs several agents concurrently against **one shared working tree**, with `.squad/locks/` as the only thing between two agents and a corrupted file — and those locks are advisory: nothing enforces them, so an agent that never checks simply overwrites. Meanwhile the failure-modes table *claimed* worktree isolation we did not implement. This makes the isolation real and the claim honest.

### Added

- **A worktree per agent in `/etk:start-parallel`** (new Step 2). Each terminal gets its own checkout and branch via `git worktree add`, so collision is structurally impossible rather than merely discouraged; `.squad/` locks drop to belt-and-braces. Coordination state (`locks/`, `comms/`) stays shared via `SQUAD_DIR` — only the *code* is isolated. ctk's `WorktreeCreate` hook fires on each, seeding per-agent continuity.

  > **Correction (2026-07-30, #75).** The last sentence is false twice over. `git worktree add` run
  > in a shell never fires CC's `WorktreeCreate` event at all — that event fires only for
  > `--worktree`, `isolation: "worktree"`, background sessions, and the `EnterWorktree` tool. And
  > ctk's hook was itself broken and was removed in ctk 2.11.0 (#78/#79). Each agent *does* get its
  > own continuity state, but because it is a separate session in a separate directory, not because
  > of any hook. Corrected in place; history is annotated, not rewritten.
- **Portable teardown**, verified on **git 2.15**: `rm -rf` + `git worktree prune` + `git branch -d`. `git worktree remove` requires **git ≥ 2.17** and is documented as the newer-git equivalent, not the only path — it does not exist on the git shipped with some LTS distros and Xcode CLI tools. Order is called out too: `git branch -d` refuses while the branch is still registered to a worktree, so prune first.

### Fixed

- **`loop-failure-modes.md` claimed a mitigation that did not exist.** Mode 9 (Parallel Collision) listed `` `Workflow` `isolation: 'worktree'` `` as active, strength **"structural + worktree"** — but `grep -rn "git worktree add"` returned **0 hits** and no code configured `isolation`. A guardrail table that overstates coverage is worse than no table: it is exactly what a pre-flight check consults before letting a loop run unwatched. Now claims **structural** (every etk agent excludes `Agent`/`Task`, so a routed skill cannot spawn colliding children at all — we buy collision-safety by *forbidding* fan-out, not by isolating it), plus worktree specifically in `start-parallel`. `Workflow` `isolation: 'worktree'` is noted as the native lever *if* we ever ship `agent()` fan-out; we ship none today.
- **`start-parallel.md` shipped bash that cannot execute.** The lock dashboard's `for lock in .squad/locks/*.lock 2>/dev/null; do` is a syntax error (a redirect is not valid in a `for` list) — proof the block had never been run. Fixed; the `[ -f ]` guard already handled the no-matches case. All 13 bash blocks in the file now pass `bash -n`.
- **`commands/develop.md` pointed at a path that does not exist** (`.claude/skills/development-pipeline/SKILL.md`) and listed **pre-Hypothesize phase numbering** (Plan as Phase 2, Verify as Phase 4) against a skill that has had 6 phases since Hypothesize was added. Both would misdirect anyone running `/etk:develop`. Now names the skill (matching sibling commands) and lists all 6 phases.

### Notes

- Isolation was **verified, not asserted**: a probe worktree was created, written to, and confirmed not to leak into the main tree, then torn down with zero residue — on this machine's actual git 2.15.
- Reading the doc would not have caught the teardown bug. This is the `loop-failure-modes` pre-flight discipline applied to itself: *"if you haven't run the task node-by-node by hand once, you haven't found the failure points."*

## [2.10.0] - 2026-07-10 — adopt Anthropic's review-skill patterns into the review process

Capability adoption from Anthropic's bundled `code-review` / `simplify` / `security-review` / `verify` skills (extracted from the Claude Code binary and compared in `docs/reviews/2026-07-10_anthropic-review-skills-vs-etk.md`). Sharpens `review-mr` and disambiguates `verify` — **capability, not substrate** (the built-ins are cited, never rebuilt). Documentation/skill-definition only — no runtime hook behavior changed, no `dist` rebuild.

### Added

- **Finder-angle taxonomy** (`code-review-playbook/references/finder-angles.md`, new): single-sourced correctness angles **A–E** (line-scan, removed-behavior auditor, cross-file tracer, language pitfalls, **wrapper/proxy correctness**), cleanup angles (Reuse / Simplification / Efficiency / Altitude), and a **Conventions (CLAUDE.md)** angle (quote the exact rule + line, no style vibes). Wired into the always-launched Code Quality agent and referenced from `review-mr` Phase 5 so every agent hunts with the relevant lenses.
- **Security-finding precedents** in `false-positive-filtering.md`: a curated validity gate (framework-safe XSS, client-side authz, trusted env/CLI inputs, path-only SSRF, DOS out of scope, memory-safety in memory-safe languages, test/docs-only) so the Security agent raises only concrete, exploitable findings — complements (does not weaken) the existing "security is never downgraded" exemptions.

### Changed

- **`review-mr` positioning**: added a **local pre-commit layer** note positioning CC's built-in **`/code-review`** (working-tree diff pass, `--fix`/`--comment`) and **`/simplify`** (auto-applied cleanup) as the local layer that precedes an MR-level `review-mr` — alongside the existing `/ultrareview` + `/security-review` cross-references. Cite-don't-duplicate; `review-mr` keeps the policy/grading/dual-VCS-posting layer the built-ins lack.
- **`verify` disambiguation**: `/etk:verify` (static checks — tests / lint / typecheck evidence) vs the built-in `/verify` (runtime observation — runs the app, drives the surface) are now explicitly positioned as **complementary** (same name, opposite method), resolving the collision. The runtime-observation capability is deliberately **not** rebuilt.

## [2.9.0] - 2026-07-09 — new `/etk:prepare-pr` skill (VCS-agnostic) + pipeline wiring (cross-fork adoption)

Cross-fork adoption from the internal toolkit fork. Adds a standardized MR/PR authoring skill and wires it into the pipelines. Adopted **VCS-agnostic** (GitHub `gh` + GitLab `glab`), unlike the fork's GitLab-only version. Documentation/skill-definition only — no runtime hook behavior changed.

### Added

- **`/etk:prepare-pr`** — authors a standardized, structured MR/PR description (**Background** · **High-Level Design** with an API/Infra/Schema/UI/Data change table + mermaid sequence · **Pitfalls & Regressions**) from the branch diff, commit log, and linked ticket; drafts the body **to a file** (output-budgeting rule), runs a HIPAA/PHI redaction pass, gates on human approval, then opens the MR/PR on the detected host (`gh pr create` / `glab mr create`, mirroring review-mr's Phase-0 host switch) and **hands off** (never auto-runs or merges) to `/etk:review-mr` → `/etk:post-mr-comments`. Skill-only (no command wrapper), consistent with the review-mr/post-mr-comments family. Ships `SKILL.md` + 3 references (`description-template`, `section-authoring`, `create-pr-recipe`). Carries none of `/fix-bug`'s bug-only assumptions.

### Changed

- **`/develop`** (command + development-pipeline SKILL Phase 5) — now offers to open the MR via `/etk:prepare-pr` (reusing the Phase-4 verify result), replacing the imprecise "create MR with `/review-mr`" (review-mr reviews an *existing* MR; it never created one).
- **`/fix-bug`** (command Phase 5) — delegates MR authoring + creation to `/etk:prepare-pr` instead of a hardcoded Summary/Changes/Test-Plan heredoc; bug MRs now carry the standard Background / High-Level-Design / Pitfalls description.
- **review-mr Phase 1b** — grades the description against the standardized three-section contract (Background / High-Level Design / Pitfalls) instead of the old ad-hoc checklist, and no longer penalizes a body for lacking a prose "testing approach" section (testing is gated by `/etk:verify` upstream).

### Fixed

- De-fingerprinted `commands/fix-bug.md`: replaced the company Jira project key (`NAPP-###` → `PROJ-###`), the bug label/branch convention (`fixie/…` → `fix/…`), and the hardcoded integration branch (`dev` → the repo's integration branch / resolved target) with neutral placeholders — keeping the command domain-agnostic.

## [2.8.3] - 2026-07-02 — cross-fork adoption: `/etk:audit-skill` + skill-hygiene governance + auto-research single-sourcing + reference-repair sweep

> Ports the company work-copy's etk 2.8.0 + 2.8.1 work into Claude Forge. Because the two forks diverged (Claude Forge already carried the fork's older 2.7.0 auto-research audit as its own 2.8.0, plus 2.7.3–2.7.6 recipe/triple-ceiling/unattended work the fork lacks), each change was re-verified against Claude Forge's **current** files and **merged on top of** them rather than overwritten — via a 10-agent read-only cross-fork diff. Domain-agnostic guardrail held: for the shared `coding-standards` / `testing-strategy-builder` skills only `SKILL.md` was touched; the fork's `member`/`coach`/wellness-fingerprinted satellite files were **not** synced (Claude Forge's neutral satellites stand). Skill-definition + docs only — no runtime hook behavior changed, no `dist/` rebuild.

### Added

- **`/etk:audit-skill`** — new skill + command. Audits any `SKILL.md` against the repo's Skill Authoring Rules and emits *candidate flags* for human review (CSO compliance · >150-line progressive-disclosure review · no-op/sediment/duplication · completion criteria). Read-only by design (`disallowed-tools: Edit/Write/NotebookEdit`) — never edits or deletes; points back to root `CLAUDE.md` as the single source of truth rather than restating the rules. Brings etk to **25 skills / 20 commands**.
- **Skill-hygiene governance (root `CLAUDE.md`)** — folded in three net-new authoring rules (a context-load/"context-rent" rationale on CSO; a no-op/sediment pruning discipline **with** a repetition-as-steering carve-out; checkable-and-exhaustive completion-criterion guidance) + a soft >150-line progressive-disclosure review flag, and added the recurring `/etk:audit-skill` gate to the Release Checklist. Adapted from Matt Pocock's `writing-great-skills` (mattpocock/skills, MIT). Fixed a typo carried in the source ("every modified *model*" → "every modified *file*").

### Changed

- **auto-research routing single-sourcing** — collapsed the routing map from three overlapping authoritative encodings (the When-to-Use table, the ASCII Routing Decision Tree, the Intent Classification table) to **one**: the Intent Classification table is now authoritative and the other two are explicit derivative pointers, so adding a route is a one-place edit. Merged against Claude Forge's diverged copy — all Claude Forge-only sections (Stop-Conditions, Recipe Presets, Unattended/Propose-Only Mode, the triple ceiling / `--tokens`, the `Connected MCP sources` note, the autonomy-ladder pointer) preserved verbatim. Added an Advanced-Modes maturity note **adapted** to include Claude Forge's live `--unattended` mode (which the fork lacks).

### Fixed

> A reference-repair sweep surfaced by the `/etk:audit-skill` audit — seven skills carried pointers that resolved to nothing, orphaned satellites nothing pointed to, or a self-contradictory default. Each defect was re-confirmed present in Claude Forge's current copy before fixing.

- **security-checklist**: repointed 18 dead `references/` pointers to the real, previously-orphaned `checklists/owasp-top-10-checklist.md`; dropped the compliance pointer with no target (the inline GDPR/SOC2 checklist stands); corrected the false "963 → 245 lines" footer.
- **testing-strategy-builder**: repointed 12 dead `references/` pointers (incl. a phantom `framework-specific/` dir and `../../instructions/test-selectors.md`) to the real `references/code-examples.md`; removed pointers with no target; corrected the false "485 → 290 lines" footer. (This also removed a stray `platform patterns` fingerprint line.)
- **quality-gates**: wired the orphaned `templates/` worksheets (gate-check, complexity-assessment, requirements-checklist) into the Templates section; removed two dangling pointers to a non-existent `breakdown-template.md`.
- **architecture-decision-record**: wired the orphaned `checklists/adr-review-checklist.md` into a new "Reviewing an ADR" section.
- **experiment**: aligned the `max_iterations` default — SKILL.md/playground said 10 while `config-schema.md`/`safety-guardrails.md` said 20 (now 20 everywhere, incl. `playground.html`).
- **coding-standards**: made the Quick Reference the single source for the numeric limits — collapsed the redundant "Standards by Check Type" re-listing and pointed the per-language quick-checks at it.
- **evidence-verification**: made `references/quality-standards.md` the single source for tier thresholds; SKILL.md now summarizes and defers instead of restating the numbers (which had already drifted: `>70%` vs `>=70%`).

## [2.8.2] - 2026-06-27 — loop-engineering adoption: failure-mode checklist + autonomy ladder

> Adopts the three genuinely net-new ideas from `cobusgreyling/loop-engineering` (MIT) as cite-don't-duplicate reference docs that index machinery this repo already ships. A 24-agent adversarial research pass found ~11 of 14 loop-engineering concepts already covered (often more strictly — review-mr's checker auto-downgrades unverified findings; the `--tokens` ceiling hard-stops mid-run); its three npm CLIs were declined as domain-coupled dev substrate. Skill-content only — no hook/`dist` change.

### Added

- **Loop failure-mode checklist** (`agent-loops/references/loop-failure-modes.md`) — the 10 named loop failure modes (Infinite Fix Loop, Verifier Theater, Token Burn, Over-Reach, Escalation Failure, …) as a pre-flight checklist, each cross-linked to the guardrail etk/ctk already enforces against it (experiment stuck-detection + readonly allowlists, the unattended hard token cutoff + blocker-stop, review-mr's evidence gate + checker, ctk security-blocker). Wired into the `agent-loops` SKILL.
- **Autonomy ladder** (`auto-research/references/autonomy-ladder.md`) — names the L1 (report-only) → L2 (propose-don't-apply) → L3 (confirmed write-loop) rungs that already ship scattered across `unattended-mode`/`experiment`/`self-improvement`, with a route→rung map and evidence-based promotion gates. Wired into the `auto-research` SKILL Reference Files.
- **`pr-review-watch` recipe** + an **operational-profile table** (cadence / start-rung / token-cost) for every preset in `auto-research/references/recipes.md`. `pr-review-watch` rides `/review-mr` + `/loop` to babysit open PRs. Notes that `error-sweep` already covers loop-engineering's Issue-Triage / CI-Sweeper intent, and that its Changelog-Drafter / Post-Merge-Cleanup / Dependency-Sweeper patterns are skill gaps (no backing skill), not recipe gaps.

## [2.8.1] - 2026-06-26 — atlassian-integration: MCP authentication note

Adds an MCP-auth note to the `atlassian-integration` skill (CC alignment v2.1.193): authenticate the Atlassian MCP server with `claude mcp login atlassian` (CC v2.1.186), the startup notice when a server needs auth, and automatic reconnect on transient 401/403 (CC v2.1.191/193). Skill-content only; no hook/dist change.


## [2.8.0] - 2026-06-25 — auto-research: real `research` route + orchestration-contract hardening

> Ports the company work-copy's auto-research process audit (P0 + P1) into Claude Forge, **merged on top of** our existing recipe / triple-ceiling / unattended-mode work (2.7.3–2.7.6) rather than overwriting it. Skill-definition only — no runtime hook behavior changed, no `dist/` rebuild.

### Added

- **`research` route (P0)** — promoted the decision tree's dangling "Generic research" leaf to a first-class `research` intent that hands off to `/ctk:web-research` (escalating to the `deep-research` harness for multi-source, adversarially-verified reports). Adds an intent-table row + signal words, when-to-use + quick-start examples, a `routing-rules.md` route section + TOC entry + disambiguation rules 8/9, 4 `intent-benchmark.json` entries, and heartbeat / Result / budget / Related-Skills coverage. Reconciled "8 intent categories" → 10.
- **`--resume` flag** — resume an interrupted run from the last reported state.
- **Model-economics guardrail** — Safety & Budget Enforcement notes auto-research is the highest-fan-out entry point and must not spawn children that undercut the repo's model-economics guidance. Adapted to Claude Forge's advisory "Model economics for subagent dispatch"; the company's *enforceable* governance layer (`enforceAvailableModels` / Fable soft-deny) is not yet in this repo (separate adoption).
- **Interrupt & clean-state contract** — auto-research performs no rollback of its own; relies on the target skill's clean-exit guarantee, warning for routes (`/develop`, `/brainstorming`) that lack one.

### Changed

- **Fan-out cost front-loaded (P1)** — the Phase-2 plan format and Phase-3 confirm box gained a `Fan-out:` line so a multi-agent dispatch (e.g. `design`→~11 agents) is approved deliberately, not blind.
- **Canonical multi-agent dispatch phrasing (P1)** — Phase-4 step 1 now says "dispatch all agents in a single response by emitting multiple Agent tool calls in the same message" for fan-out routes (prevents serialization).
- **Fail-loud blocker surfacing (P1)** — Phase-4 step 4 defines what counts as a blocker and emits a canonical `STATUS:` line alongside the human-readable `Result:` enum (now includes `RESEARCH_COMPLETE`).
- **`--no-confirm` scoped (P1)** — honored only for read-only/single-pass routes (`verify`, `review`, `research`, `--dry-run`, `--replay`); ignored for write routes.

### Preserved (Claude Forge-specific, absent from the company copy)

- Triple ceiling (iterations / minutes / **tokens**), recipe presets, and unattended / propose-only mode were kept intact — the audit deltas were merged on top, not overwritten.

## [2.7.8] - 2026-06-25 — rebrand to Claude Forge

Suite renamed `claude-dev-kit` → **Claude Forge**. Updated repository/homepage URLs, the `continuity-recommendation` hook's install hint (`/plugin install ctk@claude-forge`), and install commands; dist rebuilt. Re-add the marketplace and reinstall as `etk@claude-forge`.


## [2.7.7] - 2026-06-24 — genericize company-specific domain references

Part of a monorepo-wide pass removing company-specific domain references and genericizing example data across every plugin. Skill-prose only (no hook/dist rebuild).

### Changed

- **Genericized engineering skill examples** — removed company member/coach references and company repo paths from `hipaa-compliance-checker` (checklist + templates), `investigate-sentry` (PHI examples), `fix-bug`, `review-mr`, `post-mr-comments`, `develop`, and `auto-research`.

## [2.7.6] - 2026-06-22 — auto-research: unattended / propose-only watcher mode

Phase 2 (first PR) of adopting OrchestKit's loop capabilities in our idiom (capability, not substrate — see `docs/plans/2026-06-21_adopt-loop-capabilities-roadmap.md`, roadmap item R4). Skill-prose only (no hook/dist rebuild). Adopts ork's `ci-sentinel` value — a background watcher that observes and reports — without ork's substrate (no daemon, no server, no coordination DB).

### Added

- **Unattended / propose-only mode — `/auto-research --unattended <goal>`.** Runs the loop as a background watcher that self-schedules on CC-native primitives (`ScheduleWakeup` session-bound, default; `Cron` / `/schedule` persistent), re-checks state freshly each wake, and reports to a findings ledger. Governed by one safety invariant — **propose-don't-apply**: it never mutates source, commits, or pushes; its only write is the ledger. Write-routes (`/cover`, `/experiment`, `/fix-bug`, `/develop`) are degraded to propose-only (change lands in the ledger as a diff with an `apply with:` line). New `references/unattended-mode.md` with the four hard rails, cadence guidance, ledger format, and termination conditions.
- **`--ledger <path>`** — findings-ledger path (default `docs/artifacts/unattended/<goal-slug>.md`, gitignored so propose-only output stays local).
- **`--max-wakeups N`** (default 24) and **`--deadline <ISO-date>`** — bounded-lifetime caps for an unattended run; `--deadline` is kept distinct from the stop-condition selector `--until` to avoid overloading one flag with two value grammars. A loop that can't describe how it ends doesn't run unattended.

### Changed

- **Token ceiling hardens in unattended mode.** The `--tokens` axis of the triple ceiling becomes a **hard mid-run cutoff** (not just a between-iteration check) when `--unattended` is set — the cost brake for running unwatched. Realizes the forward-reference left in 2.7.5 (`SKILL.md` Budget Passing) that this was "Phase 2 of the loop-capability roadmap."
- **Confirmation model under `--unattended`** moves from per-change to once-at-setup: the invocation is the confirmation and implies `--no-confirm` for the iterations — but never permission to apply.

## [2.7.5] - 2026-06-21 — auto-research: recipes, token ceiling, composable stop-conditions

Phase 1 of adopting OrchestKit's loop capabilities in our idiom (capability, not substrate — see `docs/plans/2026-06-21_adopt-loop-capabilities-roadmap.md`). Turns `/auto-research` into the hub for the loop-quality features, all skill-prose (no hook/dist rebuild).

### Added

- **Recipe presets — `/auto-research --recipe <name>`.** Named goal+stop-condition templates (`coverage-90`, `perf-p95-200ms`, `error-sweep`, `docs-drift`, `flake-hunt`) that expand to the right target skill + budget + stop-condition, overridable inline. Adopts ork's loop recipe book through our routing instead of a parallel `/goal` command. New `references/recipes.md` catalog.
- **Token/cost ceiling — `--tokens N`.** The budget is now a **triple ceiling** (iterations / minutes / **tokens**); the loop stops as soon as any one is hit. Adopts ork's budget caps; makes long runs cost-safe.
- **Composable stop-conditions — `--until <goal|streak=N|holdout-wins|budget>`.** First-class, selectable, shown in the plan's `Stop:` line. Includes a global **integrity law**: a stop-condition may only count *fresh* runs, never a stale/cached/skipped prior pass (generalizes the 2.7.4 streak fix).

## [2.7.4] - 2026-06-21 — streak gate hardening: fresh runs only

Hardening of the 2.7.3 streak gate, prompted by researching OrchestKit's parallel work — they shipped the same gate, then hit a race (their #2554) where a stale prior "pass" satisfied the streak with **zero fresh runs**. Our `/cover` had a latent version of that bug via Phase 0 fingerprint caching.

### Fixed

- **`/cover --streak=N` now forces fresh runs.** `--streak` bypasses Phase 0 fingerprint gating for streaked tests — a cached or skipped result (a prior `pass`) can no longer count toward a streak, so a fingerprint-cached test is re-run N times rather than vacuously marked green. Closes a false-green hole where `/cover --streak=3` on an unchanged file ran the test **0 times**.
- **`/verify --streak=N` clarified**: the N runs are N *fresh* executions this pass; no prior or cached result counts toward the streak.

## [2.7.3] - 2026-06-20 — streak gate for verify + cover (flaky-test defense)

Adopted the one genuinely-new pattern from the Forward Future "Loop Library" assessment of OrchestKit (the rest — recipe presets, holdout-promotion, cross-model reviewer — were either redundant with our existing loop engine or deferred; holdout-promotion is being built upstream in ork milestone #161, so we watch-and-adapt).

### Added

- **`/verify --streak=N`** — re-run the test suite N times and report success only if every run passes (typecheck/lint run once, being deterministic). The structured form of "run it again to rule out flakiness"; default `--streak=1` preserves single-pass behavior. See `verify/SKILL.md` Step 2b.
- **`/cover --streak=N`** — a generated test is kept only after it passes N consecutive runs; a test that can't hold the streak is flagged flaky and re-enters the heal loop rather than being counted as green. Composes with `--target` (new tests must hold the streak before their coverage gain counts). See `cover/SKILL.md` Phase 5.

## [2.7.2] - 2026-06-19 — security: review-mr injection defense; trust-boundary notes; sentry scrub

Skills-security audit hardening (`docs/reviews/2026-06-19_skills-security-audit.md`).

### Security

- **`review-mr`**: the MR diff/title/description are now framed as untrusted, attacker-controlled input in the shared agent Scope block (phase 5), with an injection / finding-suppression sanity check in synthesis (phase 6) — a malicious PR can no longer silently steer the review.
- **Trust-boundary notes** added to `atlassian-integration` (MCP-fetched Jira/Confluence content is untrusted) and `cmux` (WKWebView page content is untrusted).
- **`investigate-sentry`**: parameterized the hardcoded company org-slug, 1Password vault path, and example issue ID (work→public sanitization residue) — now uses `<your-org>` / `<your-vault>` placeholders.

### Changed

- **`auto-research` now directs research toward connected MCP sources.** When a goal references internal context (a ticket, an internal doc, a prior decision), the orchestrator consults the session's connected MCP servers (Atlassian, Google Drive, …) as first-class sources alongside web search, discovering tool names via ToolSearch. Pairs with `/ctk:web-research`'s internal-plus-web blend; MCP results are treated as untrusted data.

## [2.7.1] - 2026-06-17 — skill namespacing fix, CSO trigger suffixes, cmux skill

### Fixed

- **`tdd-implementer` agent skill preloads namespaced** with the `etk:` prefix (`coding-standards`, `testing-strategy-builder`, `evidence-verification`), matching the sibling `quality-reviewer` agent and the monorepo namespacing convention. CC silently drops unresolvable bare-name preloads, so the agent was starting without its core domain context.

### Changed

- **CSO `Triggers on …` suffixes added** to 6 skill descriptions (`agent-loops`, `architecture-decision-record`, `evidence-verification`, `quality-gates`, `tool-wrapper-patterns`, `hipaa-compliance-checker`) for better skill discoverability.

### Added

- **`cmux` skill** (24th skill) — drives the third-party `manaflow-ai/cmux` native macOS terminal app via its CLI / Unix socket: workspaces, panes, surfaces, WKWebView browser automation, and the markdown viewer. macOS 14+ only; no-ops safely when the cmux socket is absent, so it is inert for everyone else.

## [2.7.0] - 2026-06-14 — first open-source release

Engineering-practices toolkit: ADR, TDD, code review, quality gates, brainstorming, Sentry investigation, and workflow orchestration. 23 skills, 4 agents, 19 commands.

### Highlights

- **`/etk:review-mr` + `/etk:post-mr-comments` support both GitLab MRs and GitHub PRs.** Reviews fan out to domain-aware agents, then post inline-anchored comments via `glab` (`/discussions`) or `gh` (`pulls/{N}/comments`), with an out-of-hunk top-level fallback and anchor verification. See `code-review-playbook` for the per-VCS recipes.
- MIT licensed.

_First public release at 2.7.0; earlier version history was internal and has been omitted._
