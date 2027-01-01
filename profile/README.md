<p align="center">
  <img src="https://raw.githubusercontent.com/AndesOps/.github/HEAD/assets/banner.svg" alt="AndesOps: infrastructure change intelligence for Terraform" width="100%">
</p>

<p align="center">
  <a href="https://github.com/AndesOps/andesops-docs/blob/main/docs/getting-started.md"><b>Try it in 5 minutes</b></a> ·
  <a href="https://github.com/AndesOps/andesops-docs">Guides</a> ·
  <a href="https://github.com/AndesOps/andesops-action">GitHub Action</a> ·
  <a href="https://github.com/AndesOps/.github/blob/HEAD/ROADMAP.md">Roadmap</a> ·
  <a href="https://github.com/AndesOps/community"><b>Join us</b></a> ·
  <a href="https://github.com/AndesOps/.github/issues">Feedback</a>
</p>

# Understand the impact before you deploy

AndesOps reads a Terraform plan and tells you **what changes, what depends on it and what to check**
before you approve it. It runs on your computer or in your pipeline, offline and without cloud
credentials.

Renaming a virtual network looks like a one-word change. Terraform summarizes it as
`4 to add, 4 to destroy`. This is part of what AndesOps said about that change in a real Azure
network:

```text
HIGH
  - azurerm_virtual_network.lab: replace (delete first)
    Will be replaced and 3 resources depend on it. [AO-RISK-001]
    Cause: name cannot be changed in place.
    Check: Review the resources that depend on it and plan for their interruption.
```

## What it does

| | |
| --- | --- |
| 🔎 **Orders the changes** | High, medium or low, with [published rules](https://github.com/AndesOps/andesops/blob/main/docs/risk-assessment.md), the cause and what to check |
| 🔗 **Follows the dependencies** | Across modules, `count`, `for_each`, moved resources and the prior state |
| ☁️ **Knows Azure** | Lost data, open ports, public access, weaker encryption, shorter backups and deleted protections |
| 🛡️ **Applies your policy** | What is critical, what is always blocked and which exceptions are accepted until a date |
| 💬 **Comments in pull requests** | With one step in GitHub Actions |

## Our repositories

```mermaid
flowchart TD
    E["andesops<br>engine and rules"] --> A["andesops-action<br>GitHub"]
    E --> D["andesops-azure-devops<br>Azure Repos"]
    E --> L["andesops-labs<br>real plans"]
```

| Repository | What it is | Status |
| --- | --- | --- |
| [andesops](https://github.com/AndesOps/andesops) | The engine and the rules | Alpha |
| [andesops-action](https://github.com/AndesOps/andesops-action) | Comments the review in GitHub pull requests | Alpha |
| [andesops-azure-devops](https://github.com/AndesOps/andesops-azure-devops) | The same for Azure Repos | Not tested in a real organization yet |
| [andesops-labs](https://github.com/AndesOps/andesops-labs) | Real plans, and a complete pipeline for Azure | Working |
| [andesops-docs](https://github.com/AndesOps/andesops-docs) | Guides for users | Working |
| [community](https://github.com/AndesOps/community) | How to join, and where to start | Working |

## What it does not do

It does not predict outages or certify that a change is safe. It sees only what is in the plan: not
resources created by hand or by another configuration. When it notices that evidence is missing,
attention goes up. There is no artificial intelligence: the same plan always gives the same review.

## Status

Alpha. Tested with Terraform 1.10.5, local resources and a small Azure network. Interfaces can
change between versions. It is open source, under the
[Apache License 2.0](https://github.com/AndesOps/.github/blob/main/LICENSE).

## Join the community

Everyone is welcome, with any level of experience. Fill in a [short form](https://github.com/AndesOps/community/issues/new?template=join.yml)
and GitHub sends you an invitation in about a minute. _También puedes escribirnos en español._

## Tell us what you think

The most useful contribution now is to try it on a plan of your own and tell us what was wrong,
missing or noisy. [Give feedback](https://github.com/AndesOps/.github/issues), in English or
Spanish.

Please use synthetic or sanitized examples. Never share credentials, private plans or material of
your employer. See the [contribution guidelines](https://github.com/AndesOps/.github/blob/HEAD/CONTRIBUTING.md)
and how to [report a security problem](https://github.com/AndesOps/.github/blob/HEAD/SECURITY.md).

<p align="center"><sub>Founded in Peru 🇵🇪, with an international scope.</sub></p>
