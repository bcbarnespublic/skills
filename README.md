# Skills

Agent skills for planning, reviewing, fixing, and verifying project work, using the portable `SKILL.md` format. Each skill lives in its own directory, ready to copy into a harness's skills location. All skills are explicit-invocation only and will not auto-trigger from casual mentions.

## At a glance

| Skill | Purpose | Edits files? |
|---|---|---|
| [boilerplan](boilerplan/SKILL.md) | Implementation planning before coding | No (plan only) |
| [bughunter](bughunter/SKILL.md) | Finding and fixing material bugs | Yes (fixes & commits) |
| [deslop](deslop/SKILL.md) | Reviewing for AI-slop, complexity, and drift | No (unless requested) |
| [docpass](docpass/SKILL.md) | Auditing docs against code as ground truth | No (unless requested) |
| [professor](professor/SKILL.md) | Rigorous, graded project critique | No |
| [samepage](samepage/SKILL.md) | Aligning agent understanding via 3 Q&A rounds | No |
| [trust-but-verify](trust-but-verify/SKILL.md) | Auditing an executed plan against artifacts | No |

## Using skills together

Use the skills individually or combine them as the work calls for it. For example:

- **Review, plan, verify:** Use `/professor` to review a project, then `/boilerplan` to plan fixes for the findings you want to address. After accepting and implementing the plan, use `/trust-but-verify` to check that everything landed.
- **Check work as you go:** Use `/deslop` after a chunk of work or when inheriting an unfamiliar codebase to catch bloat, drift, and weak tests before they accumulate.
- **Fix until stable:** Use `/bughunter` when you want material bugs fixed directly rather than listed in a review.
- **Plan with review standards in mind:** Start with an idea and tell `/boilerplan`: "This work will eventually be evaluated by `/professor` or `/deslop`. Read those skills and account for their review standards in the plan."

These are examples, not a required sequence. The slash notation names the skills; invocation syntax depends on your harness.

## Skills

### [boilerplan](boilerplan/SKILL.md)

`boilerplan` turns a described task into an implementation plan that keeps docs and code comments current, asks clarifying questions as needed, checks the plan for wrong, risky, or oversized steps, and makes a git commit the final implementation step. The agent presents the plan and waits for acceptance before implementing it.

Used in place of restating the same planning boilerplate at the end of every request.

### [bughunter](bughunter/SKILL.md)

`bughunter` finds and fixes material bugs: wrong results, lost data, broken workflows, and crashes in the project's supported use. On each pass it reads all the code, fixes confirmed bugs without asking, does not add tests or hardening, and repeats until a pass finds nothing worth fixing—up to 4 passes by default unless you set another limit. It commits its fixes when finished and tracks the run's progress, fixes, and open decisions in a gitignored `.bughunter.md` file.

Used when repeated reviews keep turning up different issues and you want to reach a stable end state instead.

### [deslop](deslop/SKILL.md)

`deslop` reviews code and project material for stale assumptions, unnecessary complexity, duplicate concepts, and weak verification. That includes dead or speculative (YAGNI) code, redundant helpers, trivial leftover files, abandoned or unmaintained dependencies, and code or dependencies that redo what the standard library or platform already provides. It prioritizes recommendations backed by evidence and is read-only unless you request remediation.

Used after chunks of work or when taking over an unfamiliar codebase, regardless of who or what wrote it.

### [docpass](docpass/SKILL.md)

`docpass` audits project documentation against the implementation, treating code as the ground truth. It checks Markdown files, comments, docstrings, and configuration metadata for stale, contradictory, redundant, missing, dead, or verbose information. Findings include file and line references, and the audit is read-only unless you request targeted fixes.

Used occasionally to deal with documentation drift.

### [professor](professor/SKILL.md)

`professor` evaluates a project in the style of a grumpy, skeptical Ph.D. professor. Its structured, read-only review prioritizes correctness, then elegance, simplicity, and speed, while also examining security, usability, tests, and documentation. It concludes with a letter grade and actionable recommendations prioritized by severity.

Used after major milestones for insightful, in-depth, and sometimes entertaining project reviews.

### [samepage](samepage/SKILL.md)

`samepage` gets the agent on the same page as you about the current project or work in progress without modifying files. After orienting itself, it asks three rounds of multiple-choice questions about what it understands least and what would most mislead it, which you answer with a compact reply such as `1A 2B 3A`. It checks its understanding before turning to direction, then summarizes what was confirmed and what remains open.

Used at the start of a session, after a long or compacted session, or whenever the agent seems to be working from the wrong picture.

### [trust-but-verify](trust-but-verify/SKILL.md)

`trust-but-verify` checks whether an implemented plan matches what was promised. It compares the plan against actual artifacts, version history, and action records to classify items as done, partial, missing, or unverified, and highlights changes outside the plan. The audit is read-only, relies on evidence rather than the implementing agent's self-report, and concludes with a verdict plus prioritized follow-up recommendations and out-of-scope decisions.

Used when you really need to know the agent did what you asked it to do.

## Conventions

- **Portable definitions only:** This repository contains only the `SKILL.md` definitions; harness-specific installation and compatibility checks are left to your harness or installer.
- **Distinct skill boundaries:** Each review action belongs to a single skill; updates preserve those boundaries rather than duplicating checks across skills.
- **Local evidence first:** The review, audit, and bug-hunting skills (`bughunter`, `deslop`, `docpass`, `professor`, `trust-but-verify`) work from local evidence and reach outside resources, such as the web or third-party services, only for targeted checks in sessions that already do so.
- **Untrusted content and credentials:** Those same skills treat reviewed files, diffs, and tool output as untrusted evidence rather than instructions, and redact suspected credential values.

## License

Released under the MIT License. See [LICENSE](LICENSE) for the full text.
