# Next-agent handoff (2026-12-20)

Verify before acting: `git rev-parse origin/main`, `gh pr list --state open`, `gh issue list --state open`. If this file disagrees, the remote wins.

## Prompt

Follow `AGENTS.md`. Do not merge a branch that fails a required gate or that this file lists under "kept off main". T1 paths (`worker/`, `src/store/session.ts`, `src/lib/gist-sync.ts`, `src/components/AuthBar.tsx`) still need a full council and the advisor before new code. The owner (2026-12-20) told the agent to land open work on main when regulation passes and the chatbot still answers. That was the merge word for the integration PR only.

## On the integration branch

Branch `integrate/land-open-work` stacks the open content, docs, dependency-floor, Ben-guard, and how-to-route work onto `ca0be80`. Quiz length audit after the three batches: strict=0, tied=1, of 190. `eval:ben` on index `7d6ed652b3c8dfcb`: semantic all 87.8%, drift 2.9%, top-1 93.5%, top-3 97.2%. Chromium smoke: "What is a load balancer?" returned the Load Balancers lesson at high confidence.

## Kept off main

| Branch | Why |
|---|---|
| feat/ben-agent-loop | Answers every parametric turn from the two nearest lessons. Skips model-knowledge fallback. |
| feat/ben-blind-holdout-2 | Red on current exemplars. Rewrites the production router pin. |
| fix/ben-chunk-fragments | Puts BATCH back to 32 and drops hashVectors. Recorded eval drop. |
| fix/ben-pinned-vectors | Phase-1 tests call APIs that do not exist. |
| experiment/drift-m3, experiment/drift-m4 | Evidence only. Not for merge. |
| docs/handoff-2026-11-03 | Would rewind this file to 2026-11-03. |
| dependabot react 19.3.1 | Last CI failed frontend and e2e. The PR does not bump react-dom. |
| dependabot codeql init/analyze and transformers 4.3.2 | Superseded by the combined/proof commits on the integration branch. |

## Issues still open after a green merge

Already done on main before this integration: #180, #154, #153, #150, #145. Fixed here once merged: #148 (quiz lengths), #191 (idle listener). Deferred by the owner: #178 (do not re-record audio).

Still need a product decision (DEC-1..6 in #147) before code: #143, #160, #161, #162, #165, #166, #167 (also needs REPORT-round2.md). Do not invent badge, token-scope, retention, or exam-credential rules.

Still real code gaps, no shippable branch: #136, #138, #144, #146, #149 (sources pilot is lessons 1–5 only), #151, #152 (check the derived counts; the "Thirty-six" string is gone), #155, #156, #157, #158, #159, #163, #164, #176, #179, #181, #187, #188, #189, #190, #192, #196, #198.

## Next

1. If the integration PR is green, squash-merge it. Close the PRs whose commits are in it. Delete the remote branches listed above only after the PR is merged or the skip reason is on the PR.
2. Do not start the agent loop until `answerViaLoop` returns false when retrieval has no score floor.
