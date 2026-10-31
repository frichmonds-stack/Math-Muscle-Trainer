# Deployment Procedure

Load `../command-profile.json` and its central contract for authority.
This runbook supplies project steps for separately agreed manual deployment.
Name the specific reviewed artifact/ref, environment, target and necessary deployment actions.
If the target, artifact or deployment path is unknown, stop and establish the missing scope in
read-only planning. Never invent a host or deployment configuration. Check prerequisites and
rollback constraints, perform only the agreed deployment actions and report observed status.
No new implementation; a changed candidate requires `execute now` and renewed review.
For publication authority, follow the central contract.
Cloudflare manual deployment promotes an uploaded version (dashboard Deployments or
`npx wrangler versions deploy`); a push to `main` may deploy until ADR-0018 is verified.
