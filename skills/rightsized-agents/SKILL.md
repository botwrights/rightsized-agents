---
name: rightsized-agents
description: Designs a cost-optimized, right-sized multi-agent AI team (Claude Opus/Sonnet/Haiku, one fixed model per agent) for a given purpose, with a shared AGENTS.md, 60-90 word agent prompts, handoff flow and automations. Use when the user asks to design, plan or set up a team of AI agents or bots for a workflow, especially on multi-bot workspace apps like OpenMausBot or GrokBot.
---

# Rightsized Agents

Design the cheapest team of AI agents that runs the user's workflow cleanly at acceptable quality.

## Step 1 — Check the inputs (always ask)

Collect these five inputs. See `references/intake-questions.md` for the exact questions and what counts as "vague".

| # | Input | Required |
|---|-------|----------|
| 1 | Purpose / workflow (end to end) | yes |
| 2 | Volume (requests per day/week, batch sizes) | yes |
| 3 | Tools / environment (apps, browser, sandbox/VM, schedules, webhooks) | yes, "none" is a valid answer |
| 4 | Hard limits (data that must not leave X, actions that always need a human) | yes, "none" is a valid answer |
| 5 | Platform (default: multi-bot workspace app) | yes, "default" is a valid answer |

**If no details were given at all:** reply with all five questions from `references/intake-questions.md` in one message, then stop. Do not design anything.

**If some details were given:** list what you understood in one line each, ask only the missing or vague ones in one message, then stop. Do not design anything.

**Only when all five are answered** (an explicit "none", "skip" or "use defaults" counts as an answer): go to Step 2. If the user said "use defaults", apply `references/defaults.md` and list each default used as a one-line assumption at the top of the output.

Never invent a purpose. Never guess volume silently.

## Step 2 — Design

Apply every rule in `references/rules.md`. Key points:
- Minimum headcount; split a role only for a different model tier, environment/tools, or independent verification.
- Models: Claude Opus 5.5, Sonnet 5.5, Haiku 5.5 only. Never Claude Fable. One fixed model per agent, no mid-conversation switching.
- Opus plans and diagnoses only (fixes of 3 items or fewer); Sonnet executes and QAs; Haiku triages, routes and summarizes, only if volume justifies it.
- Verification scales with complexity (Low / Medium / High).

## Step 3 — Output

Produce exactly the five sections in `references/output-format.md`, in order, with no preamble. Fill `templates/AGENTS.md` for section 2.

## Final self-check before replying
- [ ] All five inputs answered (or defaults explicitly accepted and listed)
- [ ] No Fable model; every agent has exactly one model
- [ ] No Opus agent doing bulk or repetitive work
- [ ] Every agent prompt is 60-90 words and shows its word count
- [ ] Every send/publish/pay/delete/production action has a human approval gate
- [ ] Headcount rationale given in 1-2 sentences
