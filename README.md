# bugbounty-agent-skills

Defensive Agent Skills (`SKILL.md` standard) for authorized bug bounty work, read-only source-code and firmware auditing, triage, patch review, and responsible disclosure.

> **Authorized & defensive use only.** These skills are for security research on code and systems you own or are explicitly authorized to review (e.g. an in-scope bug bounty program, a vendor PSIRT process, or your own projects). They contain no exploit code, payloads, or attack procedures. Always confirm scope and rules first, keep verification read-only or local, and disclose privately and in coordination with the vendor.

## Skills

| Skill | Description | Link |
| --- | --- | --- |
| `scope-and-rules-check` | Verify program scope, in-scope assets and branches, safe-harbor terms, prohibited actions, and disclosure deadlines before any review starts. | [skills/scope-and-rules-check/SKILL.md](skills/scope-and-rules-check/SKILL.md) |
| `source-code-audit` | Systematic read-only source-code audit: attack-surface mapping, untrusted-input tracing, authz/IDOR, injection and parser bugs, integer and memory safety, reachability. | [skills/source-code-audit/SKILL.md](skills/source-code-audit/SKILL.md) |
| `embedded-firmware-audit` | Defensive C/C++ firmware and hardware-wallet/protocol review: integer wraparound/underflow, FIFO/buffer/DMA bounds, state machines, confirmation-screen consistency, crypto misuse. | [skills/embedded-firmware-audit/SKILL.md](skills/embedded-firmware-audit/SKILL.md) |
| `triage-and-severity` | Root-cause verification, reachability and precondition analysis, honest CVSS v3.1/v4.0 scoring, duplicate checks, and go/no-go reporting criteria. | [skills/triage-and-severity/SKILL.md](skills/triage-and-severity/SKILL.md) |
| `responsible-disclosure-report` | Write triager-ready PSIRT, bug bounty, and CVE reports with precise references, root cause, safe verification notes, patch suggestions, timeline, and PGP checklist. | [skills/responsible-disclosure-report/SKILL.md](skills/responsible-disclosure-report/SKILL.md) |
| `patch-and-fix-review` | Review proposed fixes and PRs for completeness, sibling/variant bugs, bypasses, and defensive regression tests. | [skills/patch-and-fix-review/SKILL.md](skills/patch-and-fix-review/SKILL.md) |

### Suggested order

1. `scope-and-rules-check`
2. `source-code-audit` and/or `embedded-firmware-audit`
3. `triage-and-severity`
4. `responsible-disclosure-report`
5. `patch-and-fix-review` (once a fix is proposed)

## Installation

Each skill is a folder containing a `SKILL.md` with YAML frontmatter (`name`, `description`), following the [Agent Skills](https://agentskills.io) open standard.

Clone the repository once:

```bash
git clone https://github.com/piolpro/bugbounty-agent-skills.git
```

### Cursor

User-level (all projects):

```bash
mkdir -p ~/.cursor/skills
cp -r bugbounty-agent-skills/skills/* ~/.cursor/skills/
```

Project-level:

```bash
mkdir -p .cursor/skills
cp -r bugbounty-agent-skills/skills/* .cursor/skills/
```

### Claude Code

User-level:

```bash
mkdir -p ~/.claude/skills
cp -r bugbounty-agent-skills/skills/* ~/.claude/skills/
```

Project-level: copy `skills/*` into `.claude/skills/` in the project.

### Other Agent Skills tools

Copy the folders under `skills/` into the skills directory your tool documents. Keep each skill folder intact; the folder name must match the `name` in its frontmatter.

## Repository structure

```
bugbounty-agent-skills/
├── README.md
├── LICENSE
└── skills/
    ├── scope-and-rules-check/SKILL.md
    ├── source-code-audit/SKILL.md
    ├── embedded-firmware-audit/SKILL.md
    ├── triage-and-severity/SKILL.md
    ├── responsible-disclosure-report/SKILL.md
    └── patch-and-fix-review/SKILL.md
```

## License

[MIT](LICENSE) © 2026 piolpro
