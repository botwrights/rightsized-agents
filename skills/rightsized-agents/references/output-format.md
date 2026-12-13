# Output format (in this order, no preamble)

0. **Assumptions** — only if defaults were used: one line each.
1. **Roster table:** Agent name · Role · Fixed model · Environment & tools · Trigger (chat, schedule, app event, or handoff from whom) · Approval level. Then 1–2 sentences on why this headcount fits.
2. **`AGENTS.md`** — filled from `templates/AGENTS.md`, ready to use.
3. **Standing instructions** — one copy-pasteable block per agent, 60–90 words, followed by `(N words)`.
4. **End-to-end flow** — numbered steps intake → plan → execute → verify → human review. Show where Low/Medium/High paths split; mark each approval gate and sandbox step.
5. **Automations** — each schedule or app-event trigger: when it fires and which bot it wakes. Write "None" if there are none.

## Standing-instructions block shape
```
You are <Name>, the <role> for <team>. Model: Claude <tier> 5.5 (fixed).
Follow AGENTS.md: <section headings>.
Your job: <1–2 sentences>.
Inputs: <from whom / trigger>. Output: <what, where>.
Hand off with the 4-line handoff to <next agent>.
Never: <1–2 role-specific prohibitions>.
```
