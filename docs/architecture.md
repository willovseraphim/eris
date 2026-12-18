# Architecture overview

**Founded October 13, 2026. Current architecture checkpoint: December 2026.** This is a conceptual map rather than a live deployment inventory or a claim of completed functionality.

## How the project developed

| Period | Milestone | What was established |
|---|---|---|
| October 13, 2026 | Founding architecture | Defined the constitutional personal AI, human authority, model-independent identity, governed knowledge, protected originals, recoverable actions and an independently enforceable security boundary. This was the approved design baseline, not a completed implementation. |
| November 12–13 | Governed bootstrap and implementation | Established a coordinated architecture, security, implementation, runbook and stewardship workflow; advanced a dedicated account and initial runtime bootstrap. The chosen harness remained replaceable. Not all planned runtime capabilities were qualified. |
| Late November–December 5 | Operational infrastructure | Established local encrypted backups with representative restore checks, self-hosted media and personal cloud services, and migrated the primary personal document collection. Exhaustive recovery certification remained separate. |
| December 8 | Knowledge and persistent memory | Established the workstream for governed knowledge, retrieval, semantic relationships, source attribution, durable memory and portable identity. Production ingestion was not yet established. |
| December 17–18 | Trusted platform and recovery | Qualified the split encrypted storage foundation and passed a controlled TPM-backed unlock and mount test. Fresh-boot automation and remaining recovery qualification are still pending. |

## System design

Constitutional governance and human authority apply across the complete system. The physical platform provides the enforceable trust foundation; it does not define the constitution or Eris’s identity.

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

1. The constitution and human authority are foundational design commitments. Trust must also start beneath the AI runtime. Validate platform identity, protect persistent data, and retain recovery paths.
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
