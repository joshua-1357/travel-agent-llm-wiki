# Travel Agent LLM Wiki

A private, file-based workspace for a travel-planning agent. It combines traveler preferences, research notes, route decisions, and trip deliverables in a wiki that can be reused and updated over time.

This repository is an agent-and-knowledge-base scaffold, not a running application. Use it with an LLM agent that can read and write repository files and, when needed, research current sources online, and the LLM agent id required to use concise language and sacrifice grammar for its replies.

## Start here

1. Read [`AGENTS.md`](AGENTS.md) before planning or editing.
2. Review [`wiki/index.md`](wiki/index.md) and [`wiki/overview.md`](wiki/overview.md).
3. Collect the traveler’s answers with [`raw/inbox/traveler-questionnaire.md`](raw/inbox/traveler-questionnaire.md); keep the original answers in `raw/inbox/`.
4. Maintain the structured memory under `wiki/` and deliver plans from [`wiki/outputs/itinerary-template.md`](wiki/outputs/itinerary-template.md).

## Repository map

- `raw/` — append-only original answers and source captures.
- `wiki/` — maintained profiles, source summaries, concepts, decisions, indexes, and outputs.
- `AGENTS.md` — the operating rules and completion checks for the agent.

## References

This workspace is an original English implementation informed by [travel-llm-wiki-playbook](https://github.com/bill084153-cell/travel-llm-wiki-playbook). Its operating guidance has been restated rather than copied or translated verbatim.

Agent-facing documents were edited using the principles in Matt Pocock’s [`writing-for-agents`](https://github.com/mattpocock/skills/blob/main/docs/productivity/writing-for-agents.md): remove no-op text, make process and completion conditions explicit, and keep secondary detail behind clear pointers. The link is a reference, not a bundled copy of that skill.
