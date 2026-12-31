# Roadmap

AndesOps aims to help engineers understand the potential operational impact of infrastructure changes before deployment. The initial scope is intentionally narrow. Milestones below are goals, not commitments or claims of completed functionality.

## Phase 1 — Offline change analysis

- [ ] Validate Terraform plan JSON input and handle unsupported or incomplete plans explicitly.
- [ ] Classify resource creation, updates, deletion and replacement.
- [ ] Produce deterministic summaries and distinguish missing evidence from confirmed findings.
- [ ] Verify behavior using synthetic fixtures and plans generated in authorized lab environments.
- [ ] Review security, licensing and public release readiness.

**Exit criteria:** repeatable tests, documented input limits and error behavior, verified example plans, and an explicit decision on first public release.

## Phase 2 — Dependency-aware impact

- [ ] Evaluate Terraform plan/configuration evidence for resource relationships.
- [ ] Distinguish explicit relationships, inferred dependencies and unknowns.
- [ ] Explore Azure-first operational impact cases, such as network and service connectivity changes.
- [ ] Validate findings against known lab scenarios and document false positives and blind spots.

**Exit criteria:** reproducible impact examples with traceable evidence, documented limitations and tests for incomplete dependency data.

## Phase 3 — Pipeline integration

- [ ] Define a stable CLI and machine-readable output contract.
- [ ] Provide documented gate behavior and exit codes.
- [ ] Demonstrate integration with GitHub Actions and Azure DevOps in lab repositories.
- [ ] Assess feedback from prospective users before expanding integrations.

**Exit criteria:** repeatable pipeline demonstrations, clear configuration, privacy and failure-mode documentation.

## Deferred exploration

Live Azure discovery, broader cloud coverage, Kubernetes and GitOps integration, hosted APIs, dashboards and predictive models are future possibilities, not current commitments. New repositories should be introduced only when a component has a clear independent lifecycle or user need.

AndesOps will not claim to predict incidents or guarantee deployment safety without appropriate evidence and validation.
