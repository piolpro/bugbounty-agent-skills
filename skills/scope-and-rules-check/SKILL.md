---
name: scope-and-rules-check
description: Verify bug bounty or disclosure program scope, in-scope assets and branches, safe-harbor terms, prohibited actions, and disclosure deadlines before reviewing code or reporting a finding. Load at the start of any security review, before testing, and before sending a report.
---

# Scope and Rules Check

Establish what you are allowed to review, how, and how results may be reported, before any analysis begins. A valid bug outside scope or found through a prohibited method can void a reward, void safe harbor, or create legal exposure.

## When to Use

- Starting a review of a repository, product, firmware image, or hosted service for a bug bounty or disclosure program.
- Before any dynamic testing, even local, of third-party code that talks to a live service.
- Before submitting a report, to confirm the channel, format, and timeline.
- When scope is ambiguous (forks, dependencies, beta branches, staging hosts, third-party integrations).

## Workflow / Checklist

### 1. Identify the governing policy

- [ ] Locate the official program page, `SECURITY.md`, or PSIRT policy. Prefer the vendor's own page over aggregator listings.
- [ ] Record the policy URL and the date/version you read it. Policies change.
- [ ] If no policy exists, default to private, coordinated disclosure to the vendor's published security contact. Do not assume public testing is welcome.

### 2. Confirm the asset is in scope

- [ ] Match the exact repository, package, domain, app ID, or firmware/product line against the in-scope list.
- [ ] Check version and branch limits (e.g. "latest release only", "main branch", "supported LTS versions").
- [ ] Check whether dependencies, vendored libraries, SDKs, and upstream projects are covered by this program or must go to their own maintainers.
- [ ] For forks and downstream products: note who owns the vulnerable code. Report upstream when the bug originates there, and downstream when the integration introduces it.
- [ ] Check the out-of-scope list explicitly (e.g. self-XSS, missing headers without impact, outdated software versions, theoretical issues).

### 3. Confirm the allowed methods

- [ ] Prefer read-only source review and local builds of the project's own code.
- [ ] Note whether dynamic testing against production is allowed, and against which environments.
- [ ] Note rate limits, test-account requirements, and required identifying headers.
- [ ] Confirm automated scanning is allowed if you plan to use it.

### 4. Check prohibited actions

Treat these as prohibited unless the policy explicitly says otherwise:

- Denial of service, resource exhaustion, or load testing against shared infrastructure.
- Social engineering, phishing, or physical attacks against staff or users.
- Accessing, modifying, or retaining other users' data.
- Testing against live users or production data beyond the minimum needed to demonstrate impact on your own test account.
- Persistence, lateral movement, or pivoting beyond proof of the issue.
- Public disclosure before the vendor has fixed the issue or the agreed timeline has passed.

### 5. Check safe harbor and legal terms

- [ ] Does the policy include safe-harbor language for good-faith research?
- [ ] Are there eligibility restrictions (age, residency, sanctions, employees/contractors)?
- [ ] Are there confidentiality or non-disclosure terms for findings?

### 6. Record reporting rules and deadlines

- [ ] Reporting channel (platform form, email, PSIRT portal) and whether encryption (PGP) is requested.
- [ ] Required report contents and severity framework (CVSS version, program-specific rubric).
- [ ] Vendor response SLAs and the coordinated disclosure window (e.g. 90 days), if stated.
- [ ] Rules on duplicate handling and public disclosure.

### 7. Decide

- **Go**: asset in scope, method allowed, no prohibited action needed.
- **Adjust**: in scope but method restricted; switch to read-only/local review.
- **Redirect**: bug belongs to an upstream or different vendor; use their channel.
- **Stop**: out of scope or requires a prohibited action. Document why and do not proceed.

## Pitfalls & False Positives to Avoid

- Assuming a public repository means public permission to test its hosted service.
- Treating staging, preview, or regional domains as in scope because production is.
- Assuming an SDK or library bundled by a vendor is covered by that vendor's program.
- Relying on an outdated cached copy of the policy.
- Confusing "not listed as out of scope" with "in scope" when the program uses an allowlist.
- Continuing after finding real user data; stop, do not save it, and report the exposure.

## Output Format

```markdown
## Scope Check: <target>

- Policy: <URL> (read <YYYY-MM-DD>)
- Asset: <repo / product / domain> @ <version / branch / commit>
- In scope: Yes | No | Unclear — <reason>
- Allowed methods: <read-only review, local build, test accounts, ...>
- Prohibited / restricted: <list>
- Safe harbor: Yes | No | Not stated
- Reporting channel: <channel>, encryption: <PGP key / not required>
- Disclosure timeline: <SLA / window>
- Decision: Go | Adjust | Redirect | Stop
- Notes: <ambiguities, upstream owner, open questions>
```
