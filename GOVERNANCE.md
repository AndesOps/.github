# Project governance

AndesOps is currently a founder-led initiative maintained by its founding owner, [@AlexAmancio](https://github.com/AlexAmancio). This document describes the initial operating model, not a claim of an established governing board or contributor team.

## Roles

- **Owner:** maintains organization settings, repository access, release and licensing decisions, and project direction.
- **Maintainers:** when appointed, review changes, triage issues and maintain their assigned repositories within the permissions granted by the owner.
- **Contributors:** propose improvements, report issues and submit changes through the documented contribution process.

Membership, contribution and maintainer access are distinct. Contributions do not automatically grant write access.

## Community membership

Anyone interested in AndesOps can [request an invitation](https://github.com/AndesOps/.github/issues/new?template=join-community.yml) using their public name and optional context. Requests are public; do not include private information. Organization membership is not required to contribute.

The owner reviews requests and, when approved, invites the GitHub account that opened the issue through the organization's People settings. New members receive the member role, not maintainer or owner access. Once an invitation is sent, the owner comments on the issue and closes it; membership becomes active only after the applicant accepts the invitation. Declined requests are closed with a brief explanation where appropriate.

## Decisions

Changes should be traceable through an issue or pull request. Substantial changes to architecture, risk scoring, compatibility, security, governance or licensing require an explicit recorded decision and rationale. Technical decisions should include relevant alternatives, trade-offs and validation evidence.

The owner has final responsibility while the project has a single maintainer. Seek independent technical review for security-sensitive or high-impact work whenever possible. Do not describe a self-reviewed change as independently reviewed.

## Release and maintenance

A release requires documented scope, successful applicable checks, review of known limitations, and an explicit release decision. Changes that affect users should include migration guidance where necessary. Do not promise support windows or service levels before they are defined.

The governance model may evolve as the contributor base grows. Proposed changes to this document can be discussed through a pull request.
