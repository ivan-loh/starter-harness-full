# Template Setup TODO

> Purpose: Track project-specific setup items that cannot be known before this template is copied.
> When to update: During first setup and whenever commands, checks, ownership, deployment, observability, security, or validation expectations change.
> Owner: {{OWNER_NAME}}.

Delete or replace items as they become real project documentation. Do not leave completed setup facts only in this file if another document owns them.

## First Setup

- [ ] Delete the template banner at the top of `README.md`.
- [ ] Replace all `{{...}}` placeholders across the repository (find them with `grep -rn '{{' .`).
- [ ] Confirm the license type and copyright holder in `LICENSE`.
- [ ] Replace scaffold examples, `TODO` markers, `@org/team`, `security@replace-me.example`, and `replace-with-private-channel` with project-specific facts.
- [ ] Add project owners, maintainers, runtime owners, and review ownership.
- [ ] Add a `.gitignore` for the project language, tools, secrets, local env files, build outputs, and caches.
- [ ] Confirm the default branch is `{{DEFAULT_BRANCH}}` or update every reference.

## Commands And Local Environment

- [ ] Fill in install, run, test, lint, format, build, and verify commands in `docs/DEVELOPMENT.md`.
- [ ] Document required language/runtime versions.
- [ ] Document required environment variables and local services.
- [ ] Document any commands agents may safely run without extra context.

## Quality Gates, CI, And Evaluation

- [ ] Define required automated checks in `docs/TESTING.md`.
- [ ] Define required manual checks in `docs/TESTING.md`.
- [ ] Decide what must pass before commit, pull request, merge, and release.
- [ ] Add CI once the real stack is known.
- [ ] Add docs checks, placeholder checks, secret scanning, dependency review, and branch protection when they apply.
- [ ] Define any AI-assisted evaluation fixtures, golden outputs, regression tasks, or review rubrics that apply to this project.
- [ ] Define the validation evidence agents and humans must attach to changes.

## Product, Architecture, API, And Data

- [ ] Fill in product scope, goals, non-goals, and users in `docs/PRD.md`.
- [ ] Fill in system boundaries, major components, data flow, invariants, and failure posture in `docs/ARCHITECTURE.md`.
- [ ] Fill in current design details in `docs/DESIGN.md`.
- [ ] Fill in API, contract, compatibility, and error-handling rules in `docs/API.md`.
- [ ] Fill in entities, lifecycle, migrations, retention, deletion, and ownership in `docs/DATA_MODEL.md`.
- [ ] Fill in roadmap, risks, assumptions, and decision records.

## Security And Governance

- [ ] Replace public security contacts and response SLAs in `SECURITY.md`.
- [ ] Fill in internal security model, trust boundaries, sensitive data, and control expectations in `docs/SECURITY.md`.
- [ ] Replace `CODEOWNERS` with real users or teams.
- [ ] Review and customize the `.github` issue and pull request templates, including the security contact link in `.github/ISSUE_TEMPLATE/config.yml`.
- [ ] Configure repository settings, branch protection, and required reviewers.

## Operations, Observability, Deployment, And Release

- [ ] Fill in runtime ownership, support model, environments, and escalation path in `docs/OPERATIONS.md`.
- [ ] Fill in logs, metrics, traces, dashboards, alerts, SLOs, and critical journeys in `docs/OBSERVABILITY.md`.
- [ ] Fill in rollout, rollback, environment promotion, and release verification in `docs/DEPLOYMENT.md`.
- [ ] Fill in versioning, changelog, approval, and release evidence rules in `docs/RELEASE.md`.
- [ ] Fill in incident and rollback runbooks before production use.

## AI And Review Workflow

- [ ] Decide whether `AGENTS.md`, `CLAUDE.md`, or both need project-specific instructions.
- [ ] Add acceptance-criteria evidence expectations to the spec templates if the project needs stricter review packets.
- [ ] Define what validation evidence must appear in pull requests or task summaries.
- [ ] Decide whether recurring doc-gardening, quality review, or drift cleanup tasks are needed.
