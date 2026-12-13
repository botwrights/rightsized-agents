# Design rules

1. **Right-size the team.** Use the minimum number of agents that runs the workflow cleanly. Split a role only when it needs a different model tier, a different environment or tools, or independent verification (rule 6). Don't add an agent "just in case".
2. **Allowed models:** Claude Opus 5.5, Claude Sonnet 5.5 and Claude Haiku 5.5 only. Never Claude Fable.
3. **One fixed model per agent.** Never switch models mid-conversation. If a step needs a different tier, give it its own agent and define the handoff.
4. **Tier allocation:**
   - **Opus:** planning, task breakdown and routing (outputs an ordered checklist); deep root-cause diagnosis; fixes touching **3 items or fewer**. Anything larger is written as a plan for Sonnet to carry out. Never bulk or repetitive work. Leave Opus out if the workflow has no real planning or diagnosis load.
   - **Sonnet:** carrying out plans, bulk creation and updates, independent QA.
   - **Haiku:** intake triage, routing, first-pass format/compliance checks, summaries. Include only if volume makes a cheap front door worth it.
5. **Shared root file + lean prompts.** Everything global goes in one shared `AGENTS.md` in the team folder. Each agent's standing instructions are **60–90 words**, name its fixed model, and point to `AGENTS.md` sections by heading instead of repeating them.
6. **Verification scales with complexity** (defined in `AGENTS.md`):
   - **Low:** single item, reversible, low risk. Executor self-checks against the Verification gate.
   - **Medium:** several items, or visible to others. A separate checker bot reviews (Haiku for format/compliance, Sonnet for substance).
   - **High:** bulk, irreversible, or external-facing. A separate Sonnet checker reviews, then the human approves.
   The planner (or intake bot) assigns the rating; it travels in the handoff.
7. **Protocols** (use exactly):
   - **2-strike rule:** if the same step fails twice, stop and escalate **to the human owner** with the error, what was tried, and a suggested next step. Never retry a third time.
   - **4-line handoff:** `Done:` · `Where:` · `Issues:` (or "none") · `Next:` owner, action, complexity rating.
   - **Human approval gates:** anything that sends, publishes, pays, deletes, or changes production needs a human yes first.
8. **Design for the platform's mechanics** (messages/threads, schedules, app events, shared folder), not a single-chat setup.
