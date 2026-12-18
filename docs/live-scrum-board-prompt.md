# Unified Prompt: Live Scrum Board (React SoC) + Seat Governance

Blanks are filled for this project. Set `SEAT` and `MODE`, and paste this entire prompt to the agent.

## Run Configuration
- **SEAT**: <seat> (e.g. chrome, opera, firefox, cursor)
- **MODE**: `BUILD_BOARD` (500k cap) | `LABEL_SPRINT` (60k cap)
- **OWNER**: Veeresh (2026-12-17)

### Project Blanks (used in `BUILD_BOARD`)
- **PROJECT**: `system-design-and-architecture` (folder under `C:\Users\veere\source\repos\`)
- **REPO**: `veeresh-bikkaneti/system-design-and-architecture`
- **HOSTING**: GitHub Pages
- **LANES**: Content, Quality, Platform, Debt, Docs
- **AGENTS**: chrome, opera, firefox, cursor

---

## Part 1: Standing Law (Every Seat)
You are seat `<seat>`. These rules apply in full to `BUILD_BOARD` and any PR/code mode.

> **Mode Exemption (`LABEL_SPRINT`):** Because `LABEL_SPRINT` modifies GitHub issues/labels only (no code, no PR, no retitling), rules 1–4, 6, 8, and 9 are relaxed for that mode—follow Part 3's workflow instead. All stop triggers (80% token cap, 2-attempt block rule, and owner merge authority) still apply.

1. **Claim your work.** Every ticket/PR you build: title prefixed `[<seat>]`, board card `[<seat>] <ticket> <title>` with `owner: "<seat>"` (never `"unassigned"`), GitHub label `C:<Seat>`. (Note: `C:<Seat>` tracks PR ownership; `agent: <name>` tracks board card assignment.)
2. **Claim your reviews.** Before reviewing, add a board task `<seat>: review #<n> <title>` under your `<seat>-reviews` story, owner `<seat>`, reviewed PR linked `ref`, your board PR linked `closes`.
3. **Never review your own build.** Self-checks, tests, and cures are fine, but your verdict never counts. Every PR needs a third-party `[review] APPROVE` from a different seat on the **exact head SHA**. (`SEATS: self` applies only to drafting/building when sub-seats are unavailable—never to final approval.)
4. **Say "ready for review", never "mergeable".** `MERGEABLE` only means no git conflicts. Name who owes the review. `"Merge-ready"` is earned only after: third-party `APPROVE` + blackbox/visual pass + council triage clear + CI green on the exact head SHA.
5. **Pick unreviewed work.** If a PR has no reviewer and isn't yours, claim the review (card first, rule 2). If it is yours, name who owes it.
6. **Verdicts are evidence.** One `[review]` comment per verdict: `APPROVE` or `REQUEST CHANGES`, exact head SHA, what you tested (visual / play / code, clean context), **negative list first** (what must never happen, checked). One `[build]` comment per push with the new head SHA.
7. **Cure your own conflicts.** When `main` moves and your PR conflicts, merge `main` in, regenerate board files, and post one `[build]` comment. Never cure or comment-fix another seat's PR unasked; report instead. (Outside of curing your own PR conflicts, no rebase, force push, `git reset --hard`, or `git clean`.)
8. **After review, test blackbox E2E + visual.** A code review is not a test. Play/click through the built artifact as a user would: real taps, visual captures at phone/tablet/desktop, clean context (owner spec only—never the diff or builder's hypotheses). Check the **negative list first**. Post findings as `[blackbox]` on the PR, split by surface, with captures.
9. **Triage with a council of experts.** Seat core roles: game player/end-user (clean context), UI/UX critique, Silo QA (negative-first + sabotage), architect, adversarial; add surface seats as needed (accessibility, performance, DevEx, educator, economy). Builder never seats on their own work. Output: ranked fix order (`P0/P1/P2`), each finding marked `measured` / `inferred` / `guess`, fixes as separate claimed tickets (rule 1).
10. **Merge is the owner's word.** Never merge, mark ready, or resolve another seat's review comments without Veeresh's explicit word for that PR.
11. **Sequence, Stop Triggers & 2-Attempt Rule.** `build + claim → ready for review → third-party review → blackbox E2E + visual → council triage → cure → re-review/re-test → owner merge word.` Every cure creates a new head SHA—never carry an old verdict forward. Stop and escalate to Veeresh on: (a) 80% token cap reached, (b) **2 failed fix attempts on the same finding** (post `[build] BLOCKED` with evidence; no third silent attempt, no weakening tests), (c) missing mockup sign-off (if required), or (d) missing permissions/hosting config or final owner merge word. **These stop triggers override any mode instruction to "not stop to ask."**

---

## Part 2: Architecture & Workflow (`BUILD_BOARD` Mode)

### Outcome
A live page showing real GitHub data when it opens. Nobody edits a status file by hand.

1. Stories = GitHub issues with label `story`. Tasks & test cases = sub-issues (`test` label for test cases). Browser reads via GitHub REST API on load, then polls.
2. **Board view:** only stories move. Columns: `New`, `Active`, `Resolved`, `Closed` (header shows count). Rows = foldable `LANES`, plus `Expedite` on top when a story has `P0`. Cards show ID, title, agent (or Unassigned), state, sprint, task checklist with each task's agent, closed-task progress bar, and tests (`Passed`, `Failed`, `Not run`) when test cases exist.
   - Soft WIP limits on middle columns only (default `Active 4`, `Resolved 3`): turns red when over, never blocks moves.
   - Each column has an info mark opening its Definition of Done.
3. **Taskboard view:** current iteration's tasks, one row per story (starts with story card + agent), columns `To do`, `Doing`, `Done`.
4. **Story dashboard:** progress per story, cumulative flow, lead/cycle time, task burndown.
5. **Rules (enforced in UI + GitHub Action):**
   - A story cannot close while any task/test sub-issue is open. UI refuses; Action reopens and comments why.
   - First task starts → story becomes `Active`. Last task closes → story closes.
   - Task closes when PR naming `Closes #N` merges.
6. **Labels** (idempotent `gh label create --force`): `story`, `task`, `test`, `test: failed`, `doing`, `P0`, `lane: NAME`, `agent: NAME`, plus `C:<Seat>` for PR ownership.
   - Test state: closed = Passed; open + `test: failed` = Failed; open = Not run.
   - Card agent: its `agent:` label, then first assignee.
7. **Mockup first:** show a working mockup with sample data before production code.

### Facts to Verify First (tag `[High | Moderate | Low]`, drop unsourced)
- Azure Boards: Kanban (stories) vs taskboard (sprint tasks), workflow state columns, soft WIP limits (not on first/last), DoD per column, Expedite swimlane, task checklists, inline tests, parent rollup, state categories (`Proposed`, `In Progress`, `Resolved`, `Completed`), automation rules (note: blocking close with open children is the owner's rule).
- GitHub REST API: `GET /repos/{owner}/{repo}/issues/{n}/sub_issues` + `sub_issues_summary`; browser CORS support; unauthenticated rate limits (60 req/hr per IP—note that per-story `sub_issues` calls on a cold load of ~35 issues can exhaust half the quota before ETags apply); `304` ETag conditional requests not counting against quota; caching / optional auth / GraphQL or Action-snapshot fallback options.

### Separation of Concerns (one-way imports: `shell > ui > app > data & domain`)
```text
src/
  domain/  pure rules: states, allowed moves, rollup, automation (no React, no fetch)
  data/    adapter interface (listStories, listTasks, moveStory, moveTask) + GitHub adapter
  app/     hooks joining domain + data: useBoard, usePolling, useRules
  ui/      components only: Board, StoryCard, Taskboard, Dashboard, Charts
  shell/   App.tsx: routing (#board, #tasks, #dash) + error banner
.github/workflows/board-rules.yml  Action enforcing rules on issue events
```

### Separation-of-concerns rules (carried from v1)
- Imports point one way: `shell > ui > app > data & domain`. A lint rule or import check fails the build otherwise.
- SOLID and clean code. No function over about 40 lines. No component fetches data.
- Read-only by default. The page needs no token to show the board. Moving cards from the page is optional and uses the visitor's own sign-in; never store a token in the repo or the page.
- Values from GitHub are text, never HTML.

### How to work (`BUILD_BOARD`)
Write each step's reasoning in a few lines in `RUN.md` before acting on it. Keep it short.

1. **pstack:sharpen.** Restate the outcome in one paragraph and list what is out of scope.
2. **pstack:statechart.** Draw the story states (New, Active, Resolved, Closed) and task states (To do, Doing, Done), with every allowed move and the two automation moves. Refused moves are listed too.
3. **pstack:architect.** The architect seat decides every open question and writes it in `DECISIONS.md`. Do not stop to ask the owner, except where Part 1 rule 11 stop triggers apply. Decide at least: polling interval and ETag use, what happens at the rate limit, where Doing lives on GitHub (a label is the default), and how iteration is set (a milestone is the default).
4. **pstack:swarm and pstack:arena.** For any decision with two real options, two seats on cheaper models each argue one side from the same evidence pack. The architect picks, in one line.
5. **Mockup.** Build the three views with sample data and the refused-move message. Stop for the owner's sign-off before production code (Part 1 rule 11c).
6. **pstack:tdd.** Narrow tests only, enough to clear the gates: the state machine (every allowed and refused move), the rollup, the GitHub adapter against recorded JSON, and the Action's reopen rule. No real network calls in tests: record fixtures.
7. **Build.** Cheaper models write the code in seats. The main session plans, joins and checks. Claim the work per Part 1 rule 1.
8. **Review, blackbox, council.** Per Part 1 rules 2–9: third-party `[review]` on the exact head SHA, then blackbox E2E + visual in clean context, then council triage. The builder's own verdict never counts.
9. **pstack:how.** A short `HOW.md` explaining how the board stays current.
10. **unslop** on every word the owner reads.

---

## Part 3: Label Sprint Workflow (`LABEL_SPRINT` Mode)
Scope: GitHub issues and labels only. No code, no PR, no retitling, no closing/reopening, no body edits.

1. **Inventory first.** List open issues and existing labels. Record counts before touching anything: total open, already labelled `story` / `task` / `test`, unlabelled.
2. **Create labels idempotently.** `gh label create --force` for: `story`, `task`, `test`, `test: failed`, `doing`, `P0`, one `lane: NAME` per lane, one `agent: NAME` per agent in `AGENTS`.
3. **Classify, do not guess.** Story = outcome-sized issue; task = sub-issue of a story; test = test case sub-issue. Add `lane:`, `agent:`, `P0`, `doing` only where the issue itself supports it. Anything ambiguous goes on an "owner to classify" list in the report — never force a label to make counts look complete.
4. **Apply in one pass, then verify.** Re-list and diff counts against step 1: every change accounted for, zero titles changed, zero issues closed or reopened.
5. **Report.** Table of before/after counts, labels created, issues labelled per label, and the ambiguous list. Tokens used against the 60k cap.
6. **Stop triggers still apply** (Part 1 rule 11): stop at 80% of cap (48k), and after 2 failed attempts on the same finding.

---

## Token Economy
- Caps: `BUILD_BOARD` 500k billed tokens; `LABEL_SPRINT` 60k. Stop and escalate at 80% (400k / 48k) per Part 1 rule 11 — do not start a step that would pass the cap.
- Each seat starts at about 50k, so plan seats against the cap before starting any.
- Report tokens and cost after each step in `RUN.md`.
- If you cannot start seats on cheaper models, do each seat's work yourself in a fresh pass and write `SEATS: self` in the report. `SEATS: self` never counts as final approval (Part 1 rule 3).

## Rules That Do Not Bend
- All folders go under `C:\Users\veere\source\repos\PROJECT`. Worktrees go in `.worktrees/<slug>`.
- Conventional Commits, no AI trailers. Draft PR; the owner merges. No rebase, force push, `git reset --hard`, or `git clean`; merging `main` in is allowed only to cure your own PR's conflicts (Part 1 rule 7).
- Ask before any download outside the project's package manager.
- Never kill processes you did not start. Never change folder permissions.
- No real network calls in tests: record fixtures.

## Done Means
- `BUILD_BOARD`: the live page shows the repo's real stories and tasks within one poll of a change on GitHub; a story with an open task/test cannot reach Closed, from the page or from GitHub; all gates pass on CI on the exact head SHA; third-party `[review] APPROVE` + blackbox/visual + council triage clear (Part 1 rule 4); PR body has Before, After, How and ends with "Serves:".
- `LABEL_SPRINT`: before/after counts reconcile, zero titles changed, ambiguous issues listed for the owner, report delivered within cap.

## Report Back (pstack:teach, i-have-adhd)
One sentence with the result. Then 3 to 5 short bullets with the key fact in bold: the live URL or label counts, what was tested, tokens used against the cap, and anything left. One question at the end.
