# Roadmap

AndesOps helps engineers understand the potential impact of infrastructure changes before deployment. The scope is intentionally narrow. Pending items are goals, not commitments.

## Phase 1 — Offline change analysis

- [x] Validate Terraform plan JSON and handle unsupported or incomplete plans explicitly.
- [x] Classify creation, updates, deletion and replacement.
- [x] Produce deterministic summaries that separate missing evidence from findings.
- [x] Verify behavior with synthetic fixtures and with plans generated in a lab.
- [x] Publish installable alpha versions.
- [x] Publish the project under the Apache License 2.0.

## Phase 2 — Dependency-aware impact

- [x] Find relationships across modules and instances, and in the prior state.
- [x] Separate explicit, inferred and unknown dependencies.
- [x] Order changes by the attention they need, with published rules.
- [x] Add rules for Azure data, network, access and locks.
- [x] Follow moved resources.
- [x] Let teams mark what is critical.
- [ ] Validate large plans and other Azure services.
- [x] Detect settings that a change weakens, such as open ports, without exposing values.
- [x] Detect smaller sizes and capacity.
- [x] Follow DNS, peerings and load balancers to what is critical.

## Phase 3 — Pipeline integration

- [x] Provide documented gates and exit codes.
- [x] Let teams define a policy with expiring exceptions.
- [x] Demonstrate GitHub Actions with Azure and manual approval.
- [x] Publish a reusable GitHub Action that comments on pull requests.
- [x] Publish guides for users.
- [ ] Publish the package on PyPI.
- [ ] Test the Azure DevOps template in a real organization and release it.
- [x] Read plans made by OpenTofu.
- [ ] Validate OpenTofu with Azure, and other Terraform versions.
- [ ] Define a stable output contract.

## What decides the order

Feedback from engineers who try it on their own plans. No external user has validated AndesOps yet, and that comes before adding more rules.

## Deferred exploration

Live Azure discovery, other clouds, Kubernetes, hosted APIs, dashboards and predictive models are possibilities, not commitments.

AndesOps will not claim to predict incidents or guarantee deployment safety.
