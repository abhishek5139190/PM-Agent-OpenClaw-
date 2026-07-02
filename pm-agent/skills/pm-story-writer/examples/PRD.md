# PRD: Saved Filters for Team Inbox

## Problem

Support agents using Team Inbox rebuild the same filter combinations (status + assignee + tag) multiple times a day. There's no way to save a filter and reuse it, so agents either keep a scratch doc of filter strings or just re-click the same five filters every morning.

## Goals

- Let a user save the current filter combination (status, assignee, tag, date range) as a named "Saved Filter."
- Let a user apply a saved filter with one click from the inbox sidebar.
- Let a user rename or delete their own saved filters.
- Saved filters should be usable as the default view when the inbox loads.

## Non-goals

- Sharing saved filters with other team members is out of scope for this release.
- Saved filters do not support arbitrary boolean logic (AND/OR combinations beyond the existing filter fields) — only the existing filter fields, combined with implicit AND, same as today's filter bar.

## Users

- **Support agent**: the primary user. Wants to get to "my open tickets from this week" in one click.
- **Team lead**: reviews saved filters agents create, no special permissions in this release beyond being a normal agent.

## Requirements

1. A "Save current filter" action is available from the filter bar whenever at least one filter is active.
2. Saving requires a name; names must be unique per user (not globally unique).
3. Saved filters appear in a new "Saved Filters" section in the inbox sidebar, listed in the order created.
4. Clicking a saved filter applies it immediately, replacing whatever filter state was active.
5. Each saved filter has a rename and delete action, accessible via a context menu on hover.
6. A user can mark exactly one saved filter as their "default view" — when set, the inbox loads with that filter applied instead of the unfiltered view.
7. Saved filters are per-user; each agent only sees their own.
8. There is a limit of 20 saved filters per user.

## Constraints

- Must ship within the existing inbox sidebar UI; no new top-level navigation section.
- Must work on both the web app and the mobile app.
