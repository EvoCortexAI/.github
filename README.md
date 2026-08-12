# EvoCortexAI organization profile

This public repository contains the GitHub organization profile and shared public-facing metadata for **EvoCortexAI S.L.**

The organization page is rendered from [`profile/README.md`](profile/README.md).

## Organization CI entrypoint

This root `.github` repository provides organization-level workflow discovery and bootstrap templates only. Reusable CI implementation, runner trust policy, bounded diagnostics, private-package authentication, and validation logic remain centralized in the private `EvoCortexAI/ci-platform` repository.

Apple application repositories should use the organization workflow template under `workflow-templates/` and pin the reusable `ci-platform` workflow to a reviewed 40-character merge commit. Product repositories retain only their project-specific inputs such as Xcode project, scheme, test target, test plan, package revision, and optional launch-smoke identifiers.

Do not copy reusable CI implementation into this repository or into individual product repositories. One CI policy implementation is maintained in `ci-platform`; `.github` is the organization bootstrap layer.

## Public information policy

This repository is intentionally limited to company presentation and community-facing information.

- Product and architecture statements must match the currently reviewed development state.
- Planned, simulated, staging, and operational capabilities must be distinguished clearly.
- Performance, privacy, security, availability, and model-capability claims require reviewable evidence.
- Private infrastructure details, credentials, internal endpoints, customer data, and security-sensitive implementation details do not belong here.
- Most product implementation repositories remain private while release and security qualification is in progress.

## Official links

- Website: [evocortex.ai](https://evocortex.ai)
- Platform: [evocortex.ai/platform](https://evocortex.ai/platform/)
- Ethics: [evocortex.ai/ethics](https://evocortex.ai/ethics/)
- Security: [evocortex.ai/security](https://evocortex.ai/security/)
- Contact: [ceo@evocortex.ai](mailto:ceo@evocortex.ai)

Security vulnerabilities must be reported privately through the process described on the official security page. Do not publish credentials, personal data, private infrastructure details, or exploit material in a public issue.
