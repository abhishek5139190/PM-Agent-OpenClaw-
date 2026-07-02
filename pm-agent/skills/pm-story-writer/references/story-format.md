# User story output format

Output is a single Markdown file (default `stories.md`) with this structure:

```md
# User Stories: <Feature/Product Name>

Source PRD: <path or title>
Generated: <date>

## Epic: <Epic Name>

### STORY-1: <Short title>

**As a** <persona>
**I want** <capability>
**So that** <benefit>

**Priority:** P0 | P1 | P2 (state whether inferred or PRD-stated)

**Acceptance Criteria:**

- Given <context>, when <action>, then <outcome>
- Given <context>, when <action>, then <outcome>

**Notes:** <assumptions made, or omit this field if none>

---

(repeat per story, grouped by epic, priority order within each epic)

## Open Questions

- <question the PRD left unanswered, and which story/stories it blocks>
```

## Rules

- Story IDs are sequential across the whole document (`STORY-1`, `STORY-2`, ...), not reset per epic.
- Keep "So that" tied to an actual benefit stated or implied in the PRD — not a generic filler like "so that it works well."
- Acceptance criteria are Given/When/Then bullets, not prose paragraphs.
- Omit the "Notes" field entirely when there are no assumptions — don't write "Notes: None."
- If the PRD has zero open questions after extraction, still include the "Open Questions" heading with "None." underneath, so the reader knows the section was checked, not skipped.
