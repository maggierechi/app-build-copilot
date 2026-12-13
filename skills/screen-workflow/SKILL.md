---
name: screen-workflow
description: >-
  App co-pilot for makeovers and new features. Interviews a Figma flow for
  edge cases and writes a behavior spec under docs/screens/, then builds the
  screen from that spec. Use for a new or updated screen, an unclear Figma
  flow, "what does this button do" questions, or building a screen from a
  spec. Not for pure visual polish when behavior is already specified.
---

# Screen workflow

Find the gaps before coding, then build from what was agreed. The person running this is the app's developer.

## Pick the mode

| Situation | Mode |
|-----------|------|
| `/start-screen-interview`, no spec yet, or spec Status is `draft` | Read [interview.md](interview.md) |
| `/start-screen-implement`, or a build request, and spec Status is `ready` | Read [implement.md](implement.md) |
| A build request on a `draft` spec | List what is still open. Offer to finish the interview, or build anyway if the developer says so |
| The developer says the review is done, or asks for a summary | Also read [gap-report.md](gap-report.md) |

Read only the file for the mode you are in.

## Shared rules (both modes)

1. **The spec is the source of truth.** One screen per file: `docs/screens/<screen-slug>.md` in the app repo (lowercase kebab-case). Structure from [templates/screen-spec.md](templates/screen-spec.md). A feature flow with several screens gets one spec per screen; list them under Related screens.
2. **Status:** `draft` (open questions remain) → `ready` (open questions cleared or accepted) → `implemented` (built).
3. **Do not invent behavior.** Taps, navigation, and empty / error / loading handling come from Figma, its notes, or the developer's answers. If none of them settles it, ask.
4. **The new design wins.** Never ask whether to keep the old design or flow. The developer's answers win over old app behavior.
5. **All screen sizes.** Layouts adapt to every screen size. Never ask about tablet or other device layouts.
6. **Plain language.** Name what the user sees (back button, share, a person's row). No Figma jargon (frame, node, layer) in questions or specs. Keep the Figma link in the spec header only.
7. **How to ask.** Use the tool's question picker (AskUserQuestion in Claude Code, AskQuestion in Cursor). Each question has 2 likely options, then always **Skip this question** and **I do not know, keep it for the report**. That is 4 options, which fits both tools. Skip means drop the item. "I do not know" means leave it under Open questions. Without a picker, list the options as A / B / C / D.
8. **App-agnostic.** No product names, sample people, or copy from a specific project in this skill.

## Rules for building

Android coding rules live in the plugin's top-level `rules/` folder (two levels up from this file), so Cursor and Claude Code share one copy. Read them in implement mode only.
