# Eris: routed conversations and durable continuity

**Development note · January 1, 2027**

Yesterday's first governed conversation proved that an independently authorized passage could reach a local model and that its answer could return through the same controlled path. Today's milestone brings two parts of the architecture together: interchangeable local inference and durable conversation memory.

After comparing several model placements on the hardware available, the system now has a lightweight conversational route using Gemma and a deeper reasoning route using Qwen. Both run locally, with the latter reachable through a dedicated, authenticated model-only transport. The transport does not grant a model general access to the other computer or to the knowledge store.

## Continuity across a change of model

Three genuine exchanges completed through the governed path. They did not simply remain in a browser conversation window: the verified exchanges were committed to the same scoped persistent memory. Later turns recovered the eligible earlier exchanges after the supporting services had stopped and restarted, including when the system selected the other model. Independent commit and recall checks confirmed that the conversation record remained intact.

That distinction is the point of the experiment. The model performs inference; the surrounding architecture determines which context it may receive, what can become a durable record, and how a later conversation may recall it. Changing models need not imply beginning again with a different conversation or discarding the existing developmental record.

The result establishes a working, bounded conversation and recall path, not unrestricted autonomous operation. Other project scopes, external tools, ongoing learning and broader recovery behavior remain separate areas of qualification. Private conversations, protected governance materials and implementation-specific access details remain outside this public record.

Related: [First governed conversation](2026-12-31-first-governed-conversation.md) and [Mnemosyne and Lethe](2026-12-18-governed-memory.md).
