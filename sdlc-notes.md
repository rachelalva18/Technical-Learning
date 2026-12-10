# Software Development Life Cycle (SDLC): Study Notes

## 1. What Is SDLC?

The **Software Development Life Cycle (SDLC)** is a structured process that describes how software is **planned, built, tested, deployed and maintained**. It gives teams a roadmap so software is delivered with good quality, on time and within budget.

**Goals:**
- Deliver software that meets user and business needs
- Control cost, time and risk
- Improve quality and reliability
- Make work predictable and repeatable
- Improve communication between stakeholders, developers, testers and operations

---

## 2. The Phases of SDLC

```
Planning → Requirements → Design → Development → Testing → Deployment → Maintenance
     ↑                                                                      │
     └──────────────────────── feedback and new needs ──────────────────────┘
```

### Phase 1: Planning
- Define the **vision, scope and objectives**
- Feasibility study: technical, economic, operational, legal, schedule
- Estimate cost, effort, timeline and resources
- Identify risks and assumptions
- Choose the methodology (Waterfall, Agile, etc.)
- **Output:** project plan, feasibility report, risk register

### Phase 2: Requirements Analysis
- Gather requirements from users, customers, business and regulators
- Techniques: interviews, workshops, surveys, observation, prototypes, user stories
- Separate:
  - **Functional requirements:** what the system must do (e.g. "user can reset password")
  - **Non-functional requirements:** how well it must do it (performance, security, scalability, usability, availability, compliance)
