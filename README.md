# rightsized-agents

A Claude skill that designs a **cost-optimized, right-sized multi-agent AI team** for any workflow.

- Picks the minimum number of agents, each locked to one model (Claude Opus 5.5, Sonnet 5.5 or Haiku 5.5; never Fable).
- Opus plans and diagnoses, Sonnet executes and checks, Haiku triages (only when volume justifies it).
- Produces a shared `AGENTS.md`, 60–90 word agent prompts, an end-to-end handoff flow and the automations needed.
- **Always asks first:** if no details or only some details are given, it asks for the missing ones and waits before designing.

Built for multi-bot workspace apps (OpenMausBot / GrokBot style), but works in any Claude client that supports skills.

## Install

**Claude Code**
```bash
git clone https://github.com/botwrights/rightsized-agents
cp -r rightsized-agents/skills/rightsized-agents ~/.claude/skills/
```

**Claude.ai:** zip the `skills/rightsized-agents` folder and upload it under Settings → Capabilities → Skills.

## Use
> Design an agent team for triaging and answering support emails, about 50 a day.

The skill will ask for anything missing (tools, hard limits, platform), then output the roster, `AGENTS.md`, prompts, flow and automations.

## Layout
```
skills/rightsized-agents/
├── SKILL.md                     # entry point and steps
├── references/
│   ├── intake-questions.md      # what to ask when details are missing
│   ├── defaults.md              # used only when the user says "use defaults"
│   ├── rules.md                 # design rules
│   └── output-format.md         # required output sections
└── templates/
    └── AGENTS.md                # shared root context template
```
