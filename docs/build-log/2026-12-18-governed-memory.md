# Mnemosyne and Lethe | Governed persistent memory

Milestone: December 18, 2026

Eris's knowledge and memory are designed to persist independently of any particular language model or runtime. Mnemosyne provides durable, local knowledge storage, while Lethe governs how knowledge may be retained, corrected, withdrawn and forgotten.

The initial implementation uses PostgreSQL as the authoritative store. Synthetic qualification verified search and source attribution, governed recall, correction, withdrawal, persistence across restart, and recovery into a fresh database from an independent backup.

One important test concerned forgetting after recovery. Restoring an older database must not silently undo subsequent decisions about what may be recalled. Reapplying the current governance rules to the restored copy prevented withdrawn memories from returning through recall. This does not claim that historical backup bytes were physically erased.

The design separates durable knowledge from the model that reasons over it, and distinguishes restoration of data from restoration of authority to use that data.

This is a qualified foundation, not a finished personal AI runtime. Runtime integration remains under development.
