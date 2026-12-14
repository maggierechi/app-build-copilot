# Changelog

Bump the version in both `.cursor-plugin/plugin.json` and `.claude-plugin/plugin.json` whenever a change affects how the co-pilot behaves for developers.

## 1.1.0

- Added the `review-crash-anr` skill: an optional full-codebase audit for crashes, ANRs, and critical bugs.
- Added the `review-code-for-overengineering` skill: an optional audit for unnecessary abstractions and complexity. Report only; it changes nothing until approved.

## 1.0.0

First release.

- One skill, `screen-workflow`, with two modes: interview and implement. The spec's Status picks the mode, so a build request on a `draft` spec goes back to the interview.
- Claude Code installs as a plugin from this repo's marketplace (`/plugin marketplace add`). Cursor loads it as a local or team plugin.
- Rules live in the top-level `rules/` folder: Cursor loads them as rules, and both tools read them in implement mode.
- Questions use 2 options plus "Skip" and "I do not know", so they fit both question pickers (4 options max).
- The Figma read pass reads comment threads (`get_comments`) and prototype reactions (`get_interaction_context`).
- Implement proposes the screen and layout names, uses the spec's Figma link by default, and checks that the module builds before marking `implemented`.
- Includes a spec template and `examples/sample-spec.md`.
