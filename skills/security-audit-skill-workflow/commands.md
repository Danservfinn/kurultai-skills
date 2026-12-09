# Commands

Placeholders: `<repo>` = target repository path, `<out>` = output directory, `$SKILL` = path to the cloned skill (`~/src/security-audit-skill`), `$SKILLS` = your harness skills directory. Scripts live under the skill clone; run them with `node` (requires Node 18+, git). Per-pass and per-harness invocations not shown here are documented in `DELEGATION.md`, `UNIT-REVIEW.md`, and `DIFF-REVIEW.md` inside the clone — read those before running and follow them; flags not shown below are not assumed.

## Step 1 — Install
```bash
git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill
SKILLS=~/.claude/skills   # OpenCode: ~/.config/opencode/skills; Codex: ~/.codex/skills; Pi: ~/.omp/agent/skills
mkdir -p "$SKILLS"
cp -rL ~/src/security-audit-skill/skills/security-audit "$SKILLS/security-audit"
ls "$SKILLS/security-audit/SKILL.md"
```

## Step 2 — Plan
```bash
node ~/src/security-audit-skill/advise.cjs --repo <repo>
```

## Step 3 — Unit planning
```bash
# Exact arguments are in UNIT-REVIEW.md; typical form:
node ~/src/security-audit-skill/unit-review/plan-units.cjs <repo> <out>
```

## Step 4 / 6 — Launch read-only reviewers
```bash
ls ~/src/security-audit-skill/delegate/run-agents.cjs   # verify it exists in your clone
# Read DELEGATION.md for the reviewer-launch invocation for your harness;
# run 'node delegate/run-agents.cjs --help' only if DELEGATION.md documents it.
```

## Step 5 — Merge
```bash
node ~/src/security-audit-skill/unit-review/merge-units.cjs   # arguments per UNIT-REVIEW.md
```

## Step 7 — Cross-unit pass
```bash
node ~/src/security-audit-skill/unit-review/cross-unit.cjs   # add --history for git-history lens; other args per UNIT-REVIEW.md
```

## Step 9 — Final report
```bash
node ~/src/security-audit-skill/final-report.cjs --out <out>
# Merge two full audit runs:
node ~/src/security-audit-skill/final-report.cjs --out <out1> --also <out2>
```

## Step 10 — Diff review
```bash
# Build the prompt packet; --baseline takes the last unit review's baseline.json:
node ~/src/security-audit-skill/diff-review/build-packet.cjs --baseline <out>/report/baseline.json
# After one read-only agent pass returns a JSON object:
node ~/src/security-audit-skill/diff-review/gate.cjs   # arguments, output paths, and CI wiring per DIFF-REVIEW.md and diff-review/examples/
```

## Housekeeping
```bash
ls <out>            # FINAL-REPORT.md, final.json, findings.json, baseline.json, SARIF
node --version      # must be >= 18