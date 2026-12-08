# Agile Pipelines: 

## 1. Quick Definition

"Agile pipeline" is not one formal term. People use it for two closely related ideas:

1. **Agile delivery pipeline (CI/CD pipeline):** an automated sequence of steps that takes code from a developer's machine to production, in small, frequent, safe releases.
2. **Agile workflow pipeline:** the stages a piece of work moves through on a board (Backlog → In Progress → Review → Done).

In practice they fit together: the workflow decides *what* gets built, the CI/CD pipeline automates *how* it gets tested and shipped.

---

## 2. Background: What Is Agile?

- A way of building software in **short iterations** (sprints, usually 1-4 weeks).
- Values (Agile Manifesto): individuals and interactions, working software, customer collaboration, responding to change.
- Frameworks: Scrum, Kanban, XP (Extreme Programming), SAFe.
- Goal: deliver small pieces of working software often, get feedback, adjust.

Problem: if you release every sprint (or every day), manual building, testing and deploying becomes the bottleneck. **Pipelines remove that bottleneck.**

---

## 3. What Is a CI/CD Pipeline?

| Term | Meaning |
|------|---------|
| **CI** (Continuous Integration) | Developers merge code to a shared branch often (many times a day). Each merge automatically builds and tests. |
| **CD** (Continuous Delivery) | Every passing build is automatically prepared and *ready* to release; a human clicks "deploy". |
| **CD** (Continuous Deployment) | Every passing build is deployed to production *automatically*, no human click. |

---

## 4. Typical Pipeline Stages

```
Code → Commit → Build → Test → Package → Deploy (Staging) → Verify → Deploy (Prod) → Monitor
```

1. **Source / Commit:** developer pushes code to Git (GitHub, GitLab, Bitbucket). This triggers the pipeline.
2. **Build:** compile code, install dependencies, create artifacts.
3. **Automated tests:**
   - Unit tests (small pieces)
   - Integration tests (components together)
   - End-to-end / UI tests
   - Static analysis, linting, security scans (SAST, dependency checks)
4. **Package:** create a deployable artifact (Docker image, JAR, zip).
5. **Deploy to staging/test:** production-like environment.
6. **Acceptance / smoke tests:** confirm the deployed app really works.
7. **Deploy to production:** via rolling, blue-green or canary release.
8. **Monitor and feedback:** logs, metrics, alerts; feed findings back into the backlog.

If any stage fails, the pipeline **stops** and notifies the team ("fail fast").

---

## 5. What Pipelines Do (Responsibilities)

- Automate repetitive build, test and deploy work
- Enforce quality gates (tests must pass, coverage thresholds, security checks)
- Give fast feedback to developers (minutes, not days)
- Make releases consistent and repeatable
- Provide an audit trail (who changed what, when, and what was deployed)
- Allow quick rollback when something breaks

---

## 6. Why Agile Teams Use Them

1. **Speed:** frequent releases become practical.
2. **Quality:** bugs are caught early, when they are cheap to fix.
3. **Lower risk:** small changes are easier to test, review and roll back than big-bang releases.
4. **Fast feedback:** matches Agile's "inspect and adapt" principle.
5. **Less manual error:** no "it worked on my machine" or forgotten deployment steps.
6. **Collaboration:** one shared, visible process for devs, QA and ops (DevOps culture).
7. **Predictability:** releases stop being stressful events.
8. **Business value:** features reach users sooner, so feedback and revenue come sooner.

---

## 7. Agile Workflow Pipeline (Board View)

A Kanban/Scrum board is also called a pipeline of work:

```
Backlog → Ready → In Progress → Code Review → Testing → Done
```

- **WIP limits** stop too much work being in progress at once.
- Tracks **cycle time** (start to finish) and **lead time** (request to delivery).
- Tools: Jira, Trello, Azure Boards, GitHub Projects.

---

## 8. Example: Simple GitHub Actions Pipeline

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build

  deploy:
    needs: build-and-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy to production here"
