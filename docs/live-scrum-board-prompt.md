# Live scrum board: React, separation of concerns, step by step

A generic prompt for any coding agent. It builds a live scrum board for one project, using Azure DevOps board rules.
Fill in the four blanks under "Your project" and give the whole file to the agent.

## Your project

- PROJECT: ____ (folder name; it goes under `C:\Users\veere\source\repos\`)
- REPO: ____ (owner/name on GitHub)
- HOSTING: ____ (GitHub Pages by default)
- LANES: ____ (swim lanes, for example Product, Quality, Platform, Debt, Docs)

## Outcome

A page that shows real data when it opens. Nobody edits a status file by hand.

1. Stories are GitHub issues with the label `story`. Tasks are their sub-issues. The board reads both from the GitHub REST API in the browser each time it opens, then polls.
2. Board view: only stories move. Columns are states: New, Active, Resolved, Closed. Swim lanes are LANES. Each card shows its tasks as a checklist and a progress bar of closed tasks.
3. Taskboard view: the current iteration's tasks, one row per story, columns To do, Doing, Done.
4. Story dashboard: progress for each story, cumulative flow, lead and cycle time, task burndown.
5. Rules, enforced in two places (the page and a GitHub Action):
   - A story cannot be Closed while any task under it is open. The page refuses the move. The Action reopens a story closed too early and comments why.
   - When the first task starts, its story becomes Active. When the last task closes, its story closes.
   - A task closes when the PR that names it (`Closes #N`) merges.
6. A working mockup with sample data is shown to the owner before any production code.

## Facts to check first (vote rule)

Check each against primary sources before you rely on it, and tag it [High | Moderate | Low]. Drop anything with no source.

- Azure Boards: the Kanban board tracks stories; the taskboard tracks tasks in a sprint. learn.microsoft.com/azure/devops/boards/boards/kanban-overview
- Parent progress rolls up from closed children. learn.microsoft.com/azure/devops/boards/backlogs/display-rollup
- State categories: Proposed, In Progress, Resolved, Completed. learn.microsoft.com/azure/devops/boards/work-items/workflow-and-state-categories
- Team automation rules activate a parent when a child is active and close it when all children close. Nothing in Azure DevOps blocks closing a parent with open children; that block is the owner's rule. learn.microsoft.com/azure/devops/boards/backlogs/automate-work-item-state-transitions
- GitHub sub-issues REST endpoint: `GET /repos/{owner}/{repo}/issues/{n}/sub_issues` (it answered on one of the owner's repos on Dec 18). Confirm the docs and the `sub_issues_summary` field.
- GitHub REST allows browser calls (CORS), unauthenticated calls have a low hourly limit per IP, and a 304 answer to a conditional request (ETag) does not count against it. Confirm all three in docs.github.com before you design polling.

## How to work (pstack, dyl-stack)

Write each step's reasoning in a few lines in `RUN.md` before acting on it. Keep it short.

1. **pstack:sharpen.** Restate the outcome in one paragraph and list what is out of scope.
2. **pstack:statechart.** Draw the story states (New, Active, Resolved, Closed) and task states (To do, Doing, Done), with every allowed move and the two automation moves. Refused moves are listed too.
3. **pstack:architect.** The architect seat decides every open question and writes it in `DECISIONS.md`. Do not stop to ask the owner. Decide at least: polling interval and ETag use, what happens at the rate limit, where Doing lives on GitHub (a label is the default), and how iteration is set (a milestone is the default).
4. **pstack:swarm and pstack:arena.** For any decision with two real options, two seats on cheaper models each argue one side from the same evidence pack. The architect picks, in one line.
5. **Mockup.** Build the three views with sample data and the refused-move message. Stop once for the owner's look only if the run started without a mockup sign-off; otherwise carry on.
6. **pstack:tdd.** Narrow tests only, enough to clear the gates: the state machine (every allowed and refused move), the rollup, the GitHub adapter against recorded JSON, and the Action's reopen rule.
7. **Build.** Cheaper models write the code in seats. The main session plans, joins and checks.
8. **Review.** A fresh seat on a cheaper model reads only the diff and `DECISIONS.md` and lists defects. A Sonnet-class seat accepts or rejects.
9. **pstack:how.** A short `HOW.md` explaining how the board stays current.
10. **unslop** on every word the owner reads.

## Separation of concerns (shell over components)

```
src/
  domain/      pure rules: states, allowed moves, rollup, automation. No React, no fetch.
  data/        one adapter interface (listStories, listTasks, moveStory, moveTask) and a GitHub adapter. An Azure DevOps or Jira adapter can be added later without touching domain or ui.
  app/         hooks that join domain and data: useBoard, usePolling, useRules.
  ui/          components only: Board, StoryCard, Taskboard, Dashboard, Charts. They render props and raise events.
  shell/       App.tsx: routing between the three views (#board, #tasks, #dash) and the error banner.
.github/workflows/board-rules.yml   the Action that enforces the rules on issue events.
```

- Imports point one way: shell > ui > app > data and domain. A lint rule or import check fails the build otherwise.
- SOLID and clean code. No function over about 40 lines. No component fetches data.
- Read-only by default. The page needs no token to show the board. Moving cards from the page is optional and uses the visitor's own sign-in; never store a token in the repo or the page.
- Values from GitHub are text, never HTML.

## Token economy

- Cap: 400k billed tokens. Estimate: about 250k (mockup 40k, tests 50k, build 100k, review 40k, fixes 20k).
- Each seat starts at about 50k, so plan seats against the cap before starting any.
- Report tokens and cost after each step in `RUN.md`. Stop and ask the owner before the next step would pass the cap.
- If you cannot start seats on cheaper models, do each seat's work yourself in a fresh pass and write `SEATS: self` in the report.

## Rules that do not bend

- All folders go under `C:\Users\veere\source\repos\PROJECT`. Worktrees go in `.worktrees/<slug>`.
- Conventional Commits, no AI trailers. No rebase, force push, `git merge`, `git reset --hard` or `git clean`. Draft PR; the owner merges.
- Ask before any download outside the project's package manager.
- Never kill processes you did not start. Never change folder permissions.
- No real network calls in tests: record fixtures.

## Done means

- The live page shows the repo's real stories and tasks within one poll of a change on GitHub.
- A story with an open task cannot reach Closed, from the page or from GitHub.
- All gates pass on CI. The PR body has Before, After, How and ends with "Serves:".

## Report back (pstack:teach, i-have-adhd)

One sentence with the result. Then 3 to 5 short bullets with the key fact in bold: the live URL, what was tested, tokens used against the cap, and anything left. One question at the end.
