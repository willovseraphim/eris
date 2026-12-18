# Eris

Eris is a personal, self-hosted AI project that I am building on ordinary hardware. It is an ongoing experiment in practical AI systems, user control, and portability.

## What should survive a change of model?

I want to be able to change the model behind Eris without having to start over with either her operating identity or my own accumulated context. That means treating these as distinct, governed assets rather than relying on the memory of one chatbot.

Eris's constitution will describe what she can access, what she can do, and when she needs to stop and ask. My personal knowledge and Eris's operational identity will have separately governed storage. The project is still a work in progress, not an implementation of those aspirations in full.

## Current checkpoint

In a controlled qualification on December 18, 2026, both dedicated encrypted data volumes unlocked using TPM-backed authentication and their intended filesystem mounts, including the agent's home, were verified. Automatic activation across a fresh boot is still being qualified. This distinction matters: a successful test during a running session does not establish reliable unattended startup.

## Roadmap

- Trusted boot and encrypted storage
- Knowledge and persistent memory (Mnemosyne), including governed forgetting (Lethe)
- Infrastructure instrumentation and monitoring (Argos), in parallel with the memory build
- Architecture review before choosing the runtime and models
- Runtime integration and a unified operational interface

See [the architecture overview](docs/architecture.md) and [the first build note](docs/build-log/2026-12-18.md).

I intend to document what works, what fails, why decisions were made, and how the relevant pieces can be reproduced safely. I am not trying to claim every component is novel. The value is in the integration, the reasoning, and the learning.

## Status

Early documentation draft. Not a turnkey installation guide. Deployment code, licensing and public release of specific configurations will follow separate review.

