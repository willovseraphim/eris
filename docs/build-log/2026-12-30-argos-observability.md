# Argos: observability without operational authority

**Development note · December 30, 2026**

Before Eris runs continuously, I want to understand the infrastructure on which she will depend. Argos serves that purpose. Its domain is observation and reporting, not authority to administer the systems it observes.

Today's work establishes a private, read-only dashboard for two self-hosted machines. Small Python collectors, system service timers, and validated JSON records provide the underlying instrumentation. A browser presents the resulting observations. None of this requires a language model, another container, or a separate database.

## What the dashboard now reports

- Host resource utilization, available memory, and filesystem capacity, including the independently encrypted Core and Workspace volumes and the backup destination.
- Lightweight observations sampled approximately every 30 seconds, with backup-status observations retained on a slower, independent cadence.
- Backup job completion, available commit evidence, repository allocation, and documented retention policy. The repository-size measurement is a timestamped point-in-time report, not a continuous scan.
- Readiness of the infrastructure supporting Mnemosyne and Lethe, distinguishing current observations from historical recovery and policy qualification.

A successful backup job, a committed recovery point, and a verified restore offer three different forms of evidence. The dashboard does not collapse them into one indicator. Similarly, unavailable or expired telemetry does not imply that a machine is healthy. Missing and stale values remain explicit.

## What was qualified

Both hosts delivered validated samples through the existing private connection, including subsequent scheduled collection cycles. The validation rejects incorrect host identities and malformed or unauthorized fields. The private browser interface was tested on desktop and mobile; unauthorized requests and direct access to raw telemetry were rejected. The lightweight collection path excludes backup jobs and repository scans.

Argos neither initiates nor retries backups. The established backup processes retain their own schedules and maintenance procedures. It does not update operating systems, restart services, modify policy, or grant access. The next extension I intend to work on concerns update readiness: understanding what is available, what requires review, and what might affect the existing environment.

## Relationship to Eris

Mnemosyne and Lethe have undergone controlled qualification, but their database remains intentionally stopped during the current development phase. Argos can report that readiness state without starting the database or reading memory contents. The commissioning of consistent logical database backups remains a separate prerequisite before continuous operation.

This work advances infrastructure monitoring, not the activation of Eris or the authorization of a runtime. Founding identity and constitutional development continue under the existing execution gates; the remaining control-boundary qualifications still apply.

The point of keeping Argos small and deterministic is straightforward: I want to see what is happening independently of the intelligence that may eventually use those observations.

Related: [Founding identity: continuity without replication](2026-12-29-founding-identity.md).

## Recovery qualification update

The stopped-mode backup path has now been qualified with an independently restored synthetic instance of the actual Mnemosyne schema. The 29 checks included newer Lethe policy replay before retrieval, denial of withdrawn, corrected, expired, or forgotten material, and refusal to release a recovery when the current policy evidence could not be established.

A controlled invocation of the existing backup process captured the two historical logical-export generations; their manifests matched the protected originals, and the synthetic generation was independently retrieved and checksum-verified. Argos now distinguishes that capture, the prior isolated recovery qualification, and the absence of a fresh logical export while PostgreSQL remains intentionally stopped. It does not perform the backup or initiate a restore.

This qualifies the stopped-mode recovery path, not continuous memory operation. A current production export mechanism and durable independent policy continuity remain prerequisites before always-on operation. No model, harness, or operational authority was activated.
