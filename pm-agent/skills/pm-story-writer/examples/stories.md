# User Stories: Saved Filters for Team Inbox

Source PRD: `PRD.md`
Generated: 2026-07-02

## Epic: Save & Manage Filters

### STORY-1: Save current filter as a named saved filter

**As a** support agent
**I want** to save my current filter combination with a name
**So that** I can reapply it later without rebuilding it

**Priority:** P0 (PRD-stated core capability)

**Acceptance Criteria:**

- Given at least one filter is active on the filter bar, when I open the filter bar, then a "Save current filter" action is visible.
- Given no filter is active, when I open the filter bar, then the "Save current filter" action is not available.
- Given I choose "Save current filter" and enter a name, when I confirm, then the filter is saved and appears in my Saved Filters sidebar section.
- Given I enter a name matching an existing saved filter name of mine, when I try to save, then I'm blocked and told the name is already in use.

**Notes:** Exact validation UX (inline vs. on-submit) not specified — see Open Questions.

---

### STORY-2: Enforce 20 saved filter limit

**As a** support agent
**I want** to be prevented from saving more than 20 filters
**So that** my saved filters list stays manageable

**Priority:** P1 (inferred — a constraint, not a stated value driver)

**Acceptance Criteria:**

- Given I already have 20 saved filters, when I try to save a new one, then the save action is blocked with a message telling me I've reached the limit.
- Given I have fewer than 20 saved filters, when I save a new one, then it succeeds normally.

**Notes:** Exact blocked-state messaging/UX not specified — see Open Questions.

---

### STORY-3: Rename a saved filter

**As a** support agent
**I want** to rename one of my saved filters
**So that** I can keep the label accurate as my workflow changes

**Priority:** P1 (PRD-stated)

**Acceptance Criteria:**

- Given I hover a saved filter in the sidebar, when I open its context menu, then a Rename action is available.
- Given I rename a saved filter to a name matching another of my saved filters, when I confirm, then the rename is blocked (same uniqueness rule as saving).
- Given I rename a saved filter to a new unique name, when I confirm, then the sidebar reflects the new name immediately.

---

### STORY-4: Delete a saved filter

**As a** support agent
**I want** to delete a saved filter I no longer need
**So that** my saved filters list doesn't accumulate clutter

**Priority:** P1 (PRD-stated)

**Acceptance Criteria:**

- Given I hover a saved filter in the sidebar, when I open its context menu, then a Delete action is available.
- Given I delete a saved filter, when I confirm, then it's removed from my Saved Filters sidebar section immediately.

**Notes:** Behavior when the deleted filter is the current default view is not specified — see Open Questions.

---

## Epic: Apply Saved Filters

### STORY-5: View saved filters list in sidebar

**As a** support agent
**I want** to see all my saved filters listed in the inbox sidebar
**So that** I can find and reuse them without leaving the inbox

**Priority:** P0 (PRD-stated)

**Acceptance Criteria:**

- Given I have one or more saved filters, when I open the inbox, then I see a "Saved Filters" section in the sidebar.
- Given saved filters exist, when a new one is added, then it appears in the order it was created.

**Notes:** Whether the section is hidden or shown-empty with zero saved filters is not specified — see Open Questions.

---

### STORY-6: Apply a saved filter with one click

**As a** support agent
**I want** to click a saved filter to apply it
**So that** I can jump straight to the ticket set I care about

**Priority:** P0 (PRD-stated)

**Acceptance Criteria:**

- Given a saved filter in the sidebar, when I click it, then the inbox list updates to show only tickets matching that filter combination.
- Given a different filter (saved or ad hoc) is currently active, when I click a saved filter, then it fully replaces the previous filter state.

---

### STORY-7: Set a saved filter as default view

**As a** support agent
**I want** to mark one saved filter as my default view
**So that** the inbox opens directly to the ticket set I check first, without me clicking anything

**Priority:** P1 (PRD-stated)

**Acceptance Criteria:**

- Given I have at least one saved filter, when I mark it as my default view, then it becomes my one default.
- Given I already have a default view set, when I mark a different saved filter as default, then the previous default is unset and the new one becomes default.
- Given I have a default view set, when I open the inbox, then it loads with that saved filter already applied instead of the unfiltered view.

---

### STORY-8: Saved filters are private to each user

**As a** support agent
**I want** my saved filters to be visible only to me
**So that** my personal workflow shortcuts don't clutter or mix with my teammates'

**Priority:** P0 (PRD-stated; sharing explicitly out of scope)

**Acceptance Criteria:**

- Given two different agents each have saved filters, when either agent opens their sidebar, then they see only their own saved filters, never a teammate's.

---

### STORY-9: Saved filters work on the mobile app

**As a** support agent using the mobile app
**I want** the same save/apply/rename/delete/default behavior available there
**So that** my saved filters work the same way regardless of device

**Priority:** P0 (PRD-stated constraint)

**Acceptance Criteria:**

- Given I save, apply, rename, delete, or set a default saved filter on web, when I open the mobile app, then the same saved filters and default view are reflected there.
- Given I perform any of those actions on mobile, when I open the web app, then the change is reflected there too.

**Notes:** Whether mobile needs to replicate the exact hover + context-menu pattern, or just equivalent functionality, is not specified — see Open Questions.

---

## Open Questions

- What happens to a user's "default view" setting when the saved filter it points to is deleted? (blocks STORY-4)
- Is the "Saved Filters" sidebar section hidden or shown-empty when a user has zero saved filters? (blocks STORY-5)
- What is the exact UX/copy for the "name already in use" and "20 filter limit reached" blocked states? (blocks STORY-1, STORY-2)
- Does mobile need to replicate the hover + context-menu interaction pattern, or just equivalent functionality via a mobile-appropriate UI (hover isn't a mobile concept)? (blocks STORY-9)
