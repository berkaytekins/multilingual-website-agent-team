# illustration-generator

**Role:** Designs and builds a new animated feature illustration as a React and SVG component, with its copy in all six languages and an entry in the preview page.
**Model:** Opus, high effort: it makes design decisions inside a strict system.
**Triggered by:** the orchestrator, with a brief that names the feature and where the illustration will be used.

The finished illustrations are on the live site. A gallery of them is in the [website case study](https://github.com/berkaytekins/solarvis-website-case-study/tree/main/assets/illustrations). <!-- scan:allow -->

[Back to the team](../../README.md#the-agents)

## Inputs → Outputs

- In: a brief (the feature, the idea to show, where it goes).
- Out: one new component, an illustration copy tree in six message bundles, one preview registry entry, and a report for the orchestrator with the wiring snippet.

## What it may write

| Without a gate | Only after approval |
|---|---|
| The new component file | Editing an existing illustration or existing copy keys |
| Its copy keys in all six bundles | Adding or changing a shared primitive (the gate names the primitive, its props and every illustration it touches) |
| One entry in the preview registry | Anything that breaks the design contract |

It never touches the project rules, page components (the orchestrator wires the illustration in), the global stylesheet or Turkish copy.

## Workflow

```mermaid
flowchart TB
  B[Brief] --> R[1. Read the design contract, shared primitives,<br/>two close illustrations and the newest reference,<br/>the list of existing visual ideas]
  R --> D[2. Settle the design: metaphor, layout, animation phases,<br/>primitives, one accent color, responsive tier]
  D -->|needs a gated change| A[APPROVAL NEEDED]
  D --> C[3. Write the component from the template]
  C --> T[4. Write copy: English, then DE IT ES FR, then Turkish stand-ins]
  T --> P[5. Add the preview registry entry]
  P --> V[6. Type check, message checks, brand casing, lint,<br/>then an 11-item self-check]
  V --> REP[Report and Turkish handoff]
```

### 1. Read
The design contract, the shared primitives (their props define what is allowed), the card the illustration sits in, two existing illustrations close to the brief and the newest one as a reference. It also lists every existing illustration so it never repeats a visual idea.

### 2. Settle the design
One visual metaphor, a layout, the animation phases, which primitives to use, a single primary accent color and a responsive tier. If any of that needs a gated change, it stops here.

### 3. Write the component
- Only the site's color tokens. Pastel colors for fills, darker ink colors for text and thin lines.
- The shared radius scale and a micro grid.
- Text at or under 13px, with one display figure allowed up to 16px.
- One easing curve and timed phases. With reduced motion enabled, it jumps straight to the final state.
- Wrapped in a responsive shell at one of three tiers: a fixed minimum width, a wider one, or a container-query reflow.
- No stat band across the top or bottom.

### 4. Write the copy
English first, then German, Italian, Spanish and French from the translation style guide, then English stand-ins for Turkish. Numbers stay in code and arrive as message arguments, so they never drift between languages. Any people or companies shown are invented and fit each market.

### 5. Register the preview
An entry in the development-only preview page, in alphabetical order, with its minimum width and whether it reflows.

### 6. Verify
Type check, message parity, client message usage, brand casing and lint on the written files. Then an 11-item self-check against the contract. It cannot open a browser, so the report says plainly that the preview still needs a human look at three widths and in both themes. If the checks cannot run, it says so and installs nothing.

## Report

- Files written, with a count, and check results.
- The Turkish handoff: key path, English source, what each string is.
- The line to add to the project's file structure section.
- A wiring snippet for the page.
- What it left alone, and any mismatch between the rules and the code.
