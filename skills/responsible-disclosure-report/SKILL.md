---
name: responsible-disclosure-report
description: Write clear, triager-ready PSIRT, bug bounty, and CVE reports with a concise title, affected versions, exact file/function/line references, root cause, minimal safe verification notes, a concrete patch suggestion, a coordinated disclosure timeline, and a PGP checklist. Load when preparing or reviewing a private vulnerability report to a vendor or program.
---

# Responsible Disclosure Report

Produce a private report a triager can validate quickly: precise location, clear root cause, honest impact, and a suggested fix. Reports are sent only to the vendor or program, through the approved channel.

## When to Use

- Submitting a verified finding to a bug bounty platform, vendor PSIRT, or open-source maintainer.
- Requesting a CVE ID from a CNA.
- Reviewing a draft report before it is sent.

Run `triage-and-severity` first so the report reflects a verified issue and honest severity.

## Workflow / Checklist

### 1. Prepare

- [ ] Confirm the reporting channel and format from the policy (`scope-and-rules-check`).
- [ ] Pin affected versions/commits and check the latest release to see whether it is still affected.
- [ ] Collect permalinks to the exact lines at the affected commit.
- [ ] If the vendor publishes a PGP key and asks for encryption, prepare encryption (see checklist below).

### 2. Write the report

**Title**: `<Component> <bug class>: <short consequence>`. Specific, neutral, no hype.
Example pattern: `libfoo parser: unchecked length leads to out-of-bounds read in foo_decode`.

**Summary**: 2–4 sentences: what is wrong, where, who can trigger it, and the impact.

**Affected versions**: releases, tags, or commit range; the commit you reviewed; whether the latest release is affected.

**Location**: file path, function, line numbers, permalink.

**Root cause**: explain the violated invariant and the missing or incorrect check. Quote only the few relevant lines of code.

**Reachability and preconditions**: attacker position, required privileges, configuration, and build flags.

**Impact**: conservative statement of confidentiality, integrity, and availability effects. Include CVSS vector if the program uses it.

**Verification notes**: describe how the issue was confirmed using read-only review or local builds of the project's own code (e.g. code reasoning, existing unit tests, a local sanitizer build). Keep it minimal and sufficient for the triager to reproduce locally. Do not include weaponized payloads, exploit code, or steps targeting live systems or other users.

**Suggested fix**: a concrete defensive change, such as validating a length before use, widening a counter type, resetting state on abort, or adding a bounds check. A short illustrative diff is fine if it only adds defensive checks.

**Disclosure timeline**: date reported, requested response time, and the coordinated disclosure window you will follow (per policy, or a stated default such as 90 days). State that details remain private until a fix is released or the timeline ends.

**Credit**: how you want to be credited, if at all.

### 3. Quality review before sending

- [ ] Every claim is backed by a code reference.
- [ ] Severity matches the triage result; no inflation.
- [ ] No secrets, personal data, or third-party data included.
- [ ] No exploit code or live-target instructions included.
- [ ] Tone is factual and respectful; ask for confirmation rather than demand.
- [ ] Correct recipient and channel; attachments are safe to open (plain text or patches preferred).

### 4. PGP checklist

- [ ] Obtain the vendor's public key from an official source (security page, `SECURITY.md`, keyserver link published by the vendor).
- [ ] Verify the fingerprint through a second official channel where possible.
- [ ] Check key expiry and that it is intended for encryption.
- [ ] Import the key and encrypt the report body and any attachments to that key.
- [ ] Optionally sign with your own key so the vendor can verify the sender.
- [ ] Confirm the output is ASCII-armored if sending by email, and that the subject line does not reveal sensitive details.
- [ ] Keep an unencrypted local copy stored securely for your records.

### 5. After sending

- [ ] Track dates: sent, acknowledged, triaged, fixed, disclosed.
- [ ] Respond to questions with clarifications, still privately.
- [ ] If a fix is proposed, review it with `patch-and-fix-review`.
- [ ] Publish only after the fix is released or the agreed timeline has passed, and coordinate wording with the vendor.

## Pitfalls & False Positives to Avoid

- Vague locations ("somewhere in the parser") that force triagers to redo the analysis.
- Overstated impact or severity that undermines trust.
- Including exploit code or payloads when a code-level explanation suffices.
- Sending unencrypted reports when the vendor requires PGP.
- Reporting to a public issue tracker instead of the private channel.
- Threatening early public disclosure.
- Forgetting to check whether the latest version already contains a fix.

## Output Format

```markdown
Subject: [Security] <Component> <bug class>: <short consequence>

## Summary
<2–4 sentences>

## Affected versions
- Reviewed: <tag/commit>
- Affected: <range>
- Latest release affected: Yes | No

## Location
- <path>:<lines>, function <name>
- Permalink: <url>

## Root cause
<explanation with minimal code excerpt>

## Reachability and preconditions
<attacker position, privileges, config, build flags>

## Impact
<conservative impact>
CVSS <version>: <score> <vector>

## Verification notes
<read-only / local verification description>

## Suggested fix
<defensive change, optional small diff>

## Disclosure timeline
- Reported: <YYYY-MM-DD>
- Requested acknowledgement: <per policy>
- Coordinated disclosure: <window / date>

## Credit
<name/handle or anonymous>
```
