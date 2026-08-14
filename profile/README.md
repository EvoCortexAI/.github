# EvoCortexAI

**Private, Apple-native intelligence for user-owned hardware.**

EvoCortexAI S.L. is building software that keeps people in control of where AI runs, what it can access, and which actions it may take. Our work combines Apple-native applications, a private control plane, managed agent workloads, and Apple Silicon inference.

We are an early-stage company. Most implementation repositories remain private while we complete security boundaries, deterministic testing, contract validation, and release qualification. Nothing on this page should be read as a claim of public product availability.

## The Saturn architecture

```text
Saturn One / Saturn Container
        -> Saturn-Control
        -> managed agent container
        -> Saturn-Node
        -> saturn-mlx-mesh / MLX
```

Apple applications communicate with **Saturn-Control**. They do not connect directly to Container Runners, managed workloads, or inference nodes, and they never receive workload compute credentials.

**NutriSelf** follows a separate default path: its first MVP is standalone and local-first, with deterministic nutrition, local persistence, and bounded on-device intelligence. Managed Saturn execution is optional future work, not a startup dependency.

## What we are building

| Product or layer | Role | Current state |
|---|---|---|
| **Saturn One** | Apple-native private AI workspace for iPhone, iPad, and Mac | Shell, shared design, and acceptance testing are in active development; secure networked workflows are not yet publicly available |
| **NutriSelf** | Standalone, local-first nutrition application | Stabilization, clean architecture, and the first meal-to-assistant workflow are in development |
| **Saturn Container** | Multiplatform remote operator for managed agent containers | Remote-only Saturn-Control client with deterministic development scenarios; it is not a local CLI frontend |
| **Saturn-Control** | Identity, policy, desired-state, operation, and audit authority | Public contracts and required self-hosted Apple CI (resolve, build, test, OpenAPI, hygiene) are green on `main`; deterministic fake-Control and staging behavior remain test-first work in progress |
| **Saturn-Node** | Workload-authenticated private inference service | Secure composition, credential verification, transport, and MLX integration are under development; it is not a public service |
| **Saturn Apple Platform** | Shared Swift 6 foundation for Apple applications | Initial design foundation is adopted; shared testing, application-core, transport, and authentication mechanics are maturing from real consumer needs |
| **saturn-mlx-mesh** | In-process MLX inference library loaded by Saturn-Node | A narrow Node adapter and repeatable Apple Silicon hardware acceptance path are being developed |

The long-term architectural name for this coordinated stack is **EvoIntelligenceFabric**: clients, control, managed execution, and local inference operating as one governed system rather than a collection of disconnected applications.

## Current company focus

1. Qualify the standalone NutriSelf MVP without mandatory accounts or unexpected network activity.
2. Complete Saturn One shell acceptance, then one honest Local Chat path through deterministic fake Control and controlled staging.
3. Deliver one secure, bounded, cancellable Saturn-Node inference path backed by `saturn-mlx-mesh` and MLX.
4. Keep the Apple applications coherent through a shared Swift 6 platform while preserving distinct product domains and navigation.
5. Require reviewable evidence before publishing claims about availability, performance, privacy, security, or model capability.

## Engineering principles

- **Local-first, not local-only** — use on-device or user-operated infrastructure by default; make external execution explicit.
- **Human authority** — sensitive actions remain visible, bounded, interruptible, and subject to approval where required.
- **Truthful execution disclosure** — distinguish local, private-node, simulated, unavailable, and planned states.
- **Least privilege** — separate client, control, workload, inference, source-read, release, and deployment identities.
- **Evidence before claims** — tests, contracts, security reviews, and reproducible measurements precede public statements.
- **Apple-native engineering** — Swift 6, SwiftUI, Apple platform frameworks, Apple Silicon, and MLX where they provide a real product advantage.

## Status and availability

All current products are in active development and are not yet generally available. Most source repositories are private while the company completes product qualification and protects security-sensitive implementation work.

We welcome conversations with aligned design partners, Apple-platform engineers, and investors interested in user-owned, local-first AI infrastructure.

## Source and licensing

The public `EvoCortexAI/.github` repository is MIT-licensed for the material contained in that repository only. That license does not extend to other EvoCortexAI repositories. Private implementation repositories are governed by their own license terms and may use the EvoCortexAI proprietary license.

## Links

- [Official website](https://evocortex.ai)
- [Platform overview](https://evocortex.ai/platform/)
- [Ethical position](https://evocortex.ai/ethics/)
- [Security and vulnerability reporting](https://evocortex.ai/security/)
- Contact: [ceo@evocortex.ai](mailto:ceo@evocortex.ai)
- **EvoCortexAI S.L. — Barcelona, Spain**

---

*Building private intelligence that remains accountable to the people who use it.*