- Prioritize (e.g. MoSCoW: Must, Should, Could, Won't)
- **Output:** SRS (Software Requirements Specification), user stories, use cases, acceptance criteria

### Phase 3: Design
- **High-level design (HLD):** architecture, major components, tech stack, data flow, integrations, deployment model
- **Low-level design (LLD):** modules, classes, APIs, database schema, algorithms
- UI/UX design: wireframes, mockups, prototypes
- Security and scalability design, threat modeling
- Common architectures: monolith, layered, microservices, event-driven, serverless
- **Output:** design documents, architecture diagrams, ER diagrams, API contracts, UI designs

### Phase 4: Development (Implementation)
- Developers write code according to the design
- Practices: coding standards, version control (Git), code reviews, pair programming, unit testing, branching strategy
- Build automation and continuous integration
- **Output:** working source code, builds, unit tests, technical documentation

### Phase 5: Testing
- Verify that the software works and meets requirements
- Levels of testing:
  - **Unit testing:** individual functions/classes
  - **Integration testing:** modules together
  - **System testing:** the whole application
  - **Acceptance testing (UAT):** users or business confirm it meets needs
- Types of testing: functional, regression, performance/load, security, usability, compatibility, accessibility
- Bugs are logged, fixed, retested
- **Output:** test plan, test cases, test reports, bug reports, sign-off

### Phase 6: Deployment
- Release to production (or to users)
- Approaches: big-bang, phased, rolling, blue-green, canary
- Includes configuration, data migration, release notes, training, rollback plan
- **Output:** live system, release documentation

### Phase 7: Maintenance and Operations
- Fix defects, apply patches, improve performance
- Add enhancements and new features
- Monitor, support users, handle incidents
- Types of maintenance:
  - **Corrective:** fix bugs
  - **Adaptive:** adjust to new environments (OS, regulations)
  - **Perfective:** improve features and performance
  - **Preventive:** reduce future problems (refactoring, upgrades)
- **Output:** patches, updates, incident reports, new backlog items

---

## 3. SDLC Models (Methodologies)

### 3.1 Waterfall
Linear, each phase finishes before the next starts.

```
Requirements → Design → Implementation → Testing → Deployment → Maintenance
```

| Pros | Cons |
|---|---|
| Simple and easy to manage | Hard to change requirements |
| Clear milestones and documentation | Testing and feedback come late |
| Works for stable, well-understood needs | Risky for complex or evolving projects |

**Use when:** requirements are fixed and clear (regulated, safety-critical, fixed-contract projects).

### 3.2 V-Model (Verification and Validation)
Waterfall where **each development phase has a matching test phase**.

| Development | Matching test |
|---|---|
| Requirements | Acceptance testing |
| System design | System testing |
| Architecture design | Integration testing |
| Module design | Unit testing |

**Use when:** high reliability is needed (medical, automotive, aerospace).

### 3.3 Iterative and Incremental
Build the system in repeated cycles, adding functionality each time.
- **Iterative:** refine the whole system over cycles.
- **Incremental:** deliver the system piece by piece.

### 3.4 Spiral
Iterative with strong **risk analysis** in each loop: plan → risk analysis → build → evaluate.

**Use when:** large, expensive, high-risk projects.

### 3.5 Agile
Short iterations (sprints), continuous feedback, adaptive planning, working software delivered frequently.
- Frameworks: **Scrum, Kanban, XP, SAFe**
- Values: individuals and interactions, working software, customer collaboration, responding to change

| Pros | Cons |
|---|---|
| Handles changing requirements | Less predictable scope and cost |
| Early and frequent delivery | Needs engaged customers and a disciplined team |
| Continuous feedback | Documentation can be thin if neglected |

(See your Agile and CI/CD notes.)

### 3.6 DevOps
Extends Agile across **development and operations**: automation, CI/CD, infrastructure as code, monitoring and shared ownership. Aims for fast, reliable, continuous delivery.

### 3.7 Lean
Eliminate waste, deliver value quickly, amplify learning, decide late and deliver fast.

### 3.8 RAD / Prototype Model
Rapid prototyping and user feedback to refine requirements early.

### 3.9 Big Bang
Little planning; build and see. Only suitable for tiny or experimental projects.

---

## 4. Model Comparison

| Model | Flexibility | Customer involvement | Delivery | Risk handling | Best for |
|---|---|---|---|---|---|
| **Waterfall** | Low | Low (start and end) | One final delivery | Weak, late discovery | Fixed, well-known requirements |
| **V-Model** | Low | Low | One final delivery | Testing planned early | Safety-critical systems |
| **Iterative / Incremental** | Medium | Medium | Multiple releases | Moderate | Growing systems |
| **Spiral** | Medium | Medium | Per loop | Strong | Large, risky projects |
| **Agile** | High | High, continuous | Frequent, small | Strong via short feedback loops | Evolving requirements |
| **DevOps** | High | High | Continuous | Strong via automation and monitoring | Cloud, web, product teams |

---

## 5. Roles in SDLC

| Role | Responsibility |
|---|---|
| **Stakeholders / Sponsor** | Fund and set business goals |
| **Product Owner / Business Analyst** | Define and prioritize requirements |
| **Project / Scrum Master / Delivery Manager** | Plan, coordinate, remove blockers |
| **Architect** | Design the technical solution |
| **UI/UX Designer** | Design user experience |
| **Developers** | Build the software |
| **QA / Testers** | Verify quality |
| **DevOps / SRE / Release Engineer** | Build pipelines, deploy, operate |
| **Security team** | Assess and reduce security risk |
| **Support / Operations** | Run the system and help users |
| **End users** | Use it and give feedback |

---

## 6. Key Artifacts (Documents and Outputs)

| Phase | Typical artifacts |
|---|---|
| Planning | Project charter, feasibility study, roadmap, risk register |
| Requirements | SRS/BRD, user stories, use cases, acceptance criteria, traceability matrix |
| Design | HLD/LLD, architecture diagrams, ER/UML diagrams, API specs, wireframes |
| Development | Source code, unit tests, code review records, build scripts |
| Testing | Test strategy, test plan, test cases, defect reports, test summary |
| Deployment | Release notes, deployment guide, rollback plan, runbook |
| Maintenance | Incident reports, change requests, patch notes, updated backlog |

---

## 7. Quality Practices Across the Cycle

- **Requirements traceability:** link each requirement to design, code and tests.
- **Version control:** Git with branching strategy (feature branches, trunk-based).
- **Code review and pull requests.**
- **Static analysis and linting.**
- **Automated testing** at multiple levels (test pyramid).
- **Continuous Integration / Continuous Delivery** (your CI/CD notes).
- **Definition of Ready and Definition of Done** to avoid unclear work.
- **Configuration and release management.**
- **Risk management** throughout.
- **Metrics:** defect density, escaped defects, velocity, lead time, cycle time, change failure rate, code coverage, MTTR.

---

## 8. Security in SDLC (Secure SDLC / DevSecOps)

Add security to **every phase** ("shift left"):

| Phase | Security activity |
|---|---|
| Requirements | Security and compliance requirements, abuse cases |
| Design | Threat modeling, secure architecture, least privilege |
| Development | Secure coding standards, secret management, SAST, dependency scanning |
| Testing | DAST, penetration testing, vulnerability scanning |
| Deployment | Hardened configs, secrets in vaults, container image scanning |
| Maintenance | Patch management, monitoring, incident response |

Common frameworks: OWASP Top 10, OWASP SAMM, NIST SSDF, Microsoft SDL.

---

## 9. Where the Tools Fit (Ties Back to Jira, Bitbucket, Jenkins)

| Phase | Typical tools |
|---|---|
| Planning / requirements | Jira, Confluence, Azure Boards, Trello, Miro |
| Design | Figma, draw.io, Lucidchart, UML tools |
| Development | Git (GitHub, GitLab, Bitbucket), IDEs, code review tools |
| Build / CI | Jenkins, GitHub Actions, GitLab CI, Bitbucket Pipelines |
| Testing | JUnit, pytest, Jest, Selenium, Cypress, Postman, JMeter |
| Quality / security | SonarQube, Snyk, Dependabot, Trivy |
| Deployment | Docker, Kubernetes, Terraform, Ansible, Argo CD |
| Monitoring / ops | Prometheus, Grafana, Datadog, Sentry, Splunk, PagerDuty |

Example flow your team probably uses:

```
Jira ticket → branch in Bitbucket → pull request → review/approval → merge
   → Jenkins build + tests → deploy to QA → QA testing → release → monitor → new tickets
```

That is the SDLC running in an Agile + CI/CD way.

---

## 10. SDLC and Agile: Are They the Same?

No. **SDLC is the overall set of phases software goes through.** Agile is **one way of running** those phases.

- **Waterfall:** each phase happens once, in order.
- **Agile:** all phases happen repeatedly inside each short sprint (a mini SDLC every 1-4 weeks).

```
Agile sprint:  Plan → Design → Code → Test → Review/Release → (repeat)
```

---

## 11. SDLC for Data/ML and AI Projects (Ties to Your Other Notes)

ML and AI projects follow an SDLC-like cycle with extra steps:

```
Problem definition → Data collection → Data cleaning/labeling → Feature engineering
→ Model training → Evaluation → Deployment (MLOps) → Monitoring → Retraining
```

Differences from classic software:
- **Data is a first-class artifact** (versioning, quality, drift).
- Behavior is **probabilistic**, so testing relies on evaluation metrics and eval sets.
- Models **degrade over time**, so monitoring and retraining are essential.
- For **LLM and agentic systems**: prompts, tools, guardrails and evals are versioned and tested like code.

---

## 12. Benefits of Following an SDLC

- Clear structure, roles and expectations
- Better cost, schedule and scope control
- Higher quality through planned testing and reviews
- Early risk identification
- Better communication and documentation
- Easier maintenance and onboarding
- Measurable progress and accountability

---

## 13. Common Problems and How to Avoid Them

| Problem | Cause | Mitigation |
|---|---|---|
| Scope creep | Uncontrolled new requirements | Change control, prioritized backlog |
| Unclear requirements | Poor stakeholder communication | Workshops, prototypes, user stories, acceptance criteria |
| Late defect discovery | Testing at the end | Shift-left testing, CI, test automation |
| Missed deadlines | Poor estimation | Iterative planning, smaller increments, track velocity |
| Technical debt | Rushed code, no refactoring | Code reviews, refactoring time, quality gates |
| Poor communication | Silos between dev, QA, ops | Cross-functional teams, DevOps culture |
| Security gaps | Security added last | Secure SDLC, threat modeling |
| Documentation gaps | Treated as optional | Docs as part of Definition of Done |
| Failed deployments | Manual, untested releases | Automated pipelines, staging, rollback plans |
| Ignoring maintenance cost | Focus only on launch | Plan for support and monitoring from the start |

---

## 14. Choosing a Model: Quick Guide

| Situation | Suggested model |
|---|---|
| Requirements fixed, contract-driven, heavily regulated | Waterfall / V-Model |
| Safety-critical, strict verification | V-Model |
| Large, high-risk, costly project | Spiral |
| Requirements evolve, need fast feedback | Agile (Scrum/Kanban) |
| Product with continuous releases, cloud-native | Agile + DevOps / CI/CD |
| Ongoing support and operations work | Kanban |
| Experiment or prototype | Rapid prototyping |

Many organizations use a **hybrid** (for example, Waterfall-style planning for hardware plus Agile for software).

---

## 15. One-Paragraph Summary

The SDLC is the structured journey software takes from idea to retirement: plan, gather requirements, design, develop, test, deploy and maintain. Different models arrange these phases differently: Waterfall runs them once in sequence, while Agile and DevOps repeat them in short cycles with continuous feedback and automation. Strong SDLC practice adds traceability, code review, automated testing, security from the start, and monitoring after release so software stays reliable and keeps meeting user needs.

---

## 16. Revision Questions

1. Name the phases of the SDLC and give one output of each.
2. What is the difference between functional and non-functional requirements?
3. Compare Waterfall and Agile with their pros and cons.
4. Why is the V-Model good for safety-critical software?
5. What does the Spiral model emphasize?
6. What are the four types of software maintenance?
7. Explain the different levels of testing.
8. What does "shift left" mean in testing and security?
9. How does CI/CD fit into the SDLC?
10. How is an Agile sprint a "mini SDLC"?
11. How does the lifecycle of an ML or LLM project differ from classic software?
12. Map your team's workflow (Jira → Bitbucket → Jenkins → QA) onto the SDLC phases.
