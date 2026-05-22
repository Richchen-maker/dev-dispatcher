# dev-dispatcher

A workflow dispatcher for AI-assisted software development.

dev-dispatcher is a portable skill for Claude Code, OpenClaw, and Codex. It turns a vague development request into a concrete engineering workflow: complexity level, risk dimensions, required quality gates, and the right sequence of supporting skills.

It answers the question every AI coding session eventually hits:

> Is this a quick change, or does it need requirements grilling, tests, migration dry-runs, review, and human acceptance?

## Why It Exists

AI coding tools are fast, but speed creates a new failure mode: small tasks get buried under heavy process, while risky tasks get treated like casual edits.

dev-dispatcher adds a lightweight routing layer before implementation. It scans the project, scores the task, asks only the questions that can change the risk level, then outputs a workflow plan with explicit gates.

The goal is not more ceremony. The goal is proportional engineering discipline.

## Core Value

- Prevents workflow mismatch: L0 copy edits do not need L4 process; schema migrations should not ship as casual patches.
- Makes risk visible before coding: impact scope, frontend/backend coupling, data state, permission/security, and failure cost are scored independently.
- Routes to the right skill stack: task tracking, requirements grilling, planning, TDD, debugging, review, e2e, dry-run, rollback, and human acceptance.
- Keeps quality gates consistent across projects: acceptance criteria, TDD, contract tests, e2e smoke, rollback/dry-run, and review are triggered by explicit rules.
- Reduces prompt drift: decisions are backed by a decision table, a case bank, and self-consistency review protocols rather than ad hoc judgment.

## How It Works

1. Project scan: read-only inspection of project structure, dependencies, database/migration files, tests, git context, and optional dispatcher configuration.
2. Override loading: apply project-specific critical paths, custom dimensions, keyword upgrades, and tool substitutions.
3. Gap detection: identify which missing facts could change the complexity level.
4. Targeted questions: ask up to three high-leverage questions, or up to five in degraded mode.
5. Risk scoring: score D1-D5 from 0 to 4 and set L = max(D1..D5).
6. Workflow synthesis: output required gates, nearest precedent cases, and the recommended skill sequence.

## Complexity Dimensions

| Dimension | What It Measures |
|---|---|
| D1 Impact Scope | docs/comment-only, single function, module-level, cross-module, architecture-level |
| D2 Coupling | local-only, single-end, API behavior, frontend/backend sync, multi-service |
| D3 Data State | no writes, local/config state, CRUD, schema change, migration/payment/transaction |
| D4 Permission/Security | none, own-user read, own-user write, cross-user/auth checks, auth architecture/security-sensitive |
| D5 Failure Cost | dev-only, test-only, staging rollback, partial production impact, global/irreversible |

## Install

Clone this repository into the skill directory for your agent runtime.

Claude Code:

~~~bash
git clone https://github.com/Richchen-maker/dev-dispatcher.git ~/.claude/skills/dev-dispatcher
~~~

OpenClaw:

~~~bash
mkdir -p ~/.openclaw/workspace/skills
git clone https://github.com/Richchen-maker/dev-dispatcher.git ~/.openclaw/workspace/skills/dev-dispatcher
openclaw skills info dev-dispatcher
~~~

Codex:

~~~bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/Richchen-maker/dev-dispatcher.git "${CODEX_HOME:-$HOME/.codex}/skills/dev-dispatcher"
~~~

## Usage

In a real project directory, ask:

~~~text
This task adds last_login_at to the user table and writes it on login. What workflow should I use?
~~~

or:

~~~text
/dispatch Add project archive with frontend button, backend API, status field, and list filtering
~~~

Trigger phrases include:

- 这个任务怎么搞
- 该用哪几个 skill
- 推荐开发流程
- 任务复杂度
- 该走 L 几
- what skills should I use
- which workflow
- /dispatch ...

## Project-Level Configuration

Add one of these files in your project root to tune routing:

- .claude/dispatcher.yaml
- .openclaw/dispatcher.yaml
- .codex/dispatcher.yaml

~~~yaml
project_name: my-fintech-app
project_type: fintech

dimension_overrides:
  D3:
    threshold_L4: "All schema changes are L4 in this project"
  D4:
    base_lift: 1

critical_paths:
  - path: "src/payment/"
    bump_dimension: D5
    bump_amount: 1
  - path: "src/auth/"
    bump_dimension: D4
    bump_amount: 1

tool_substitutions:
  trellis: github_issues
~~~

## Repository Structure

- SKILL.md: LLM-facing contract
- USER-GUIDE.md: user-facing guide
- references/: decision table, quality gates, and case bank
- tests/: self-consistency review protocols and independent grading reports

## Status

Experimental but usable. The current release focuses on deterministic workflow routing, explicit scoring, and dogfood-friendly review traces.

## License

MIT
