# Security policy

AndesOps is in early development. Supported versions and response-time commitments have not yet been established.

## Reporting a vulnerability

If the affected repository offers GitHub private vulnerability reporting, use its **Security** tab and the **Report a vulnerability** option. For issues that affect the private core, do not publish exploit details in this public repository.

If private reporting is not available, contact an AndesOps maintainer through an available private channel. If you cannot establish private contact, a public issue may request a private reporting channel without including vulnerability details, affected identifiers or reproduction payloads.

Include, privately:

- Affected component and version or commit, if known.
- A minimal synthetic reproduction and expected versus observed behavior.
- Potential impact and relevant assumptions.
- Any mitigation you have identified.

Do not include credentials, tokens, raw Terraform state or plans, production resource identifiers, employer-owned data or personal information. Do not test against systems you are not authorized to assess.

We encourage coordinated disclosure and will assess reports as maintainer availability permits. Public disclosure timing should be discussed privately when possible.

## Secure use

Terraform plan JSON can contain sensitive values. Treat it as confidential, keep it within authorized environments, and use synthetic examples for public reports. An AndesOps result should complement, not replace, human review, existing safety controls, or provider-specific validation.
