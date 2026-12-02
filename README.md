# Synkairo

**Temporal Awareness for AI Agents**

*Give your agents a sense of time.*

Synkairo is an open-source, MIT-licensed plugin designed to give AI agents a meaningful understanding of time—not merely the ability to retrieve the current timestamp, but the ability to reason about time, duration, sequence, continuity, history, and temporal relationships.

AI agents can process enormous amounts of information while lacking a reliable understanding of when things happened, how much time has passed, how events relate chronologically, or what has changed since their last interaction.

Synkairo aims to address that limitation.

## Vision

The goal of Synkairo is to provide AI agents with a reusable temporal-awareness capability that allows them to understand and reason about their activities and the world around them through a temporal perspective.

This goes beyond clock access and timestamp retrieval.

Synkairo is intended to help agents understand:

- **Current time:** Awareness of the present, including timezone and clock reliability.
- **Elapsed time:** How much time has passed since an event, action, or interaction.
- **Duration:** How long tasks, activities, and processes take.
- **Sequence:** The chronological ordering of events and activities.
- **Continuity:** What happened between interactions, sessions, and periods of inactivity.
- **Historical context:** How current circumstances relate to previous events.
- **Temporal relationships:** Whether events occurred before, after, during, or concurrently with one another.
- **Multi-agent activity:** Awareness of the timing and progression of activities across cooperating agents.
- **Prediction and planning:** Using temporal information to estimate durations, anticipate events, and plan future activities.
- **Temporal reasoning:** Understanding how the passage of time affects decisions, priorities, expectations, and context.

## Architecture and Integration

Synkairo is being designed as an independent plugin following the open plugin standard used by the Standing Rules Database Plugin.

Its architecture is intended to be:

- **Agent-independent:** Designed to work across compatible AI agent platforms.
- **Provider-independent:** Able to obtain historical information from different memory systems through standardized integrations.
- **Modular:** Temporal capabilities can be extended without requiring changes to the entire system.
- **Standalone-capable:** Basic temporal awareness must work without an external memory system.
- **Extensible:** Additional reasoning, prediction, and temporal intelligence capabilities can be introduced over time.

### Synmory Integration

Synkairo is being developed as a companion project to Synmory, an independent AI agent memory and learning system.

The responsibilities are deliberately separate:

- **Synmory:** Provides persistent memories, historical events, session records, task histories, and accumulated knowledge.
- **Synkairo:** Interprets temporal information and provides agents with temporal awareness and reasoning capabilities.

When integrated, Synkairo can use Synmory as a historical information provider.

However, Synmory is not a requirement. Synkairo must remain independently useful with other memory providers or without persistent historical memory.

Neither project should depend on the other to function.

## Design Principles

1. Time awareness must extend beyond retrieving the current time.
2. Historical information should have a clearly defined authoritative owner.
3. Temporal reasoning must account for uncertainty and incomplete information.
4. Absolute timestamps, relative time, durations, and event ordering must be handled consistently.
5. Agents should receive relevant temporal context without unnecessary context-window consumption.
6. The system must distinguish known facts from estimates and predictions.
7. Temporal awareness must remain useful across agent sessions and, where supported, across multiple agents.
8. Host integration must use the open plugin standard rather than proprietary agent-framework dependencies.

## Development Status

**Status: Architecture and specification development**

Synkairo is currently in its design stage. The architecture, interfaces, integration requirements, and implementation roadmap are being developed before implementation begins.

No production-ready functionality is currently claimed.

## License

Synkairo is released under the [MIT License](LICENSE).

---

*Synmory gives agents continuity of knowledge. Synkairo gives agents continuity of time.*
