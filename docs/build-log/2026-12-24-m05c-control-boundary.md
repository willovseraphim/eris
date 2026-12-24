# M05-C | Independent control and access boundary

Milestone: December 24, 2026

The next stage of Eris required more than connecting a language model to a collection of tools. I wanted the runtime to be able to request an action without also having the authority to decide whether that action was permitted.

The architecture separates the replaceable runtime from an independent control boundary. Requests are evaluated against explicit permissions, and authorized actions are executed within defined limits. The system records the outcome, preserves evidence of what actually happened, and provides a mechanism to revoke authority and stop subsequent actions.

During bounded qualification in a disposable environment, we integrated Eris's currently selected runtime harness (Hermes) with its independent broker and confined runner. The harness is replaceable by design; Eris's architecture and governing authority remain independent of it. A synthetic request successfully traversed the actual integration path and returned the expected result. Specific attempts involving an unknown tool and a forged resource reference were rejected. The run verified the resulting audit record, revocation and stop state, and restoration of the test environment.

This is an important distinction: a successful synthetic invocation is not proof that every possible negative case has been qualified. M05-C is closed for bounded implementation and synthetic positive qualification only. Remaining negative-control and historical qualification requirements must be satisfied before live activation or the next implementation milestone. No personal knowledge, production credentials, or live external providers were used.

The project now pauses technical integration while I develop Eris's founding identity and constitutional principles. The objective is to make the system adaptable without surrendering the continuity of identity, knowledge, or human authority.
