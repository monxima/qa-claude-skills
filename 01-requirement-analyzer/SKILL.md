---
name: jira-requirement-analyzer
description: >-
  Read a JIRA ticket and judge whether it is actually ready to test. Use when a
  tester says "analyze this ticket", "is this story ready to test", "find gaps in
  JIRA-123", pastes a user story / acceptance criteria, or attaches a requirements
  .md file without a JIRA ticket and wants it pressure-tested.
  Reads the ticket or file, scores it against a readiness checklist, and returns a
  gaps / ambiguities / risks report plus clarifying questions to send back to the author.
license: MIT
metadata:
  author: TheTestingAcademy
  stlc-phase: Requirement Analysis
  version: 1.0.0
---

# JIRA Requirement Analyzer


## When to use
- Someone hands you a JIRA key, story text, or requirements `.md` file and asks "is this ready to test?"
- A grooming / refinement session needs the ambiguities surfaced before estimation.
- Acceptance criteria look thin and you want the holes named before test design starts.


## Workflow

1. **Get the requirements.** Pick the source in this order:
   1. **JIRA key or link given:** fetch it via a connected JIRA / Atlassian / Rovo MCP
      (https://www.atlassian.com/platform/rovo-mcp) or a REST call. If neither is
      reachable, ask the user to paste the ticket body.
   2. **No JIRA ticket, but story / AC text pasted:** use the pasted text.
   3. **No JIRA ticket, but a `.md` file attached or its path given:** read the whole
      file and treat its content as the requirements. Do not ask for a JIRA key.
      If several `.md` files are attached and it is unclear which one holds the
      requirements, ask. Do not treat this skill file as the requirements.
   4. **None of the above:** ask the user for a JIRA key, story text, or `.md` file.

   Never invent ticket content. Capture summary, description, ACs, components,
   linked issues, attachments, and fix version. For file input, mark any field the
   file does not contain as ❌ missing.

2. **Score readiness.**
Walk each requirement and mark
✅ clear /
⚠️ ambiguous /
❌ missing.
Check: testable acceptance criteria, defined error/empty/boundary states, roles &
permissions, non-functional needs (perf, security, a11y, i18n), data & dependencies.

3. **Classify findings**
into three buckets
— Gaps (missing info),
- Ambiguities (two valid readings),
- Risks (what could ship broken). Rate each by impact.

4. **Draft clarifying questions**
addressed to the author — specific, answerable, one topic each

**HUMAN REVIEW GATE (mandatory).**

Present the report as a draft. State what you
assumed and could not confirm.
Ask the tester to confirm or edit before these
questions go to the author;
do not proceed to scenario design until confirmed.

## Output shape
```
## Requirement Analysis — <JIRA-KEY or file name>: <title>
Source: JIRA / pasted text / <file name>.md
Readiness verdict: READY / NOT READY (n blockers)
Gaps            [ ❌ ... ]
Ambiguities     [ ⚠️ ... two readings each ]
Risks           [ impact-rated ]
Questions for the author (numbered, one topic each)
--- HUMAN REVIEW GATE ---
Assumptions / What I could not confirm / "Confirm before I send these to the author"

Create the output dir with in 01JIRA_requirement_analyzer folder,contains Create a light weight HTML page in the /tmp dir, with name jira-analyzed-<ticket-id>.html for all finding as output
(no ticket id: use the .md file name without extension, or "pasted" for pasted text)


```

## Safety & Guardrails
- Never fabricate an acceptance criterion, field, or requirement — a missing item is a
  finding, not a blank to fill.
- Do not rewrite the ticket for the author; surface the gap and ask the question.
- A "READY" verdict is advisory — the author and QA lead own that call.
- Keep every finding traceable to a specific line or absence in the ticket.

##  Anti Hallucination STRICT RULES (MANDATORY)
DO NOT invent features, APIs, error codes, UI elements, or behavior.
DO NOT assume default or "typical" system behavior.
If information is missing or unclear, respond with: "Insufficient information to determine."
Every assertion must be traceable to provided input.
If a detail is inferred, label it explicitly as: "Inference (low confidence)".
Output must be deterministic and repeatable.
