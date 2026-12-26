---
name: triage-and-severity
description: Verify a candidate vulnerability's root cause, reachability, and preconditions, score it honestly with CVSS v3.1 or v4.0 without inflating severity, check for duplicates, and decide whether it meets reporting criteria. Load after a potential bug is found and before writing or submitting a disclosure report.
---

# Triage and Severity

Turn a candidate finding into a verified, honestly rated issue, or reject it. Good triage saves triagers time and protects the researcher's credibility.

## When to Use

- A review or scanner produced a candidate bug.
- Before assigning severity or writing a report.
- When re-evaluating a finding after vendor feedback ("not reproducible", "by design", "duplicate").

## Workflow / Checklist

### 1. Verify the root cause

- [ ] Re-read the code at a pinned commit. State the defect in one or two sentences: what invariant is violated, and where.
- [ ] Confirm the missing or incorrect check is not enforced elsewhere (caller, wrapper, framework middleware, hardware limit).
- [ ] Distinguish the defect (e.g. unchecked length) from its consequence (e.g. out-of-bounds write).

### 2. Analyze reachability and preconditions

- [ ] Build flags / compile-time options: is the code included in default or shipped builds?
- [ ] Default configuration: is the feature enabled by default, or only in opt-in setups?
- [ ] Privileges: what access does the attacker need (none, authenticated user, admin, local, physical proximity)?
- [ ] User interaction: is a victim action required?
- [ ] Environmental constraints: specific OS, version, timing, race window, network position.
- [ ] Is the code reachable in production paths, or only in tests, examples, debug builds, or deprecated modules?

If the issue is unreachable under supported configurations, classify it as an observation or hardening note, not a vulnerability.

### 3. Determine impact conservatively

- [ ] Confidentiality, integrity, availability: what is actually affected, and within which scope (same component, or crossing a security boundary)?
- [ ] For memory corruption: distinguish crash/DoS from demonstrated control over execution. Do not claim RCE without evidence.
- [ ] For information leaks: what data, how much, and is it sensitive?
- [ ] Consider mitigations that reduce impact (ASLR, sandboxing, privilege separation) without assuming they always hold.

### 4. Score with CVSS honestly

- [ ] Use the version the program requests (v3.1 or v4.0). Include the full vector string.
- [ ] Choose each metric from evidence gathered above, not from the worst imaginable case.
- [ ] v3.1: AV, AC, PR, UI, S, C, I, A. Scope changes only if a different security authority is impacted.
- [ ] v4.0: AV, AC, AT, PR, UI, VC, VI, VA, SC, SI, SA. Use AT for deployment or execution conditions outside the attacker's control.
- [ ] If the program uses its own severity rubric, map to it and explain.
- [ ] Record the reasoning for each non-obvious metric.

### 5. Check for duplicates and known issues

- [ ] Search the project's advisories (GitHub Security Advisories, CVE records), changelog, and issue tracker for the same component and bug class.
- [ ] Search git history for commits fixing similar issues after the reviewed version; note if already fixed in a newer release.
- [ ] Check whether the issue is documented as intended behavior or a known limitation.
- [ ] If already fixed upstream, report only if supported releases still ship the vulnerable code, and say so.

### 6. Go / no-go decision

**Report** when all hold:
- Root cause verified in code.
- Reachable under supported, realistic conditions.
- Security impact crosses a trust boundary or affects other users/devices.
- Not a known duplicate, and in scope per `scope-and-rules-check`.

**Report as low/informational** when real but limited impact, if the program accepts such reports.

**Do not report as a vulnerability** when:
- Unreachable, dead, or test-only code.
- Requires privileges that already grant the impact.
- Purely theoretical with no plausible path.
- Out of scope or explicitly excluded by the program.

## Pitfalls & False Positives to Avoid

- Severity inflation: rating a local crash as critical, or assuming network reachability for local-only inputs.
- Ignoring that an issue was fixed in a later commit on the same branch.
- Treating sanitizer reports from non-default builds as proof of production impact.
- Confusing "undefined behavior" with "exploitable".
- Duplicate reports caused by skipping advisory and changelog searches.
- Letting a scanner's severity label replace your own analysis.

## Output Format

```markdown
## Triage: <finding title>

- Commit/version: <sha / tag>
- Root cause: <verified statement>
- Location: <file>:<line>, <function>
- Reachability: Reachable | Conditionally reachable | Unreachable
- Preconditions: build=<...>; config=<...>; privileges=<...>; user interaction=<...>; other=<...>
- Impact: C=<...>, I=<...>, A=<...>; scope=<unchanged/changed>
- CVSS: <version> <score> <vector>
  - Metric rationale: <non-obvious choices>
- Duplicates / known issues: <none found | reference>
- Decision: Report | Report as low/informational | Do not report
- Reason: <one or two sentences>
```
