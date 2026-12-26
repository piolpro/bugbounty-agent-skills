---
name: source-code-audit
description: Run a systematic read-only source-code security audit, from attack-surface and entry-point mapping through untrusted-input tracing, authorization checks, injection and parser bugs, integer and memory safety, and reachability. Load when reviewing a codebase for vulnerabilities for an authorized audit, bug bounty, or disclosure.
---

# Source Code Audit

A read-only methodology for finding real, reachable security bugs in source code. The goal is a small set of well-evidenced findings, not a long list of pattern matches.

## When to Use

- Auditing an open-source project, SDK, library, or application you are authorized to review.
- Investigating a specific component after a change, advisory, or suspicious behavior.
- Preparing evidence for triage (`triage-and-severity`) and a disclosure report.

Run `scope-and-rules-check` first.

## Workflow / Checklist

### 1. Orient

- [ ] Pin the exact commit/tag under review and record it.
- [ ] Identify language(s), frameworks, build system, and default configuration.
- [ ] Read `SECURITY.md`, threat model, and existing advisories to learn what the maintainers consider a trust boundary.
- [ ] Skim recent security fixes in git history; the same bug class often recurs nearby.

### 2. Map the attack surface

- [ ] List entry points where untrusted data enters: network handlers, RPC/IPC, CLI arguments, files and archives, environment variables, deserialized state, plugin/extension APIs, message queues, hardware or peripheral input.
- [ ] For each entry point, note who can reach it (anonymous, authenticated user, local user, peer device) and under which configuration.
- [ ] Identify trust boundaries: privilege levels, tenants, processes, sandbox edges, user vs. admin.

### 3. Trace untrusted input

- [ ] Follow each input from entry to use. Record parsing, normalization, decoding, and validation steps, and where validation is missing or happens after use.
- [ ] Watch for validation that checks one representation while a later step uses another (decoded vs. encoded, canonicalized vs. raw paths).
- [ ] Note length, count, and index values derived from input; these drive bounds and allocation bugs.

### 4. Review by bug class

**Authentication and authorization**
- [ ] Every sensitive handler enforces authn and authz server-side, on every path (including alternate routes, batch endpoints, and error paths).
- [ ] Object-level checks (IDOR): IDs from the request are checked against the caller's ownership/tenant, not just format.
- [ ] Role checks use allowlists; missing or unknown roles fail closed.
- [ ] Session, token, and signature validation checks expiry, audience, issuer, and algorithm; no fallback to "accept if verification errors".

**Injection**
- [ ] SQL/NoSQL, command, template, LDAP, and header construction use parameterization or safe APIs, not string concatenation.
- [ ] Path handling prevents traversal after canonicalization; symlinks considered where relevant.
- [ ] Output encoding matches the sink (HTML, attribute, JS, URL).

**Parsers and deserialization**
- [ ] Length fields are validated against the actual remaining buffer before use.
- [ ] Nested/recursive structures have depth limits.
- [ ] Deserialization of untrusted data does not instantiate arbitrary types or invoke callbacks.
- [ ] Archive extraction rejects path traversal, links escaping the target, and unbounded expansion.

**SSRF and outbound requests**
- [ ] URLs derived from input are restricted by scheme and destination; redirects are re-validated; DNS rebinding and internal address ranges are considered.

**Integer safety**
- [ ] Arithmetic on sizes, offsets, and counts cannot wrap, truncate on cast (e.g. 32-bit to 16-bit), or go negative before use as a length or index.
- [ ] Signed/unsigned comparisons do not silently convert negative values to large unsigned ones.
- [ ] Allocation size computations (`count * size`) are checked for overflow.

**Memory safety (C/C++)**
- [ ] Copies and reads are bounded by the destination and source sizes.
- [ ] Lifetimes: no use-after-free, double-free, or dangling pointers across callbacks, error paths, and ownership transfers.
- [ ] Buffers are initialized before being copied out or sent.
- [ ] NUL-termination is guaranteed for strings passed to string APIs.

**Logic and state**
- [ ] Error and abort paths release resources and do not leave partial state that later code trusts.
- [ ] Race conditions on shared state (TOCTOU on files, check-then-act on permissions).
- [ ] Secrets are not logged, returned in errors, or compared with non-constant-time functions where timing matters.

### 5. Confirm reachability

For each candidate, answer:

- Is the vulnerable code compiled in default builds? Which flags or features enable it?
- Can an attacker-controlled input reach it, given the checks on the path?
- What preconditions are required (authentication, configuration, timing, specific input shape)?
- Is it dead code, test-only code, example code, or behind a disabled feature?

A candidate that is not reachable under realistic conditions is not a finding; record it as an observation at most.

### 6. Gather evidence (read-only)

- [ ] Exact file, function, and line references at the pinned commit, with a permalink.
- [ ] The data-flow path from entry point to the vulnerable operation.
- [ ] Existing tests or sanitizer builds in the project may confirm a crash locally; run them only on local copies, never against live systems.
- [ ] Do not write or publish exploit code. Describe the condition and impact in words.

## Pitfalls & False Positives to Avoid

- Reporting pattern-scanner hits without tracing input and reachability.
- Flagging unsafe APIs (e.g. `memcpy`, `strcpy`) when lengths are provably bounded earlier.
- Missing that a check exists in a caller, macro, or wrapper.
- Ignoring build flags: code may be compiled out, or a hardening option may neutralize the issue.
- Confusing a crash in debug assertions with a security issue in release builds.
- Overstating impact (e.g. "RCE") without showing the conditions that would allow it.
- Counting issues in vendored or generated code without checking whether they are used.

## Output Format

For each finding:

```markdown
### <Short title: bug class in component>

- Commit: <sha>
- Location: <path>:<line> in <function> (<permalink>)
- Entry point: <where untrusted input enters> (reachable by: <attacker type>)
- Data flow: <entry> -> <intermediate checks> -> <vulnerable operation>
- Root cause: <one or two sentences>
- Preconditions: <build flags, config, privileges, input constraints>
- Impact: <what can go wrong, stated conservatively>
- Confidence: High | Medium | Low
- Suggested fix: <defensive change, e.g. validate length before copy>
```

Plus a short list of reviewed areas with no findings, and observations that were unreachable or out of scope.
