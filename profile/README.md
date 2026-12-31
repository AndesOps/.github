# AndesOps

**Understand the impact before you deploy.**

AndesOps reads a Terraform plan and tells you what changes, what depends on it and what to check before approving. It runs locally or in a pipeline, offline, without cloud credentials.

Renaming a virtual network looks like a one-word change. Terraform summarizes it as `4 to add, 4 to destroy`. This is part of what AndesOps reported for that plan on a real Azure lab network:

```text
  Overall attention: HIGH
  Changes: 2 high, 2 medium, 0 low

HIGH
  - azurerm_virtual_network.lab: replace (delete first)
    Will be replaced and 3 resources depend on it. [AO-RISK-001]
    Cause: name cannot be changed in place.
    Check: Review the resources that depend on it and plan for their interruption.
```

## Try it

Requires Python 3.12 or later and a plan from Terraform.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install https://github.com/AndesOps/andesops/releases/download/v0.1.0-alpha.4/andesops-0.1.0a4-py3-none-any.whl

terraform plan -out=tfplan
terraform show -json tfplan > plan.json
andesops scan --plan plan.json --format text --include-addresses
```

Plans can contain secrets. Do not publish or commit `tfplan` or `plan.json`.

## What it does

- **Attention:** orders changes as high, medium or low with [published rules](https://github.com/AndesOps/andesops/blob/main/docs/risk-assessment.md), and gives the reason, the cause and what to check.
- **Dependencies:** follows references across modules, `count`, `for_each` and the prior state in the plan.
- **Azure:** has specific rules for resources that hold data, control traffic or grant access.
- **Pipelines:** can block a change by level or with a [team policy](https://github.com/AndesOps/andesops/blob/main/docs/policy.md). See a [complete example](https://github.com/AndesOps/andesops-labs/tree/main/azure) with GitHub Actions, Azure and manual approval.

## What it does not do

It does not predict outages or certify that a change is safe. It sees only what is in the plan: not resources created by hand or by another configuration, and not whether the content of a rule is correct. When evidence is missing, attention goes up.

## Status

Alpha. Tested with Terraform 1.10.5, local resources and a small Azure network. Interfaces can change between versions, and no software license has been chosen yet.

## Tell us what you think

The most useful contribution now is trying it on a plan of your own and telling us what was wrong, missing or noisy.

- [Give feedback](https://github.com/AndesOps/.github/issues)
- [Roadmap](https://github.com/AndesOps/.github/blob/HEAD/ROADMAP.md)
- [Contribution guidelines](https://github.com/AndesOps/.github/blob/HEAD/CONTRIBUTING.md)
- [Security reporting](https://github.com/AndesOps/.github/blob/HEAD/SECURITY.md)

Please use synthetic or sanitized examples. Never share credentials, private plans or employer-owned material.

Founded in Peru, with an international scope.
