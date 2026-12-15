# JIRA Requirement Analyzer

A skill that judges whether requirements are ready to test. It reads a JIRA ticket, pasted story text, or an attached `.md` file. It returns a report of gaps, ambiguities and risks, plus clarifying questions for the author.

- **STLC phase:** Requirement Analysis
- **Version:** 1.0.0
- **Author:** TheTestingAcademy
- **License:** MIT

## When to use it

- You have a JIRA key, story text or a requirements `.md` file and want to know if it is ready to test.
- A grooming or refinement session needs ambiguities found before estimation.
- Acceptance criteria look thin and you want the holes named before test design.

## Files

| Path | Purpose |
|------|---------|
| [`Requirement Analyzer.md`](<Requirement Analyzer.md>) | The skill instructions |
| [`../Example/`](../Example) | Sample requirement files (`input1.md`, `input2.md`, `input3.md`) |
| [`../Example/output.md`](../Example/output.md) | Sample report produced from those three files |

## Setup

Claude Code loads a skill from a file named exactly `SKILL.md` inside a skill folder. Copy `Requirement Analyzer.md` to:

```
.claude/skills/jira-requirement-analyzer/SKILL.md
```

To read JIRA tickets by key, connect a JIRA, Atlassian or [Rovo MCP](https://www.atlassian.com/platform/rovo-mcp) server. It is not needed for pasted text or `.md` files.

## Usage

Ask in plain words, for example:

- `Analyze PROJ-123`
- `Is PROJ-123 ready to test?`
- Paste a user story or acceptance criteria and ask for it to be pressure-tested.
- Attach a requirements `.md` file, or give its path, and ask for the gaps.

## Where the requirements come from

The skill picks the first source that applies:

1. **JIRA key or link:** fetched through a connected MCP or a REST call. If neither works, it asks you to paste the ticket body.
2. **Pasted story or acceptance criteria text:** used as given.
3. **Attached `.md` file, or its path:** read in full and treated as the requirements. It does not ask for a JIRA key. If several files are attached and it is unclear which one holds the requirements, it asks. It never treats the skill file as the requirements.
4. **None of the above:** it asks for a JIRA key, story text or a `.md` file.

If a JIRA key is given but cannot be fetched, it asks you to paste the ticket. It does not switch to an attached file on its own.

## How it works

1. **Get the requirements** from the source above. Missing fields are marked ❌ and never invented.
2. **Score readiness.** Each requirement is marked ✅ clear, ⚠️ ambiguous or ❌ missing. Checks cover:
   - testable acceptance criteria
   - error, empty and boundary states
   - roles and permissions
   - performance, security, accessibility and localisation
   - data and dependencies
3. **Classify findings** as gaps, ambiguities or risks, rated by impact.
4. **Draft questions** for the author, one topic each.

## Output

```
## Requirement Analysis — <JIRA-KEY or file name>: <title>
Source: JIRA / pasted text / <file name>.md
Readiness verdict: READY / NOT READY (n blockers)
Gaps
Ambiguities (two readings each)
Risks (impact-rated)
Questions for the author
--- HUMAN REVIEW GATE ---
Assumptions / What I could not confirm
```

The skill asks for a lightweight HTML page named `jira-analyzed-<ticket-id>.html`. With no ticket id, the name uses the `.md` file name without extension, or `pasted` for pasted text. Ask for a different format or folder if you want one, for example a `.md` report.

## Human review gate

The report is a **draft**. Confirm or edit it before any question goes to the author. Scenario design does not start until you confirm.

A "READY" verdict is advisory. The author and QA lead make the final call.

## Rules the skill follows

- No invented features, APIs, error codes, UI elements or behaviour.
- No assumed "typical" system behaviour.
- Missing information is reported as "Insufficient information to determine."
- Every finding traces to a line in the input, or to something absent from it.
- Inferences are labelled "Inference (low confidence)".
- The ticket is not rewritten for the author.

## Known issues

- The output instruction names both the `01JIRA_requirement_analyzer` folder and `/tmp`, so the HTML report may be saved in either place. It also sits inside the output template block.
- The skill has no helper script for fetching JIRA tickets. It relies on an MCP server, a REST call it writes itself, or pasted text.
