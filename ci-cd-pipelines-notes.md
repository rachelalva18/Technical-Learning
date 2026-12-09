# CI/CD Pipelines: Study Notes

## 1. What Is CI/CD?

**CI/CD** = **Continuous Integration** + **Continuous Delivery / Deployment**.

It is a set of practices and automation that moves code from a developer's laptop to users quickly, safely and repeatably.

| Term | Meaning |
|------|---------|
| **CI: Continuous Integration** | Developers merge code into a shared branch frequently. Every merge automatically triggers a build and tests. |
| **CD: Continuous Delivery** | Every change that passes the pipeline is *ready* to deploy. A human approves the final release. |
| **CD: Continuous Deployment** | Every change that passes is deployed to production *automatically*, with no manual approval. |

---

## 2. The Problem It Solves

**Before CI/CD:**
- Developers worked alone for weeks, then merged everything at once ("merge hell")
- Builds and tests were manual and slow
- Releases were rare, risky, late-night events
- Bugs were found late, when they were expensive to fix
- "It works on my machine" was a common excuse

**With CI/CD:**
- Small changes are merged and verified many times a day
- Automation does the building, testing and deploying
- Problems are found within minutes
- Releases become boring and routine

---

## 3. Continuous Integration (CI) in Detail

**Flow:**
1. Developer creates a branch and writes code.
2. Developer opens a pull request (PR).
3. The CI server automatically:
   - checks out the code
   - installs dependencies
   - compiles/builds
   - runs linting and static analysis
   - runs unit and integration tests
   - reports pass/fail on the PR
4. A teammate reviews the code. If CI is green and the review is approved, it is merged.
5. After merge, CI runs again on the main branch.

**CI rules of thumb:**
- Merge to main at least daily
- Keep the main branch always working ("green")
- Fix a broken build immediately
- Keep the build fast

**Benefit:** integration bugs show up while the change is small and fresh in the developer's mind.

---

## 4. Continuous Delivery vs Continuous Deployment

```
                 Continuous Integration
        ┌───────────────────────────────────┐
Commit → Build → Unit tests → Integration tests
        └───────────────────────────────────┘
                              ↓
                 Continuous Delivery
   Package → Deploy to Staging → Acceptance tests
                              ↓
                  [ Manual approval ]   ← Continuous Delivery stops here
                              ↓
          Deploy to Production            ← Continuous Deployment skips the approval
```

| | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Production release | Manual click/approval | Fully automatic |
| Best for | Regulated industries, teams wanting control | Mature teams with strong automated tests |
| Needs | Good automated tests | Excellent tests, monitoring, fast rollback |

---

## 5. Stages of a Full Pipeline

### 5.1 Source
- Code lives in Git (GitHub, GitLab, Bitbucket).
- Triggers: push, pull request, tag, schedule, manual run.

### 5.2 Build
- Install dependencies, compile code, bundle assets.
- Produce an **artifact** (JAR, wheel, npm package, Docker image).
- Cache dependencies to speed things up.

### 5.3 Test
Run from fastest to slowest:
1. **Unit tests:** single functions/classes, run in seconds.
2. **Integration tests:** modules, databases and APIs together.
3. **End-to-end (E2E) tests:** simulate real user flows in a browser.
4. **Performance/load tests:** check speed under traffic.
5. **Security scans:** SAST (code), dependency scanning, container image scanning, secret detection.
6. **Code quality checks:** linting, formatting, coverage thresholds.

This ordering is called the **test pyramid**: many unit tests, fewer integration tests, very few E2E tests.

### 5.4 Package / Publish
- Version the artifact (e.g. `1.4.2` or the git SHA).
- Push it to a registry (Docker Hub, ECR, Artifactory, Nexus).

### 5.5 Deploy
- Deploy to **dev → staging/QA → production**.
- Config and secrets differ per environment; the artifact stays the same.

### 5.6 Verify
- Smoke tests: does the app start and respond?
- Health checks and automated acceptance tests.

### 5.7 Monitor and Feedback
- Logs, metrics, tracing, alerts.
- Findings feed back into the backlog.

---

## 6. Deployment Strategies

| Strategy | How it works | Pros | Cons |
|----------|--------------|------|------|
| **Recreate** | Stop old, start new | Simple | Downtime |
| **Rolling** | Replace instances a few at a time | No downtime | Two versions run at once briefly |
| **Blue-Green** | Two identical environments; switch traffic to the new one | Instant rollback | Double the infrastructure |
| **Canary** | Send a small % of users to the new version first | Low risk, real-world validation | More complex |
| **Feature flags** | Deploy code switched off, enable it later | Decouples deploy from release | Flags must be cleaned up |

---

## 7. Pipeline as Code

The pipeline is defined in a file stored with the source code, so it is versioned, reviewed and reproducible.

| Tool | Config file |
|------|-------------|
| Jenkins | `Jenkinsfile` |
| GitHub Actions | `.github/workflows/*.yml` |
| GitLab CI | `.gitlab-ci.yml` |
| Bitbucket Pipelines | `bitbucket-pipelines.yml` |
| CircleCI | `.circleci/config.yml` |
| Azure DevOps | `azure-pipelines.yml` |

### Example: Jenkinsfile

