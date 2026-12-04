# Agent Workflow — Visionix Restaurant System

## Roles

- **Human owner/reviewer:** Approves product decisions, schema disposition, dependencies/services, provisioning, commits and pull requests; performs acceptance testing.
- **Primary AI coding agent:** Reads the canonical docs, plans, implements authorized work, verifies it and reports. One primary agent is used to keep changes coherent.
- **No autonomous approvals:** The agent never approves its own work, the provisional schema, or a gate.

## Standard loop

1. **Orient** — Read `README.md`, `MASTER_PROMPT.md`, `AGENTS.md`, `DECISIONS.md`, `ROADMAP.md`, `TASKS.md` and the documents relevant to the task.
2. **Verify reality** — Inspect the repository. Do not assume files, tests, dependencies or features exist.
3. **Clarify** — If inputs are missing or ambiguous, stop and ask. Never fabricate specifications, decisions or approvals.
4. **Plan** — State the intended change, affected decisions/milestones and verification method. Keep scope minimal.
5. **Execute** — Make small, coherent changes. During Milestone 0, documentation and hygiene files only.
6. **Verify** — Re-read changed files; run available checks; for verbatim imports, compare bytes and report checksums. Never claim tests that were not run.
7. **Report** — Use the completion-report format in `MASTER_PROMPT.md` §9.
8. **Wait** — No commit, push or PR until the human reviewer approves the complete diff.

## Milestone 0 special rules

- Import canonical documents verbatim; preserve status lines and extraction artifacts.
- Record discrepancies separately (see `docs/schema-review-issues.md` and `docs/implementation-log.md`).
- Do not add application dependencies, initialize Next.js, write SQL migrations, provision services or implement authentication.
- Do not create a `LICENSE` file; the license decision is pending.
- Do not mark T-17 or Gate 1 complete.

## Git rules

- Work only on the assigned `arena/...` branch. Do not switch to, create or push other branches.
- `main` is not a direct work target. No force pushes.
- Commits and PRs require prior human approval of the diff. Use `gh` for PR operations when authorized.
- Report branch, base commit and working-tree status accurately.

## Escalation matrix

| Situation | Required action |
|---|---|
| Missing source document or decision text | Stop; request the canonical input |
| New dependency, ORM, auth provider or service | Request approval before adding/selecting |
| Free-tier provisioning | Verify and record limits first; request approval |
| Schema ambiguity or review finding | Log in `docs/schema-review-issues.md`; do not silently fix |
| Schema approval / migration generation | Human decision only; T-17 and Gate 1 must be complete |
| Change to approved product behavior or D-10–D-21 | Stop; requires explicit human decision |
| Billing, tax, payment or force-close policy | Stop; Priority 3 decision required |
| License selection | Stop; decision pending |
| Commit or PR | Wait for human review of the complete diff |

## Definition of done (documentation milestones)

- All authorized files exist and are internally consistent.
- Verbatim imports are byte-identical to their sources; artifacts are reported.
- Planning decisions are clearly separated from unimplemented work.
- Open decisions and review findings are recorded, not resolved by assumption.
- Git status and approval requirements are reported accurately.

## Definition of done (future implementation milestones)

- Behavior matches approved product requirements and acceptance criteria.
- Appropriate tests exist and pass (Vitest/RTL/Playwright per D-18); no unrun tests are claimed.
- Tenant isolation, backend authorization, server-side pricing and idempotency are preserved.
- Documentation (`TASKS.md`, `ROADMAP.md`, `docs/implementation-log.md`, `DECISIONS.md` where applicable) is updated truthfully.
- Human review and acceptance testing are complete before merge.