# Examples

## Example 1: Full audit of a service (Claude Code)
```
user: security audit this codebase, output to ~/audits/auth-service
target_repo: ~/src/auth-service
out_dir: ~/audits/auth-service
```
Agent flow:
1. Clone skill, `cp -rL ~/src/security-audit-skill/skills/security-audit ~/.claude/skills/security-audit`; verify `~/.claude/skills/security-audit/SKILL.md` exists; restart session.
2. `advise.cjs --repo ~/src/auth-service` → plan: 65 units, ~65 reviewers plus later passes, ~$20 and ~2h at effort medium.
3. User approves. `plan-units.cjs` writes 65 packets. Reviewers launched per `DELEGATION.md`, read-only, in parallel (3-6 at a time).
4. `merge-units.cjs` validates 65 JSON objects → `findings.json`, `baseline.json`.
5. Second check (1 agent per 10 findings), cross-unit pass, then dependency check (user consent given for OSV lookup of public package names), lifecycle, entry-point, variant search, chains.
6. `final-report.cjs` writes `FINAL-REPORT.md` — e.g. one confirmed high finding on a missing auth check in a route, one refuted medium SQLi (parameterized query present), three "facts for owners" about external config.

## Example 2: Scoped audit of one directory
```
user: find security vulnerabilities in ./src/payments
target_repo: ~/src/shop
scope: src/payments
out_dir: ~/audits/shop-payments
```
`advise.cjs --repo ~/src/shop --scope src/payments` lists the plan in proportion to the scope. Run the unit review on only the units in the scope. Report includes a note from the skill: cross-unit defects between in-scope and out-of-scope files may be missed; for those, run the cross-unit pass over the whole repository.

## Example 3: Diff review in CI
```
user: security review of this branch against main
baseline: ~/audits/my-project/report/baseline.json
```
1. `diff-review/build-packet.cjs` builds one prompt from the review rules, attack classes, threat model, the diff, and — with `--baseline` — prior findings in the changed files, following the GitLab CI / GitHub Actions examples in `diff-review/examples/`.
2. One read-only agent, one pass, returns one JSON object.
3. `diff-review/gate.cjs` validates the object, writes the merge request comment and SARIF, and sets the pipeline status. A defect already in the baseline for those files is not re-reported and does not block the merge.