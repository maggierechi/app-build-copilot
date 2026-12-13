# Gap Analysis Report

Write this when the developer says the review is done or asks for a summary. It is what the developer sends to PM and design to close what the interview could not. It does not replace the spec. Do not paste the chat log.

Start with one or two sentences on which flows were reviewed. Then exactly two parts. Leave every checkbox unchecked and every answer blank.

## Part 1: Tactical UI Decisions

One Markdown table and nothing else, for empty, loading, error, long text, long lists, and other standard UI gaps where a probable solution can be proposed. One row per gap. No extra columns. Never add rows about tablet or other device layouts.

| Feature | Identified Gap | Proposed Solution | PM Decision |
|---------|----------------|-------------------|-------------|
| Feature name | What is missing or unclear | The probable UI solution | [ ] Accept<br>[ ] Defer<br>[ ] Back to Design<br>[ ] Custom: ____ |

The PM Decision cell always has exactly these checkboxes, in this order: `[ ] Accept`, `[ ] Defer`, `[ ] Back to Design`, `[ ] Custom: ____`.

If there are no rows, keep the heading and write "None for this review."

## Part 2: Open Business Questions

A numbered list for business logic, exact copy, or product rules that cannot be guessed. Each item is one direct question, followed on its own line by:

* **PM Answer:** [ Type answer here... ]

No proposed solutions here, and none of these in the Part 1 table. If there are none, keep the heading and write "None for this review."
