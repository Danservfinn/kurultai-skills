---
name: verification-before-completion
description: Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before making any success claims; evidence before assertions always
---

# Verification Before Completion

## Evidence for completion

Match each acceptance criterion to a fresh observation of the exact version being delivered. Inspect changed files and independently check any worker’s report. Run the full command required for a claim, inspect exit status, failures and skipped tests. An earlier result is usable only while the tested inputs and relevant environment remain unchanged.

| Claim | Required observation |
|---|---|
| Defect fixed | The original failure is reproduced before repair and passes afterward. For a regression test added after the fix, verify it fails on the original code in isolation and passes on the repaired revision. |
| Tests or build pass | Run the relevant suite or build, confirm the exit status and distinguish existing failures. Lint alone cannot prove a build. |
| User flow works | Exercise the interaction and inspect the final state, including an applicable failure or recovery path. |
| Artifact ready | Reopen the delivered version and check the requested content, format and behavior. |
| Remote change completed | After authorization, read back the intended resource, revision and outcome. |
| Requirements met | Account for every requested deliverable and its acceptance criteria. |

Repair failures within scope and rerun affected checks before reporting success, moving to dependent tasks, committing or opening a PR. If verification is blocked, perform the strongest safe alternative and label its limits. Report the remaining gap with the relevant command, evidence or dependency. Never promote a proxy to a verified result.
