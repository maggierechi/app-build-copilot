# App Build Copilot

A Claude Code / Cursor plugin that helps Android developers turn Figma designs into working screens without guessing.

Figma usually shows the happy path. This plugin reads your Figma flow, asks you about everything the design leaves out (errors, empty states, loading, long text, dead ends), and writes the answers into a spec file. It then builds the screen from that spec and only stops to ask when something actually blocks it.

**Two commands:**

- `/start-screen-interview`: questions only, no code. Produces `docs/screens/<screen>.md`.
- `/start-screen-implement`: builds the screen once its spec is `ready`.

Supports View XML, Jetpack Compose and Compose Multiplatform.

## Why

Designs usually cover the happy path and can miss edge cases. Empty, error, and loading states, dead ends, and notes that disagree with the design only show up mid-build, and then the AI guesses, or you stop to ask. Building screen by screen without the whole flow can also break settled features.

The co-pilot moves those questions before the first line of code, and keeps the answers in a spec file the build follows.

## How it works

```mermaid
flowchart LR
  subgraph Entry["Entry"]
    CI["/start-screen-interview"]
    CB["/start-screen-implement"]
  end

  R{"SKILL.md<br/>Check mode selection"}

  subgraph Modes["Modes"]
    INT["interview.md<br/>reads Figma, asks edge cases<br/>no code"]
    GAP["gap-report.md<br/>for PM and design"]
    IMP["implement.md<br/>builds from spec + Figma<br/>asks only about blockers"]
  end

  subgraph Repo["App repo"]
    SPEC[("docs/screens/#lt;screen#gt;.md<br/>draft → ready → implemented")]
    ARCH["docs/architecture.md"]
  end

  FIG["Figma MCP"]
  RULES["rules/android_*.mdc"]

  CI --> R
  CB --> R
  R -- "no spec / draft" --> INT
  R -- "ready" --> IMP
  INT -- "review done" --> GAP
  INT -- "writes" --> SPEC
  INT -. "reads" .-> FIG
  IMP -- "reads" --> SPEC
  IMP -. "reads" .-> FIG
  IMP -- "reads" --> RULES
  IMP -- "first build writes" --> ARCH
```

The spec's **Status** keeps the two steps connected: asking to build a `draft` spec sends you back to the interview first.

## Using it

### 1. Interview (no code)

1. Run `/start-screen-interview` and give the feature name and a Figma link (file + node). Prefer a whole feature flow over single screens.
2. The co-pilot plays back what it sees in the design, then asks only about edge cases: what happens on error, when the list is empty, when text is very long, and so on.
3. Answer with the picker. **Skip this question** drops it. **I do not know, keep it for the report** leaves it open.
4. After each answer the spec in `docs/screens/` is updated.
5. Anything you can't answer yourself: say "the review is done" to get a **Gap Analysis Report** to send to PM and design. Put their answers back in the spec.
6. When no open questions remain, the spec becomes `ready`.

See [examples/sample-spec.md](examples/sample-spec.md) for what a ready spec looks like.

### 2. Implement

1. Run `/start-screen-implement` and name the screen (or its spec).
2. First build in an app: it proposes an architecture for the new design and asks you to confirm, one area at a time, then writes `docs/architecture.md`. Later builds follow that file.
3. It builds from the spec and Figma, asks only when something blocks it, checks the module compiles, and marks the spec `implemented`.

## Working as a team

- **Consider commiting `docs/screens/` and `docs/architecture.md`** to the app repo. Everyone builds from the same specs and architecture, but this depends on the application.
- **The Status is the handoff.** One developer can run the interview and another can build once the spec is `ready`.
- **One screen per spec.** A feature flow produces one spec per screen, linked under Related screens.
- **Don't edit specs to skip the interview.** If something changes, rerun the interview for that screen so the open questions stay honest.

## Install

Prerequisite for both tools: **Figma MCP** connected and signed in.

### Claude Code

```text
/plugin marketplace add maggierechi/app-build-copilot
/plugin install app-build-copilot@app-build-copilot
```

Connect Figma if needed: `claude mcp add --transport http figma https://mcp.figma.com/mcp`, then restart Claude Code. Update later with `/plugin marketplace update app-build-copilot`.

### Cursor

- **Team:** Dashboard → Plugins → Team Marketplace → add this repo, install mode **Default On** or **Required**.
- **Local:** clone or symlink this repo to `~/.cursor/plugins/local/app-build-copilot`, turn on **Allow Local Plugin Imports** if needed, then **Developer: Reload Window**. `screen-workflow` should appear under Customize.

## What's inside

| Path | Role |
|------|------|
| `commands/` | `/start-screen-interview`, `/start-screen-implement`: one-line entry points |
| `skills/screen-workflow/SKILL.md` | Picks the mode and holds the rules both modes share |
| `skills/screen-workflow/interview.md` | Interview mode |
| `skills/screen-workflow/implement.md` | Implement mode |
| `skills/screen-workflow/gap-report.md` | Gap Analysis Report format |
| `skills/screen-workflow/templates/screen-spec.md` | Spec template |
| `skills/review-crash-anr/SKILL.md` | Optional crash, ANR, and critical-bug audit |
| `skills/review-code-for-overengineering/SKILL.md` | Optional overengineering audit, report only |
| `rules/android_*.mdc` | Android coding rules. Cursor loads them as rules; both tools read them when building |
| `examples/sample-spec.md` | A finished spec |

## Optional checks

After a build, run `/review-crash-anr` for a full-codebase audit of crash, ANR, and critical-bug risks. It reports findings by severity with file paths and fix snippets, and does not edit code unless you ask.

Run `/review-code-for-overengineering` to find unnecessary abstractions, overly complex patterns, speculative generality, and redundant layers. It reports each one with a simpler alternative and a risk level, and changes nothing until you approve.

Both checks are still a work in progress, you can contribute or use other available tools. 

## Related

[Product Build Copilot](https://github.com/maggierechi/product-build-copilot) (work in progress) runs a feature-level interview for product engineers on any stack, covering product and engineering gaps. It writes no code.

## Contributing

Change behavior in one place only: shared rules in `SKILL.md`, mode steps in `interview.md` or `implement.md`, coding conventions in `rules/`. Bump the version in both plugin manifests and add a line to [CHANGELOG.md](CHANGELOG.md).
