# Architecture overview

**Design intent, December 2026.** This is a conceptual map rather than a live deployment inventory or a claim of completed functionality.

```
Trusted platform and recovery
             |
   Encrypted Core + Workspace
             |
   Governed knowledge and memory
       Mnemosyne / Lethe
             |
  Model-independent identity and constitution
             |
    Runtime and selected models
             |
      User-facing interface

Argos: infrastructure observation alongside the build
```

## Principles

1. Trust must start beneath the AI runtime. Validate platform identity, protect persistent data, and retain recovery paths.
2. Separate personal knowledge and the agent's own operational state; make access and provenance explicit.
3. Treat memory as governed information, not unlimited automatic accumulation. Define retention, correction, forgetting, export, and recovery.
4. Prefer portable contracts over a particular model or vendor. Choose the runtime after foundations and measured constraints are understood.
5. Measure infrastructure before adding heavy runtime workloads, so performance and resource costs are visible.
6. Capture decisions as the work happens. Use the project as a practical DIY learning record.

## Workstreams

| Workstream | Purpose | State at this checkpoint |
|---|---|---|
| Trusted boot and encrypted storage | Measured boot, controlled unlock, recovery and storage | Controlled live qualification passed; automatic startup and remaining recovery qualification pending |
| Mnemosyne and Lethe | Governed PostgreSQL knowledge and persistent memory, retrieval, provenance and forgetting | Design work; implementation follows storage readiness |
| Argos | Machine-readable infrastructure health and baseline telemetry | Planned supporting workstream |
| Runtime review and development | Compare suitable runtimes and local/frontier model roles; integrate constitution and memory | Deliberately deferred until foundations are sufficient |
| Unified operations | Agent-aware health, alerts and a useful dashboard | Later, after instrumentation and runtime evidence |

No component should be chosen just because we have already invested in it. The design is intended to evolve as the evidence improves.
