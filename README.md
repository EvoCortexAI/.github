# EvoCortexAI organization profile

This public repository contains the GitHub organization profile and shared public-facing metadata for **EvoCortexAI S.L.**

**Current development license:** Apache License 2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

The organization page is rendered from [`profile/README.md`](profile/README.md).

## Organization CI entrypoint

This root `.github` repository provides organization-level workflow discovery and bootstrap templates only. Reusable CI implementation, runner trust policy, bounded diagnostics, private-package authentication, provenance verification, and validation logic remain centralized in the private `EvoCortexAI/ci-platform` repository.

Apple application repositories should use the organization workflow template under `workflow-templates/` and pin the reusable `ci-platform` workflow to a reviewed 40-character merge commit. Product repositories retain only their project-specific inputs such as Xcode project, scheme, test target, test plan, package dependency policy, and optional launch-smoke identifiers.

For Saturn Apple Platform dependencies, the normal consumer contract is the released pre-1.0 `0.1.x` semantic line beginning at `0.1.0` plus a committed `Package.resolved`. CI verifies the compatible resolved version, exact resolved commit SHA, approved repository origin, and release-tag provenance. Raw-revision mode is reserved for an explicitly approved temporary recovery, investigation, or migration path; it is not the organization bootstrap default. Branch-based package requirements are not part of the approved contract.

Do not copy reusable CI implementation into this repository or into individual product repositories. One CI policy implementation is maintained in `ci-platform`; `.github` is the organization bootstrap layer.

## Public information policy

This repository is intentionally limited to company presentation and community-facing information.

- Product and architecture statements must match the currently reviewed development state.
- Planned, simulated, staging, and operational capabilities must be distinguished clearly.
- Performance, privacy, security, availability, and model-capability claims require reviewable evidence.
- Private infrastructure details, credentials, internal endpoints, customer data, and security-sensitive implementation details do not belong here.
- Most product implementation repositories remain private while release and security qualification is in progress.

## License scope

Current first-party materials in this public `.github` repository are offered under the Apache License, Version 2.0. See `LICENSE` and `NOTICE`.

This license applies only to EvoCortexAI-owned material contained in this repository. It does **not** grant rights to source code, documentation, assets, models, schemas, protocols, or other material contained in any other EvoCortexAI repository. Each repository is governed by its own `LICENSE` and applicable written agreements.

Prior snapshots of this repository that shipped under MIT remain under the terms present at those commits. This change does not rewrite Git history.

Trademarks, including EvoCortexAI, Saturn, NutriSelf, and EvoIntelligenceFabric, are not licensed except as required for reasonable attribution.

## Official links

- Website: [evocortex.ai](https://evocortex.ai)
- Platform: [evocortex.ai/platform](https://evocortex.ai/platform/)
- Ethics: [evocortex.ai/ethics](https://evocortex.ai/ethics/)
- Security: [evocortex.ai/security](https://evocortex.ai/security/)
- Contact: [ceo@evocortex.ai](mailto:ceo@evocortex.ai)

Security vulnerabilities must be reported privately through the process described on the official security page. Do not publish credentials, personal data, private infrastructure details, or exploit material in a public issue.