```

---

## 9. Common Tools

| Category | Examples |
|----------|----------|
| CI/CD | GitHub Actions, GitLab CI, Jenkins, CircleCI, Azure DevOps, Bitbucket Pipelines |
| Containers | Docker, Kubernetes |
| Infrastructure as Code | Terraform, Ansible, CloudFormation |
| Testing | JUnit, pytest, Jest, Selenium, Cypress |
| Code quality / security | SonarQube, Snyk, Dependabot |
| Monitoring | Prometheus, Grafana, Datadog, Sentry |
| Work tracking | Jira, Trello, Azure Boards |

---

## 10. Best Practices

- Keep the pipeline **fast** (aim for under ~10 minutes for core feedback)
- Commit small and often; use short-lived branches or trunk-based development
- Automate everything repeatable; keep tests reliable (fix flaky tests)
- **Build once, deploy the same artifact** to every environment
- Keep environments as similar as possible (use containers and IaC)
- Store pipeline config in the repo ("pipeline as code")
- Never hard-code secrets; use a secrets manager
- Add monitoring and an easy rollback path
- Treat a broken pipeline as top priority

---

## 11. Common Pitfalls

- Slow, bloated pipelines that developers start ignoring
- Flaky tests that erode trust
- Too little test coverage ("green" but still buggy)
- Manual steps hidden in the process
- Pipeline owned by one person only
- Big, infrequent merges that defeat the purpose of CI

---

## 12. Key Terms Cheat Sheet

- **Artifact:** the built output ready to deploy
- **Quality gate:** a check that must pass to proceed
- **Trunk-based development:** everyone integrates into one main branch frequently
- **Blue-green deployment:** two identical environments; switch traffic to the new one
- **Canary release:** roll out to a small percentage of users first
- **Rollback:** revert to the previous working version
- **DevOps:** culture and practices uniting development and operations
- **DORA metrics:** deployment frequency, lead time for changes, change failure rate, time to restore service

---
More detail on each tool category

CI/CD tools run the pipeline.

Jenkins is the oldest and most flexible. It's self-hosted, uses a Jenkinsfile, and has thousands of plugins. It needs more maintenance.
GitHub Actions / GitLab CI / Bitbucket Pipelines are built into the code platform, so config lives next to your code and setup is easier.
CircleCI is a hosted CI service known for speed.
Azure DevOps is Microsoft's all-in-one suite (repos, pipelines, boards).

Containers package an app so it runs the same everywhere.

Docker packages your app and its dependencies into an image.
Kubernetes runs and scales many containers in production, restarting them if they crash.

Infrastructure as Code means servers and cloud setup are defined in files rather than clicked by hand.

Terraform creates cloud resources (servers, databases, networks).
Ansible configures machines and installs software.
CloudFormation is the AWS-specific equivalent of Terraform.

Testing tools check that the code works.

JUnit (Java) and pytest (Python) are for unit tests.
Jest is for JavaScript.
Selenium and Cypress drive a real browser to test the UI end to end. Cypress is newer and easier to use.

Code quality and security tools find problems automatically.

SonarQube flags bugs, code smells and duplication, and can block a merge if quality is too low.
Snyk and Dependabot find vulnerable libraries; Dependabot even opens PRs to upgrade them.

Monitoring tells you what's happening after release.

Prometheus collects metrics and Grafana shows them as dashboards.
Datadog is an all-in-one paid monitoring platform.
Sentry captures application errors with stack traces.

Work tracking tools manage the tickets.

Jira is the industry standard, with sprints, backlogs, boards and reports. It's powerful but heavy.
Trello is simple card boards, good for small teams.
Azure Boards is Microsoft's tracker, part of Azure DevOps.

## 13. One-Paragraph Summary

An agile pipeline is the automated route that carries code from commit to production through build, test, package and deploy stages, with quality checks at each step. Agile teams use it because they ship small changes frequently, and automation makes that fast, safe and repeatable while giving quick feedback so the team can keep improving.

---

## 14. Revision Questions

1. What is the difference between Continuous Delivery and Continuous Deployment?
2. Why does a pipeline "fail fast"?
3. Name four stages of a typical CI/CD pipeline.
4. How do pipelines support Agile principles?
5. What is a quality gate? Give two examples.
6. What is the difference between cycle time and lead time?
