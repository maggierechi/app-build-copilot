# Screen: Saved Items

> Example of a `ready` spec. Shows the level of detail the interview should reach. Not from a real project.

| Field | Value |
|-------|-------|
| Status | ready |
| Kind | update |
| Figma | `https://www.figma.com/design/<file>/<name>?node-id=<node>` |
| Owner | |
| Related screens | item-detail, settings |
| Last updated | 2026-01-15 |

## Purpose

Shows the items the user saved, so they can reopen or remove them.

## Entry points

- Bottom navigation, "Saved" tab
- After saving an item, the confirmation message's "View" action

## Design notes (from Figma)

- Swipe a row left to remove it (interaction note).
- The confirmation message hides after 3 seconds (development note).
- The empty state uses the illustration drawn in the design.

## Layout notes

- Rows show the item's thumbnail, title, and saved date.

## Viewport

Adapts to all screen sizes. Do not design or ask for a separate tablet layout.

## Content extremes

- Titles wrap to two lines, then end with an ellipsis.
- The list can hold hundreds of items; it loads more as the user scrolls.

## Interactions

| Element | Action | Result | Notes |
|---------|--------|--------|-------|
| Item row | tap | Opens item-detail | |
| Item row | swipe left | Removes the item and shows "Removed" with Undo | Undo restores it in the same position |
| Sort button | tap | Opens a sheet: newest first, oldest first, A–Z | Choice is remembered |

## States

| State | What the user sees | Trigger |
|-------|--------------------|---------|
| Default | The list of saved items | At least one item saved |
| Loading | Placeholder rows | First load only, not when returning to the tab |
| Empty | Illustration, "Nothing saved yet", and a "Browse" button that opens the home tab | No saved items |
| Error | "Couldn't load your saved items" with Retry | Load fails; cached items stay visible if there are any |
| Disabled / gated | N/A | |

## Navigation

| From | To | When |
|------|----|------|
| This screen | item-detail | Tap a row |
| This screen | Home tab | Tap "Browse" in the empty state |

## Data / APIs

- Saved items come from the existing saved-items repository; removing an item calls its remove method.

## Permissions

- Every signed-in user can remove their own items. No other actions.

## Out of scope / unchanged

- Saving an item from item-detail works as it does today.

## Open questions

- [x] Should removing an item ask for confirmation? → No, Undo is enough (developer, 2026-01-14).
