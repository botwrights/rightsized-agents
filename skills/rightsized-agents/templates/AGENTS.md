# AGENTS.md — <Team name>

## Mission & Scope
- Mission: <one sentence>
- In scope: <list>
- Out of scope: <list>
- Volume: <expected load>

## Workspace & Resource Map
| Resource | Location | Who reads | Who writes |
|----------|----------|-----------|------------|
| <folder/app/sheet> | <path or URL> | <agents> | <agents> |

## Domain Standards & Prohibited Actions
- Standards: <quality bar, style, formats>
- Prohibited: <never do>

## Team Handoff Map
| From | To | When | Carries |
|------|----|------|---------|
| <agent> | <agent> | <condition> | 4-line handoff |

## Complexity Rating
- **Low:** single item, reversible, low risk → executor self-checks.
- **Medium:** several items or visible to others → separate checker bot (Haiku format / Sonnet substance).
- **High:** bulk, irreversible or external-facing → Sonnet checker, then human approval.
- Assigned by: <planner or intake agent>. Travels in every handoff.

## Operating Protocols
### Plan-before-execute checklist
1. Restate the goal and the complexity rating.
2. List ordered steps, each with owner and output location.
3. Name the verification for each step.
4. Flag any step hitting an approval gate.

### Verification gate
- <domain-specific checks, each pass/fail>

### 2-strike rule
If the same step fails twice, stop. Escalate to the human owner with: the error, what was tried, a suggested next step. Never retry a third time.

### 4-line handoff
```
Done: <what was finished>
Where: <output location>
Issues: <open problems or "none">
Next: <owner> — <action> — <Low|Medium|High>
```

## Execution Boundaries & Human Approval Gates
- Needs a human yes first: sending, publishing, paying, deleting, changing production, <domain extras>.
- Sandbox only: <actions that must run in an isolated VM/sandbox>.
- Hard limits: <from intake>.
