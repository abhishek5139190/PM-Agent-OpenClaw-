---
name: pm-story-writer
description: "Turn a PRD (Product Requirements Document) into structured, engineer-ready user stories with acceptance criteria."
metadata:
  {
    "openclaw":
      {
        "emoji": "📋",
      },
  }
---

# PM Story Writer

Converts a PRD into a set of user stories that an engineering team could pick up directly.

## When to use (trigger phrases)

- "turn this PRD into user stories"
- "generate user stories from PRD.md"
- "break this PRD down into stories"
- "write stories for this feature"

## Workflow

1. **Read the whole PRD first.** Don't start drafting stories from the first section — requirements referenced in one place are often qualified or constrained elsewhere in the doc.

2. **Extract the skeleton:**
   - Problem statement / why this exists
   - Target users / personas
   - In-scope goals and features
   - Explicit non-goals / out-of-scope items (don't write stories for these)
   - Constraints (technical, legal, timeline)

3. **Group by epic.** Cluster related requirements under an epic (a feature area), not one flat list. Use the PRD's own section structure as a starting point for epics when it has one.

4. **Draft one story per discrete, independently-shippable unit of behavior.** Use the INVEST bar:
   - **I**ndependent — doesn't hard-depend on an unwritten story
   - **N**egotiable — describes an outcome, not an implementation
   - **V**aluable — ties back to a user or business need in the PRD
   - **E**stimable — an engineer could size it without more clarifying questions
   - **S**mall — one sprint or less; split anything bigger
   - **T**estable — has verifiable acceptance criteria

   If a requirement is too big for one story, split it and say so. If two requirements are really one story, merge them.

5. **Write acceptance criteria in Given/When/Then form.** Base every criterion on something the PRD actually states or clearly implies. Do not invent edge-case handling the PRD is silent on — instead, add it to Open Questions (step 7).

6. **Assign priority.** Use P0/P1/P2 if the PRD gives priority signals (must-have vs. nice-to-have language, phased rollout, etc.); otherwise use MoSCoW and say which you inferred vs. which the PRD stated explicitly.

7. **Track open questions.** Anything the PRD doesn't answer but a story needs (edge cases, error states, exact copy, permissions) goes in a dedicated "Open Questions" section at the end of the output — not baked silently into a story's acceptance criteria.

8. **Output.** Write the result to `stories.md` (or the path the user specified) using the format in `references/story-format.md`. Group stories by epic, in priority order within each epic.

9. **Summarize.** After writing the file, tell the user: story count, epic count, and the number of open questions raised. Don't paste the whole file back into chat unless asked.

## Quality bar

- Every story has: ID, title, "As a / I want / so that", acceptance criteria, priority.
- No story invents a requirement the PRD doesn't support.
- No PRD requirement is silently dropped — if something doesn't fit a story, it goes in Open Questions instead of disappearing.

## Reference

See `references/story-format.md` for the exact output template, and `examples/` for a worked PRD → stories example.
