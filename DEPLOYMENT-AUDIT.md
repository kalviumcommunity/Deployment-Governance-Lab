# Deployment Audit

This audit reviews the current deployment process for the Checkout Service using the repository evidence in [README.md](README.md), [docs/student-notes.md](docs/student-notes.md), [.github/workflows/ci.yml](.github/workflows/ci.yml), [.github/workflows/deploy.yml](.github/workflows/deploy.yml), and [src/app.js](src/app.js).

## Summary

The repository contains a functional application, but the release process still has governance gaps that increase the chance of unstable or unreviewed production change. The main weaknesses are around validation, approval, recovery, and visibility.

## Weakness 1: Deployment is not tied to proven build validation

- Issue: The deploy workflow is a separate workflow from CI and does not explicitly require the CI workflow to pass first. The workflow in [.github/workflows/deploy.yml](.github/workflows/deploy.yml) runs its own build step but does not depend on the checks in [.github/workflows/ci.yml](.github/workflows/ci.yml).
- Operational risk: Production deployment can proceed even if the normal test and build checks have not completed successfully for the same commit.
- Release impact: A broken or partially validated release can reach production, creating avoidable outages or customer-visible defects.
- Recommended control: Require a successful CI status check before deployment is allowed and block deployment if the commit is not green.
- Evidence: [.github/workflows/ci.yml](.github/workflows/ci.yml) performs build and test validation, but the deploy workflow does not reference or require that result.

## Weakness 2: There is no explicit rollback preparation in the release process

- Issue: The deployment workflow contains no rollback plan, no previous-version artifact selection, and no documented recovery sequence.
- Operational risk: Engineers would have to improvise during an incident instead of executing a known rollback path.
- Release impact: Recovery time increases and service downtime can extend significantly during a failed deployment.
- Recommended control: Require a rollback plan, prior deployment artifact, and documented rollback command in the release checklist before production deployment.
- Evidence: [.github/workflows/deploy.yml](.github/workflows/deploy.yml) only prints deployment success messages and does not define any rollback step or recovery action.

## Weakness 3: Health verification is missing after deployment

- Issue: The service exposes a health endpoint in [src/app.js](src/app.js), but the deployment workflow does not call it after deployment.
- Operational risk: A deployment could appear successful in logs while the service is unhealthy or rejecting traffic.
- Release impact: Users could experience failed requests, elevated error rates, or intermittent availability before the issue is detected.
- Recommended control: Add a post-deployment health check step that verifies the /health endpoint and a basic smoke test before marking the release successful.
- Evidence: The service has a health endpoint at /health in [src/app.js](src/app.js), but there is no corresponding validation step in [.github/workflows/deploy.yml](.github/workflows/deploy.yml).

## Weakness 4: Release ownership is not clearly defined

- Issue: The workflow does not identify a release owner, deployment executor, or incident contact for production releases.
- Operational risk: When a deployment fails, there is no clear single owner to coordinate response, approvals, and communication.
- Release impact: Delays in issue triage and handoff can prolong outages and increase customer impact.
- Recommended control: Assign a release owner and on-call approver for every production deployment and record them in the release record.
- Evidence: The workflow step in [.github/workflows/deploy.yml](.github/workflows/deploy.yml) only says “Notify deployment” and does not assign ownership or escalation routing.

## Weakness 5: Approval controls are weak and not explicit enough for production

- Issue: The repository guidance describes a production environment and approvals, but the workflow itself does not define an approval policy, required reviewer count, or release decision criteria.
- Operational risk: A deployment can be treated as routine rather than as a controlled production event.
- Release impact: Unauthorized or poorly reviewed changes can be released, increasing the chance of regressions and security issues.
- Recommended control: Require at least two reviewers for production releases and define explicit approval criteria such as reviewed changes, evidence of tests, and an approved rollback plan.
- Evidence: The lab guidance in [README.md](README.md) explicitly calls out the need for approval governance, but the workflow itself does not encode the approval decision logic.

## Weakness 6: Deployment visibility is limited

- Issue: The deployment workflow provides minimal operational visibility beyond simple log output. There is no structured release record, deployment identifier, or change tracking output for operations teams.
- Operational risk: Teams cannot quickly verify what version is live, when it was deployed, or what release is under investigation.
- Release impact: Troubleshooting and incident response become slower, especially during multi-change periods.
- Recommended control: Emit a release metadata record with version, commit SHA, deployment timestamp, and approver information to the deployment log and incident channel.
- Evidence: The deployment notification step in [.github/workflows/deploy.yml](.github/workflows/deploy.yml) only echoes generic success text and does not include a release record.

## Recommended Priority Order

1. Make deployment depend on successful CI validation.
2. Add health verification and rollback preparation.
3. Define release ownership and explicit production approval criteria.
4. Improve deployment visibility with release metadata and operational logging.
