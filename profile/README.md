# EvoCortexAI

**We are building Anubis OS, an open-source smartphone operating system that works from what you intend to do.**

You describe an intention. Anubis OS assembles the interface for it, selects where the work runs, and performs the task only with your authorization. The goal is to do all of this on the phone, including AI inference.

> **Early development.** Anubis OS cannot be installed on a phone yet. The source repository is still private and its license has not been chosen. We plan to link the code here when it is published.

## How it is meant to work

1. You state what you want to do.
2. A local AI model proposes a plan, the permissions it needs and an interface.
3. You see what will happen, and authorize, change or reject it.
4. The system grants only the permissions you authorized.
5. The task runs in an isolated environment, and the result returns to the interface.

The model can request a permission but cannot grant one.

## What it is built on

| Layer | Choice | Current state |
|---|---|---|
| Base system | Darwin, with Apple's open-source [XNU](https://github.com/apple-oss-distributions/xnu) kernel | Sources imported. The kernel has not been built or booted |
| Interface | [A2UI](https://a2ui.org/), a Google protocol in which an AI model describes an interface as data | Our own renderer, written in Rust, draws example screens on a development computer |
| AI inference | Small language models running on the phone | Runtime and models not chosen |
| Isolation and permissions | Separate environments and specific, limited permissions | In design |

Anubis OS targets ARM64 smartphones. Retail iPhones accept only kernels authorized by Apple, so there is currently no route to run it natively on them.

## Principles

- **Intent first.** You state a goal, and the interface is assembled for that goal.
- **Human authority.** The system proposes and you authorize.
- **Local first.** Core functions should work offline, without depending on a cloud model.
- **Isolation by default.** Work should run in the least privileged environment that can complete it.
- **Evidence before claims.** We separate what works today from what is planned.

## Contact

We welcome conversations with operating system, Rust and on-device AI engineers, and with investors.

- Email: [ceo@evocortex.ai](mailto:ceo@evocortex.ai)
- Website: [evocortex.ai](https://evocortex.ai)
- [Report a security vulnerability](https://evocortex.ai/security/)

EvoCortexAI S.L., Barcelona, Spain

Anubis OS is an independent project and is not affiliated with Apple or Google.
