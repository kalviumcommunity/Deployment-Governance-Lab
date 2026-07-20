# Rollback Playbook

This playbook defines how the team responds when a production deployment fails or causes service degradation.

## 1. Immediate Rollback Procedure

### Trigger conditions
- The health endpoint fails after deployment.
- Error rate rises above the agreed threshold.
- Critical monitoring alerts fire.
- The deployment step itself fails or the production workflow is interrupted.

### First actions
1. Stop further deployment steps and mark the release as failed.
2. Notify the incident commander and on-call engineer.
3. Confirm the current production version and the prior known-good version.
4. Initiate rollback to the last stable release.

### Decision owner
- The incident commander makes the rollback decision.
- The release manager coordinates execution.
- The service owner confirms when service recovery is complete.

### What happened
A deployment did not meet the health or stability expectations after release.

### How engineers respond
They halt the rollout, restore the previous known-good version, and validate that the service is healthy again before reopening traffic or continuing work.

### How service is restored
The prior stable deployment is reactivated, health checks are re-run, and monitoring is observed until the service is stable.

## 2. Partial Failure Procedure

### Detection method
- Synthetic checks or health probes detect a partial or degraded response.
- Monitoring dashboards show elevated latency, failed requests, or unusual error signatures.

### Containment strategy
- Disable the new feature path or feature flag if available.
- Keep the service online while routing around the failing component.
- Prevent additional traffic from entering the failing path until the issue is understood.

### Recovery path
1. Isolate the failed function or traffic path.
2. Restore the last known-good configuration.
3. Re-run health checks and verify that the failure condition has cleared.
4. Reassess whether the release should continue or be rolled back.

### What happened
Only part of the deployed functionality failed, but the service remained partially available.

### How engineers respond
They contain the issue, minimize customer impact, and restore the last stable behavior while preserving the rest of the service.

### How service is restored
The service resumes normal function after the failing component is disabled or reverted and the monitoring checks return to normal.

## 3. Full Deployment Failure Procedure

### Escalation process
- Page the on-call engineer and incident commander immediately.
- Inform the service owner and release manager.
- Open an incident channel for coordination and status updates.

### Communication steps
1. Announce that a production deployment has failed.
2. Share the current impact, the recovery status, and the rollback action.
3. Update stakeholders when the rollback is complete and service health is restored.

### Recovery workflow
1. Stop the release and declare the deployment failed.
2. Roll back to the previous deployment artifact.
3. Validate service health, logs, and customer-facing behavior.
4. Document the incident, root cause, and preventive actions.

### What happened
The deployment caused a broad outage or a complete service failure.

### How engineers respond
They activate incident response, initiate rollback immediately, and coordinate communication until the service is functional again.

### How service is restored
The previous stable version is restored, health checks pass, and the incident is closed only after the team confirms that the system is stable and monitoring is normal.
