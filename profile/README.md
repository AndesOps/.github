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

<p align="center">
  <a href="https://pypi.org/project/andesops/"><img src="https://img.shields.io/pypi/v/andesops?label=pypi&color=f28c38" alt="Version in PyPI"></a>
  <a href="https://github.com/AndesOps/andesops/actions/workflows/ci.yml"><img src="https://github.com/AndesOps/andesops/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI status"></a>
  <img src="https://img.shields.io/badge/license-Apache%202.0-134152" alt="Apache License 2.0">
</p>

# Understand the impact before you deploy

AndesOps reads a Terraform plan and tells you **what changes, what depends on it and what to check**
before you approve it. It runs on your computer or in your pipeline, offline and without cloud
credentials.

```bash
pip install andesops
```

Renaming a virtual network looks like a one-word change, and Terraform summarizes it as
`4 to add, 4 to destroy`. This is how the review of AndesOps starts:

<p align="center">
  <img src="https://raw.githubusercontent.com/AndesOps/.github/HEAD/assets/review.svg" alt="AndesOps review. Overall attention: high. The virtual network will be replaced and 3 resources depend on it, because its name cannot be changed in place. Review the resources that depend on it and plan for their interruption." width="100%">
</p>

## Why use it

| | |
| --- | --- |
| 🔎 **Look first at what matters** | Changes in order: high, medium or low, with the cause and what to check |
| 🔗 **See what depends on it** | Across modules, `count`, `for_each` and moved resources |
| ☁️ **Catch risky settings in Azure** | Lost data, open ports, weaker encryption, shorter backups and identities of Entra ID |
| 🛡️ **Apply your own policy** | What is critical, what is blocked and which exceptions expire |

[Published rules](https://github.com/AndesOps/andesops/blob/main/docs/rules.md) decide the result.
There is no artificial intelligence: the same plan always gives the same review.

## Choose where to start

| I want to… | Go to |
| --- | --- |
| Try it on my computer | [Getting started](https://github.com/AndesOps/andesops-docs/blob/main/docs/getting-started.md) |
| Review pull requests in GitHub | [andesops-action](https://github.com/AndesOps/andesops-action) |
| Use it in Azure DevOps | [andesops-azure-devops](https://github.com/AndesOps/andesops-azure-devops), not tested in a real organization yet |
| See it with real infrastructure | [andesops-labs](https://github.com/AndesOps/andesops-labs) |
| Read the code or the rules | [andesops](https://github.com/AndesOps/andesops) |

## Be part of it

- **[Join the community](https://github.com/AndesOps/community).** Everyone is welcome, with any level of experience.
- **[Tell us about your first review](https://github.com/AndesOps/.github/issues/new?template=first-review.yml).** It is the most useful help now.
- **[Report a problem](https://github.com/AndesOps/andesops/issues/new/choose)** or propose a rule. Never share credentials, private plans or material of your employer.

_También puedes escribirnos en español._

## Status

Alpha: options and reports can change. It was tested with Terraform 1.10.5 and a small Azure network.
It sees only what is in the plan, so it does not predict outages or certify that a change is safe.

<p align="center"><sub>Founded in Peru 🇵🇪, with an international scope.</sub></p>
