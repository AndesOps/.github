# AndesOps

**Understand the impact before you deploy.**

AndesOps is an early-stage infrastructure intelligence initiative founded in Peru, with an international scope. We aim to help DevOps, SRE and platform engineering teams reason about infrastructure changes before deployment.

## Why AndesOps?

Infrastructure-as-code plans tell engineers what will change. Understanding how those changes might affect dependent resources, services and operational reliability is a separate challenge.

Our goal is to make that risk easier to review using evidence, explainable findings and explicit uncertainty.

## What we are building

- **Change analysis:** identify proposed resource creation, updates, deletion and replacement from Terraform plan JSON.
- **Impact analysis:** investigate dependencies and potentially affected resources.
- **Decision support:** explain risk and uncertainty without claiming to guarantee deployment safety.
- **CI/CD integration:** provide machine-readable results and configurable gates for infrastructure workflows.

Our first target is local, offline Terraform plan analysis, with Azure scenarios as the initial focus. Dependency analysis and CI/CD integrations are planned capabilities.

## Project status

AndesOps is under early development. The core implementation is currently private; there is no public installation, stable release or production-readiness claim yet. We intend to publish an open-source core after the initial validation and licensing decisions are complete.

## Get involved

We welcome feedback about infrastructure change review, operational risks and reproducible lab scenarios.

- [Roadmap](https://github.com/AndesOps/.github/blob/HEAD/ROADMAP.md)
- [Contribution guidelines](https://github.com/AndesOps/.github/blob/HEAD/CONTRIBUTING.md)
- [Community feedback](https://github.com/AndesOps/.github/issues)
- [Security reporting](https://github.com/AndesOps/.github/blob/HEAD/SECURITY.md)

Please use synthetic or sanitized examples. Never share credentials, private infrastructure plans or employer-owned material.
