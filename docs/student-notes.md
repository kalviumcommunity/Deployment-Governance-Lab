# Student Audit Notes

Use this file to document your governance audit findings.

## Task 1: Audit Findings

### Weakness 1: Deployments could run from any branch

**Location (file + line number or GitHub setting path):**
```
.github/workflows/deploy.yml
on.push.branches: ['*']
```

**Evidence:**
```
push:
  branches:
    - '*'
```

**Risk:**
- Untested or experimental code from feature branches could reach production.
- This increases the chance of unstable releases and accidental rollout of incomplete changes.

**Root Cause:**
- The workflow was configured to trigger on any branch, which is convenient but unsafe for production delivery.

**Recommended Fix:**
- Restrict production deployments to protected branches such as `main` (or `release/*`).

---

### Weakness 2: Production deployment had no environment gate

**Location:**
```
.github/workflows/deploy.yml
```

**Evidence:**
```
jobs:
  deploy:
    runs-on: ubuntu-latest
```

**Risk:**
- Without an explicit environment, GitHub cannot enforce production-specific approval controls.
- This makes it easier for a deployment to proceed without human review.

**Root Cause:**
- The workflow did not declare an environment, so GitHub treated it as a generic workflow run.

**Recommended Fix:**
- Set `environment: production` so the environment protection rules can apply.

---

### Weakness 3: Production secrets were not scoped to an environment

**Location:**
```
.github/workflows/deploy.yml
```

**Evidence:**
```
DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
DATABASE_URL: ${{ secrets.DATABASE_URL }}
API_TOKEN: ${{ secrets.API_TOKEN }}
```

**Risk:**
- Repository-level secrets are visible to any workflow running in the repo, not just protected production deployments.
- This expands the blast radius if a lower-trust workflow or contributor is compromised.

**Root Cause:**
- The workflow referenced repository secrets without binding them to a protected environment.

**Recommended Fix:**
- Move those secrets to the `production` environment and reference them as environment-scoped secrets.

---

### Weakness 4: Production deployments had no required approval

**Location:**
```
GitHub Settings → Environments → production
```

**Evidence:**
- No production environment existed initially, so there was no required reviewer or approval gate.

**Risk:**
- Unauthorized or unreviewed releases could be executed directly from the workflow.
- This increases the chance of accidental or malicious production changes.

**Root Cause:**
- The repository shipped without an environment protection policy for production.

**Recommended Fix:**
- Create a `production` environment with required reviewers and a manual approval step.

---

### Weakness 5: No branch protection rule on main

**Location:**
```
GitHub Settings → Branches
```

**Evidence:**
- No branch protection rule was present for `main` before hardening.

**Risk:**
- The default branch could be pushed to directly, weakening the release path and bypassing review controls.

**Root Cause:**
- Branch protection was not configured in the repository settings.

**Recommended Fix:**
- Add branch protection to `main` with required pull request reviews and status checks.

---

## Task 2: Configuration Actions

Record what you configured:

- [x] Created production environment in GitHub
- [x] Added branch protection: only `main` can deploy
- [x] Added required reviewers: 1
- [x] Added wait timer: 60 seconds
- [x] Created environment secrets:
  - [x] DEPLOY_KEY
  - [x] DATABASE_URL
  - [x] API_TOKEN
- [x] Updated `.github/workflows/deploy.yml` with `environment: production`

### Configuration Checklist

**GitHub Settings → Environments → production:**

- [x] Environment name is "production"
- [x] Branch protection is enabled
- [x] Only "main" branch is allowed
- [x] Required reviewers: minimum 1
- [x] Wait timer: 60 seconds
- [x] Environment secrets are configured

**Workflow file `.github/workflows/deploy.yml`:**

- [x] Job includes `environment: production`
- [x] Deployment only triggers on `push: branches: [main]`
- [x] Secrets are referenced correctly

**Location:**
```

```

**Evidence:**
```

```

**Risk:**


**Root Cause:**


**Recommended Fix:**

---

### Weakness 3: [Title]

**Location:**
```

```

**Evidence:**
```

```

**Risk:**


**Root Cause:**


**Recommended Fix:**

---

### Weakness 4: [Title]

**Location:**
```

```

**Evidence:**
```

```

**Risk:**


**Root Cause:**


**Recommended Fix:**

---

### Weakness 5: [Title]

**Location:**
```

```

**Evidence:**
```

```

**Risk:**


**Root Cause:**


**Recommended Fix:**

---

### Weakness 6: [Title]

**Location:**
```

```

**Evidence:**
```

```

**Risk:**


**Root Cause:**


**Recommended Fix:**

---

### Weakness 7: [Title]

**Location:**
```

```

**Evidence:**
```

```

**Risk:**


**Root Cause:**


**Recommended Fix:**

---

## Task 2: Configuration Actions

Record what you configured:

- [ ] Created production environment in GitHub
- [ ] Added branch protection: only `main` can deploy
- [ ] Added required reviewers: ___ (number)
- [ ] Added wait timer: ___ seconds
- [ ] Created environment secrets:
  - [ ] DEPLOY_KEY
  - [ ] DATABASE_URL
  - [ ] API_TOKEN
- [ ] Updated `.github/workflows/deploy.yml` with `environment: production`

### Configuration Checklist

**GitHub Settings → Environments → production:**

- [ ] Environment name is "production"
- [ ] Branch protection is enabled
- [ ] Only "main" branch is allowed
- [ ] Required reviewers: minimum 2
- [ ] Wait timer: 60 seconds
- [ ] Environment secrets are configured

**Workflow file `.github/workflows/deploy.yml`:**

- [ ] Job includes `environment: production`
- [ ] Deployment only triggers on `push: branches: [main]`
- [ ] Secrets are referenced correctly

---

## Task 3: Validation Evidence

### Deployment Trigger

**How I triggered the deployment:**
```
[Describe what change you made and how you pushed it]
```

**Workflow Run ID:**
```
[Paste the workflow run ID from GitHub Actions]
```

### Approval Step Captured

**Screenshot or description of workflow pause:**
```
[Describe what you saw when the workflow paused at the approval step]
```

**Reviewers shown:**
- Reviewer 1: _______________
- Reviewer 2: _______________

**Approval timestamp:** _______________

### Deployment Completion

**Wait timer duration:** ___ seconds

**Workflow completed successfully:**  ☐ Yes  ☐ No

**Final deployment status:**
```
[Copy the final job status from GitHub Actions logs]
```

---

## Summary

### Total Weaknesses Found

- [ ] 1 weakness
- [ ] 2 weaknesses
- [ ] 3 weaknesses
- [ ] 4 weaknesses
- [ ] 5 weaknesses
- [ ] 6 weaknesses
- [ ] 7+ weaknesses

### Configuration Completion

- [ ] 0–25% complete
- [ ] 25–50% complete
- [ ] 50–75% complete
- [ ] 75–100% complete

### Validation Status

- [ ] Workflow pauses at approval ✓
- [ ] Reviewers notified ✓
- [ ] Wait timer enforced ✓
- [ ] Deployment proceeds after approval ✓

---

## Reflection

**What was the most critical weakness you found?**

```

```

**Which fix was most important to implement?**

```

```

**What surprised you about deployment governance?**

```

```

**How would you apply this to a real production system?**

```

```

---

## Questions for Your Instructor

List any questions that came up during the lab:

1. 

2. 

3. 

