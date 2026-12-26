---
name: patch-and-fix-review
description: Review a proposed security fix or pull request for completeness, sibling and variant bugs elsewhere in the codebase, edge-case bypasses, and regressions, and write defensive regression tests. Load when a vendor or maintainer proposes a fix for a reported vulnerability, or when auditing a security-related PR.
---

# Patch and Fix Review

Check that a fix actually removes the vulnerability, does not introduce new ones, and that the same mistake is not repeated elsewhere in the code.

## When to Use

- A vendor or maintainer shares a patch or commit for a finding you reported.
- Reviewing a security-related pull request before merge.
- Verifying that a released fix addresses the root cause, not just one symptom.

## Workflow / Checklist

### 1. Understand the original issue

- [ ] Restate the root cause and the violated invariant.
- [ ] Identify the pinned vulnerable commit and the fix commit(s).
- [ ] List the preconditions and paths that reached the bug.

### 2. Check completeness

- [ ] Does the fix address the root cause, or only block one triggering input?
- [ ] Is the check placed before every use of the unsafe value, on all paths (including error, abort, retry, and alternate entry points)?
- [ ] Are types wide enough for the values involved? Does the fix introduce new truncation or signedness issues?
- [ ] Does the fix fail closed (reject on error) rather than continue with partial state?
- [ ] Are related state resets (counters, lengths, flags) handled on abort paths?

### 3. Look for bypasses and edge cases

- [ ] Boundary values: 0, 1, maximum of the type, maximum + 1, empty input, maximum-size input.
- [ ] Off-by-one in comparisons (`<` vs `<=`).
- [ ] Integer wraparound in the check itself (e.g. `offset + len > size` overflowing).
- [ ] Different encodings or representations of the same input bypassing validation.
- [ ] Race conditions between check and use.
- [ ] Configuration or build variants where the fix is not compiled in.

### 4. Search for sibling and variant bugs

- [ ] Search for the same pattern (similar arithmetic, copy, parsing, or check) in the same file and module.
- [ ] Check callers and callees of the fixed function.
- [ ] Check parallel implementations (other protocols, platforms, backends, language ports).
- [ ] Check vendored copies of the same code.
- [ ] Review git history: was this code fixed before for a similar issue?

### 5. Check for regressions

- [ ] Valid inputs still work; the fix does not break legitimate edge cases.
- [ ] Error handling and resource cleanup remain correct.
- [ ] Performance or compatibility changes do not disable other security checks.
- [ ] Public API or protocol behavior changes are documented.

### 6. Regression tests (defensive)

- [ ] Add tests that exercise the previously faulty condition with boundary inputs and assert safe behavior: rejection, error return, or no out-of-bounds access.
- [ ] Run tests under sanitizers (ASan/UBSan) or equivalent tooling locally where available.
- [ ] Include tests for abort/error paths and for sibling locations that were also fixed.
- [ ] Tests assert secure behavior; they do not need to be, and should not be published as, exploit demonstrations before disclosure.

### 7. Conclude

- **Complete**: root cause fixed on all paths, no siblings found, tests cover the condition.
- **Partial**: fix works for the reported case but misses paths, variants, or siblings; list them.
- **Incorrect**: fix does not prevent the issue or introduces a new one; explain with code references.

Keep review feedback private until the fix is released and disclosure is coordinated.

## Pitfalls & False Positives to Avoid

- Accepting a fix because the original reproducer no longer triggers; check variants.
- Missing that the fix is behind a build flag or only on one branch.
- Overlooking a bounds check that itself overflows.
- Flagging stylistic differences as security problems.
- Assuming backports to supported older branches exist.
- Publishing fix details or tests that reveal the bug before coordinated disclosure.

## Output Format

```markdown
## Fix Review: <finding title>

- Fix reference: <commit / PR URL>
- Original root cause: <statement>
- Verdict: Complete | Partial | Incorrect

### Completeness
- <paths covered / missed>

### Bypass and edge cases checked
- <case>: <result>

### Sibling / variant locations
- <file>:<line> <function>: <same pattern? fixed?>

### Regressions
- <none | description>

### Recommended regression tests
- <test description and expected safe behavior>

### Follow-ups
- <backports, documentation, additional fixes>
```
