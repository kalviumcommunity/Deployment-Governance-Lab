# Controlled Deployment Workflow

This workflow defines the release movement process for the Checkout Service from code commit to production success.

## Release Movement Overview

```text
Code Commit
    ↓
Build Validation
    ↓
Release Approval
    ↓
Deployment Execution
    ↓
Health Verification
    ↓
Production Success
```

## 1. Build Validation Stage

### What gets validated
- Source code builds successfully.
- Unit and smoke tests pass.
- The deployment artifact is generated from the approved commit.
- Security and dependency checks finish without blocking issues.

### Who owns validation
- The CI engineer or platform engineer owns build and test validation.
- The service owner confirms that the release content matches the approved change request.

### What blocks release progression
- Build failure.
- Test failure.
- Security scan failure.
- Missing deployment artifact or release metadata.
- Unapproved change set for production.

## 2. Release Approval Stage

### Who approves
- The service owner approves the business readiness of the change.
- The release manager approves the production deployment window.
- A second reviewer is required for production releases.

### Approval criteria
- The change has passed CI validation.
- The release notes and rollback plan are attached.
- The deployment window is approved.
- The change has been reviewed and is consistent with the release scope.

### Escalation process
- If approval is not received within the agreed window, escalate to the engineering manager or on-call lead.
- If a critical production issue is active, pause the release until incident review is complete.

## 3. Deployment Execution Stage

### Deployment sequence
1. Tag the approved commit with a release version.
2. Promote the validated artifact to the production deployment path.
3. Execute the deployment workflow in a controlled production environment.
4. Record the deployment ID, commit SHA, timestamp, and release owner.

### Release ownership
- The release manager owns the deployment schedule.
- The deployment engineer executes the release steps.
- The service owner remains responsible for service health and customer impact during the release window.

### Production release procedure
- Deploy during the approved release window.
- Restrict production deployment to the protected main branch.
- Use environment-scoped secrets and approval gates.
- Pause the deployment if health checks fail or monitoring detects an anomaly.

## 4. Health Verification Stage

### Verification checks
- Confirm the application responds successfully on the /health endpoint.
- Verify the /info endpoint returns the expected environment and version metadata.
- Check error rate, latency, and log volume for the first few minutes after deployment.
- Validate that key user flows continue to work.

### Success criteria
- Health check returns 200 OK.
- Error rate stays within the agreed threshold.
- No critical alert is active.
- The release is stable for the required observation period.

### Monitoring requirements
- Monitor application logs, deployment events, and service metrics during the verification window.
- Notify the release owner and on-call team immediately if alerts trigger.

## 5. Recovery Stage

### Failure handling process
- If the deployment fails, stop the release immediately.
- If health verification fails, begin rollback planning.
- If customer impact is observed, declare an incident and engage the incident commander.

### Rollback trigger conditions
- Health checks fail after deployment.
- Error rate or latency exceeds the accepted threshold.
- Critical alerts fire.
- Application behaves unexpectedly after the new release.

### Incident ownership
- The incident commander owns coordination.
- The service owner confirms user impact and recovery status.
- The release manager oversees rollback execution and communication.

## Release Completion Criteria

A release is complete only when:
- The deployment has passed health verification.
- Monitoring remains stable.
- The release owner has recorded the outcome.
- Any required follow-up tasks are assigned.
