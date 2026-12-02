---
name: plottwist-gameplay-architecture
description: Implement or refactor Plot Twist gameplay systems, shared interactions, data definitions and playable batches.
---

# plottwist-gameplay-architecture

1. Read the governing specification and issue; identify inputs, authoritative state, outputs, failure paths and dependencies. Keep a small playable end-to-end slice, not a second framework.
2. Keep authored definitions (e.g. ScriptableObjects where appropriate) separate from persistent instance data, simulation and presentation. Use stable IDs, explicit ownership and existing services; prefer simple C# domain logic testable independently of scenes.
3. Validate target, ownership, range, resources and capacity before committing actions. Repeated actions revalidate each time; reject without partial changes. Animation, UI and audio observe authoritative outcomes rather than independently mutating state.
4. Use the existing active clock and persistence boundaries; avoid independent wall-clock timers or scene-only state. Prefer extensible contracts when a near-term dependency needs them, not speculative infrastructure.
5. Demonstrate the intended player loop with the gameplay-testing skill; document dependencies, acceptance results and remaining work.
