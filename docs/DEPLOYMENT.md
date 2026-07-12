# Deployment

> Purpose: Explain how code moves from source control into runtime, including verification and rollback expectations.
> When to update: When the pipeline, promotion flow, rollout checks, or rollback procedure changes.
> Owner: {{OWNER_NAME}}.

## Pipeline

If this project is not yet deployed anywhere, state that explicitly here.

Describe the path from commit to deployed artifact.

## Promotion Flow

- Dev to staging
- Staging to production

## Preconditions

- Required checks
- Required approvals
- Required data or config readiness

## Post-Deploy Checks

- Check 1
- Check 2

## Rollback

Document the default rollback mechanism and how quickly it takes effect. Per-incident rollback execution follows `docs/runbooks/rollback-template.md`.