```groovy
pipeline {
  agent any
  stages {
    stage('Build') {
      steps { sh 'npm ci && npm run build' }
    }
    stage('Test') {
      steps { sh 'npm test' }
    }
    stage('Package') {
      steps { sh 'docker build -t myapp:${BUILD_NUMBER} .' }
    }
    stage('Deploy to Staging') {
      steps { sh './deploy.sh staging' }
    }
    stage('Approval') {
      steps { input message: 'Deploy to production?' }
    }
    stage('Deploy to Production') {
      steps { sh './deploy.sh production' }
    }
  }
  post {
    failure { echo 'Pipeline failed, notify the team' }
  }
}
```

### Example: GitHub Actions

```yaml
name: CI/CD
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
```

---

## 8. Key Concepts

- **Trigger:** the event that starts a pipeline (push, PR, schedule).
- **Stage / Job / Step:** a stage contains jobs; a job contains steps (commands).
- **Runner / Agent:** the machine that executes the job.
- **Artifact:** the output of a build, stored and reused later.
- **Quality gate:** a rule that must pass to continue (e.g. coverage above 80%).
- **Environment:** dev, staging, production.
- **Secrets:** passwords and API keys stored securely, never in code.
- **Parallelism:** run independent jobs at the same time to save time.
- **Caching:** reuse dependencies between runs.
- **Rollback:** return to the last good version.
- **Idempotent:** running a deployment twice gives the same result.

---

## 9. Benefits

- Faster releases and shorter lead time
- Higher quality through constant automated testing
- Lower risk (small changes, easy rollback)
- Quick feedback to developers
- Consistent, repeatable, auditable releases
- Less manual toil, so more time for real work
- Better collaboration between development, QA and operations

---

## 10. Challenges and Pitfalls

- Slow pipelines (developers stop waiting for them)
- Flaky tests that fail randomly
- Weak test coverage that gives false confidence
- Secrets leaked in logs or code
- Environments that differ ("works in staging, fails in prod")
- Manual steps hiding inside "automated" releases
- Over-complex pipelines only one person understands
- Database changes (migrations) not handled safely

---

## 11. Best Practices

1. Commit small and often; keep branches short-lived.
2. Keep the main branch always releasable.
3. Build once, deploy the same artifact everywhere.
4. Fail fast: run quick checks first.
5. Automate tests at every level (follow the test pyramid).
6. Keep the pipeline under about 10 minutes for core feedback.
7. Use pipeline as code and review changes to it.
8. Use a secrets manager; never commit credentials.
9. Match environments using containers and Infrastructure as Code.
10. Add monitoring, alerts and a one-click rollback.
11. Track DORA metrics and keep improving.

---

## 12. DORA Metrics (How to Measure Success)

| Metric | Question it answers |
|--------|---------------------|
| **Deployment frequency** | How often do we release? |
| **Lead time for changes** | How long from commit to production? |
| **Change failure rate** | What % of releases cause problems? |
| **Time to restore service** | How fast do we recover from failure? |

---

## 13. Related Practices

- **DevOps:** culture of shared ownership between development and operations.
- **DevSecOps:** security built into the pipeline.
- **GitOps:** Git is the source of truth for infrastructure and deployments (e.g. Argo CD, Flux).
- **Infrastructure as Code:** Terraform, Ansible, CloudFormation.
- **Trunk-based development:** everyone integrates into one main branch frequently.

---

## 14. Tools Overview

| Category | Tools |
|----------|-------|
| CI/CD servers | Jenkins, GitHub Actions, GitLab CI, CircleCI, Azure DevOps, Bitbucket Pipelines |
| Containers | Docker, Kubernetes |
| Artifact registries | Docker Hub, AWS ECR, JFrog Artifactory, Nexus |
| Testing | JUnit, pytest, Jest, Selenium, Cypress |
| Quality / security | SonarQube, Snyk, Dependabot, Trivy |
| Deployment / GitOps | Argo CD, Flux, Helm |
| Monitoring | Prometheus, Grafana, Datadog, Sentry |

---

## 15. Typical Real-World Flow (Jira + Bitbucket + Jenkins)

```
Jira ticket
   ↓
Create branch → write code → push to Bitbucket
   ↓
Open pull request → Jenkins runs build + tests automatically
   ↓
Teammate reviews and approves → merge to main
   ↓
Jenkins builds artifact → deploys to QA/staging
   ↓
QA tests (automated + manual)
   ↓
Approval → deploy to production
   ↓
Monitor → feedback to Jira
```

---

## 16. One-Paragraph Summary

CI/CD is the practice of automatically building, testing and releasing software every time code changes. Continuous Integration merges and verifies code frequently so problems surface early. Continuous Delivery keeps every passing build ready for release, and Continuous Deployment goes further by releasing it automatically. Together they make delivery faster, safer and more predictable.

---

## 17. Revision Questions

1. What does CI stand for and what problem does it solve?
2. Explain the difference between Continuous Delivery and Continuous Deployment.
3. List the main stages of a CI/CD pipeline in order.
4. What is the test pyramid?
5. What is "pipeline as code"? Name two config files.
6. Compare blue-green and canary deployments.
7. What are DORA metrics?
8. Why should you build an artifact once and deploy it everywhere?
9. Name three common pipeline pitfalls and how to avoid them.
