# Deployment Workflow Diagram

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

## Failure Paths

```text
Code Commit
    ↓
Build Validation
    ├── Validation Failure ──> Stop Release
    └── Pass
            ↓
Release Approval
    ├── Approval Denied ──> Hold Release
    └── Approved
            ↓
Deployment Execution
    ├── Deployment Failure ──> Rollback Trigger
    └── Success
            ↓
Health Verification
    ├── Health Check Failure ──> Rollback Trigger
    └── Success
            ↓
Production Success
```

## Diagram Notes

- The release only advances after the build and approval checkpoints pass.
- Validation failures stop the release before production deployment.
- Deployment failures trigger rollback and incident handling.
- Health verification failures trigger recovery and service restoration.
- The workflow clearly separates forward movement from recovery paths.
