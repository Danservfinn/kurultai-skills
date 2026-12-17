---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Deliverable

Write a plan another engineer can execute from the current checkout. Identify the desired behavior, constraints, affected paths, dependencies and measurable outcomes. Use `docs/plans/YYYY-MM-DD-<feature-name>.md` for saved plans unless the project specifies another location.

Design tasks around independently verifiable behavior. Include a failing example, the minimal implementation, the exact check and expected result. Respect the project’s TDD, review and isolation requirements. The template below illustrates the expected detail.

## Plan Document Header

Preserve the fields required by the plan consumer.

```markdown
# [Feature Name] Implementation Plan

> Execute the requested scope with executing-plans. Retain all acceptance checks.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

**Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

**Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

**Step 5: Commit only when authorized**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## Execution handoff

Check that every outcome maps to a task and an acceptance check. Include exact code where it resolves uncertainty. For plan-only work, deliver the plan. When implementation is requested, continue in the current session through verification. Use a separate session or delegated workers only when requested and authorized. Preserve explicit approval points and project-required reviews.
