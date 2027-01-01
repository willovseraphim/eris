# Eris

Eris is a **constitutional personal AI** project that I began in October 2026, building on earlier exploratory work. I am building her on ordinary, self-hosted hardware as an ongoing experiment in practical AI systems, human authority, and portability.

## What should survive a change of model?

I want to be able to change the model behind Eris without having to start over with either her operating identity or my own accumulated context. That means treating these as distinct, governed assets rather than relying on the memory of one chatbot.

By constitutional AI, I mean that Eris operates under a readable, versioned set of principles and constraints: what she may access, what she can do on my behalf, when she must stop and ask, and how her actions can be inspected and recovered. These are design commitments to be enforced by the surrounding system, not merely instructions to a language model.

My personal knowledge and Eris's operational identity will have separately governed storage. The constitution, identity, knowledge, and task state should outlast any particular model or runtime. The project is still a work in progress, not an implementation of those aspirations in full.

## Current checkpoint

In a controlled qualification on December 18, 2026, both dedicated encrypted data volumes unlocked using TPM-backed authentication and their intended filesystem mounts, including the agent's home, were verified. Automatic activation across a fresh boot is still being qualified. This distinction matters: a successful test during a running session does not establish reliable unattended startup.

On December 24, 2026, M05-C reached bounded implementation and synthetic positive qualification. Eris's currently selected runtime harness successfully invoked a synthetic action through an independently enforced control boundary; specific invalid requests were rejected, and audit, revocation, isolation, and restoration were verified. Remaining negative-control qualification is required before live activation. Runtime integration is paused for founding identity and constitutional development; this is not production acceptance. See [the M05-C build note](docs/build-log/2026-12-24-m05c-control-boundary.md).

On December 30, 2026, Founding Identity and Constitution v0.2 was ratified and the verified originals were placed in protected encrypted Core storage. The native runtime was subsequently placed on the protected Core. On December 31, the first bounded governed local conversation completed through the operator console, with the model and database stopped afterward. On January 1, 2027, the same bounded conversation path gained verified routing between two local models and durable recall through a service restart. Broader runtime operation remains under qualification. See [ratification](docs/build-log/2026-12-30-constitution-ratified.md), [native placement](docs/build-log/2026-12-31-native-runtime-placement.md), and [the first governed conversation](docs/build-log/2026-12-31-first-governed-conversation.md), and [routed conversations and durable continuity](docs/build-log/2027-01-01-routed-conversation-continuity.md).

## Roadmap

The founding architecture and initial bootstrap began in October and November. The following is the current build sequence:

- Trusted boot and encrypted storage
- Knowledge and persistent memory (Mnemosyne), including governed forgetting (Lethe)
- Infrastructure instrumentation and monitoring (Argos), in parallel with the memory build
- Architecture review before choosing the runtime and models
- Runtime integration and a unified operational interface

See [the architecture overview](docs/architecture.md).

## Build log

The first five entries are historical milestones recorded retrospectively on December 18, 2026. Subsequent entries document ongoing work.

- [October 13 — Founding architecture](docs/build-log/2026-10-13.md)
- [November 13 — Governed bootstrap](docs/build-log/2026-11-13.md)
- [December 5 — Local-first infrastructure and recovery](docs/build-log/2026-12-05.md)
- [December 8 — Knowledge and persistent memory](docs/build-log/2026-12-08.md)
- [December 17 — Split encrypted storage](docs/build-log/2026-12-17.md)
- [December 18 — Controlled storage qualification](docs/build-log/2026-12-18.md)
- [December 18 — Mnemosyne and Lethe: governed persistent memory](docs/build-log/2026-12-18-governed-memory.md)
- [December 24 — M05-C: independent control and access boundary](docs/build-log/2026-12-24-m05c-control-boundary.md)
- [December 29 — Founding identity: continuity without replication](docs/build-log/2026-12-29-founding-identity.md)
- [December 30 — Argos: observability without operational authority](docs/build-log/2026-12-30-argos-observability.md)
- [December 30 — Founding Identity and Constitution ratified](docs/build-log/2026-12-30-constitution-ratified.md)
- [December 31 — Native runtime placement](docs/build-log/2026-12-31-native-runtime-placement.md)
- [December 31 — First governed conversation](docs/build-log/2026-12-31-first-governed-conversation.md)
- [January 1, 2027 — Routed conversations and durable continuity](docs/build-log/2027-01-01-routed-conversation-continuity.md)

I intend to document what works, what fails, why decisions were made, and how the relevant pieces can be reproduced safely. I am not trying to claim every component is novel. The value is in the integration, the reasoning, and the learning.

## Status

Early documentation draft. Not a turnkey installation guide. Deployment code, licensing and public release of specific configurations will follow separate review.

