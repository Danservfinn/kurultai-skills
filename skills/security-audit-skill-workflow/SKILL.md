---
name: security-audit-skill-workflow
description: Install and run Cloudflare's security-audit-skill to audit a codebase with parallel read-only sub-agents, merge verified findings, and produce machine-readable reports
category: agent-security
---
```
# Security Audit Skill Workflow

## Goal
Install the Cloudflare security-audit skill into a coding-agent harness, run a full multi-pass audit of a target repository, and produce `FINAL-REPORT.md`, `final.json`, `findings.json`, SARIF, and `baseline.json`. Optionally run diff review in CI.

## Inputs
- `TARGET_REPO`: local path to the codebase to audit
- `OUT_DIR`: output directory for report artifacts (e.g. `~/audits/my-project`); the workflow writes here, not into the target repo
- Optional: `--scope <subdir>` to audit one part of the repository
- Optional: `THREAT-MODEL.md` in the repo root (see `THREAT-MODEL.md` in the skill for the format; the audit runs without it and states its assumed attacker)
- Requires: Node.js 18+, git, a harness with sub-agent support (Claude Code, OpenCode, Codex, Pi/oh-my-pi). Scripts have no other dependencies. No API key for the skill itself, but the harness's model provider account is used for all agent passes.

## Steps
1. Install the skill: `git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill`, then copy the skill directory into your harness's skills directory (Claude Code: `~/.claude/skills/`; OpenCode: `~/.config/opencode/skills/`; see README table). Copy with links resolved (`cp -rL`), do not symlink. Verify `$SKILLS/security-audit/SKILL.md` exists, then start a new harness session and confirm the harness lists the skill.
2. Run the planner: `advise.cjs --repo "$TARGET_REPO"`. It prints which audit steps apply, the agent count, time and cost estimate, and the questions to ask the user. Show this plan to the user and get approval before starting any agents. It asks again before sending public package names to OSV and before fetching dependency source.
3. Build units: run `unit-review/plan-units.cjs` (see `commands.md` for invocation). It divides repository files into units (~12 files each) and writes one review packet per unit containing attack classes and companion class files.
4. Launch one read-only sub-agent per unit, in parallel. The mechanism for starting reviewers is harness-specific: read `DELEGATION.md` (in the skill clone) — it documents per-harness reviewer launching, including `delegate/run-agents.cjs` for harnesses that support it. First verify the script exists (`ls delegate/run-agents.cjs`) and inspect its usage; do not assume flags not documented there. Each agent reads its unit completely and returns one JSON object of findings after two passes: inputs-to-operations, then controls-to-missing-controls. Enforce read-only by giving reviewers read-only tools only (per README: "One agent with read-only tools").
5. Merge: `unit-review/merge-units.cjs` validates each JSON object and writes the merged report, `findings.json`, and `baseline.json` (content ids of reviewed files).
6. Second check: launch one agent per 10 findings, each distinct from the finding's author, to confirm or refute each finding and adjust severity. Launch mechanism as in Step 4.
7. Cross-unit pass: `unit-review/cross-unit.cjs` — a few agents read the whole repository, resolve open conditions, check stated security properties, and report cross-unit defects. With `--history`, past git security fixes go to up to 3 agents to find the same root cause elsewhere. Note: with `--scope`, cross-unit defects spanning in-scope and out-of-scope files can be missed.
8. Run the additional passes `advise.cjs` listed, using the invocation documented in `UNIT-REVIEW.md` for each (dependency check via OSV advisories with user consent; lifecycle pass; entry-point pass; variant search — one agent per finding, up to 10; chains for confirmed medium+ findings). Read the exact commands from `UNIT-REVIEW.md` in the clone before running; do not guess flags.
9. Produce the final report: `final-report.cjs` writes `FINAL-REPORT.md`, `final.json`, `findings.json`, SARIF, and `baseline.json` into the output directory. For higher coverage, run a second full audit into a separate output directory and merge: `final-report.cjs --out <dir1> --also <dir2>` — one finding per defect, with counts of what all runs vs. one run found.
10. For CI diff review: run `diff-review/build-packet.cjs` (with `--baseline` pointing at the last unit review's `baseline.json`) to build one prompt; run one read-only agent pass on it; then run `diff-review/gate.cjs` to validate the JSON and emit a merge request comment, SARIF, and pipeline status. The exact CLI arguments, output paths, and CI platform wiring (GitLab CI / GitHub Actions) are defined in `DIFF-REVIEW.md` and `diff-review/examples/` in the clone — read them and follow the example pipeline definitions; do not invoke `gate.cjs` with no arguments.

## Outputs
- `FINAL-REPORT.md`: findings ranked by second-check severity, primitives, facts for owners, refuted items with reasons
- `final.json`, `findings.json`: machine-readable findings
- SARIF / Code Quality reports
- `baseline.json`: content ids of reviewed files, for incremental audits and diff review
- Diff review: merge request comment and pipeline status

## Failure modes
- Findings are leads from static reading, not proof — the default audit runs no code; about half of medium/low findings were noise or overstated in the project's measurements. Confirm before acting.
- A single run finds roughly half of what repeated runs find together; for high-stakes code run twice or add the second unit pass.
- `--scope` is not an incremental audit: cross-unit defects can be missed.
- A skill directory that changes mid-audit (symlink or uncommitted changes) mixes two skill versions; `plan-units.cjs` warns about this.
- Six-phase sandbox reproduction is skipped without an OS-enforced sandbox; leads stay `needs_validation`.
- Harnesses without parallel sub-agents cannot run unit review. Codex needs a driver with `--sandbox danger-full-access` (see `DELEGATION.md`).
- Agent-launch and per-pass invocations are harness-specific and documented in `DELEGATION.md`, `UNIT-REVIEW.md`, and `DIFF-REVIEW.md` inside the clone; if those files disagree with this skill, follow the files in the clone.

## Source
https://github.com/cloudflare/security-audit-skill (README), accessed 2026-12-09. Also https://blog.cloudflare.com/build-your-own-vulnerability-harness.