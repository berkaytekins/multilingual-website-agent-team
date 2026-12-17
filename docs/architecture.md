# Architecture

## Site team: approval protocol

```mermaid
sequenceDiagram
  participant H as Human
  participant O as site-orchestrator
  participant A as Subagent
  participant V as site-verifier

  H->>O: request
  O->>A: self-contained brief (goal, files it may edit, what to leave alone, decisions so far)
  A->>A: audit, plan
  A-->>O: APPROVAL NEEDED: files, current, proposed, reason, open decisions
  O->>H: relayed unedited (plus any hard-rule problem it sees)
  H->>O: decision, item by item
  O->>A: resume the same agent with the decision
  A->>A: write, run its gates
  A-->>O: files written, gate results, handoffs, what it left alone
  O->>V: the diff, not the conclusion
  V-->>O: PASS / FAIL / PASS WITH NOTES
  O->>H: branch and pull request
```

Resuming the same agent matters. A new agent would not have the audit behind the proposal.

## Site team: order of work

```mermaid
flowchart TB
  O[Orchestrator: routes, components, English copy] --> P1
  subgraph P1[In parallel, on separate files or key trees]
    L[locale-copy-editor: DE IT ES FR]
    T[Turkish copy worker]
  end
  P1 --> M[meta-editor: all meta handoffs]
  M --> P2
  subgraph P2[In parallel]
    S1[schema-markup-generator]
    S2[sitemap-generator]
  end
  P2 --> V[site-verifier]
```

### Briefs
Every brief stands on its own: the goal and who the page is for, the files and key paths the agent may edit, what it must leave alone, where the English source is, the human's decisions in their own words, and what was already ruled out.

### Handoffs
- **Turkish handoff.** Any agent that needs Turkish text writes an English stand-in and lists it: key path, English source, what the string is.
- **Meta handoff.** Any agent that creates a page without a meta title lists it for `meta-editor`.
- An open handoff means the task is not done and no pull request is opened.

## Build gates

```mermaid
flowchart LR
  G0[Generate OG images] --> G1[hreflang] --> G2[message key parity] --> G3[client message usage] --> G4[brand casing] --> G5[internal links] --> G6[consent defaults] --> B[Build]
```

| Gate | What it checks |
|---|---|
| hreflang | Every localized page points to all its siblings and to `x-default`, and every target exists |
| Message key parity | All six bundles have the same keys and placeholders |
| Client message usage | Client components only use message namespaces that are actually sent to the client |
| Brand casing | Product and brand names are written the same way everywhere |
| Internal links | Every internal link resolves to a real localized route |
| Consent defaults | Tracking starts denied until the visitor chooses |

Outside the build: a meta check that reads the rendered `<head>` of every sitemap URL, a JSON-LD check that validates what a page actually serves, and IndexNow, which agents may only run as a dry run.

## Content team: pipeline

```mermaid
flowchart TB
  P[Preflight: fresh site copy, style guide identical to the site's] --> S0
  S0[0. Cannibalization check] --> S1[1. Keyword refresh]
  S1 --> S2[2. English draft, no product in the body]
  S2 --> S2b[2b. Closing product section, at most about 15% of the body]
  S2b --> G1{{HARD GATE 1: human review of the draft}}
  G1 --> G2{{HARD GATE 2: human decides the locale set}}
  G2 --> S5[5. Translate exactly that set]
  S5 --> S6[6. Link and claim audits in parallel]
  S6 -->|FAIL| S2
  S6 --> S7[7. Glossary gaps]
  S7 --> S8[8. Branch and pull request on the site repo]
  S8 --> S9[9. Pipeline state and calendar sync]
  S9 -.about four weeks after publish.-> R[Performance review: queries won vs targeted]
  R --> RF[Refresh brief → content-refresher → its own PR]
```

### The locale decision
There is no default. A post can be global (all six languages), local (English plus one market) or native only (one non-English locale). The writer may recommend a set, but the human decides, and the decision is stored with its rationale. The translator writes exactly that set and never pads it.

### The deletion test
The body of a post must stand on its own without the product. The product appears once, in a closing section written by a separate agent after the body exists. A second audit checks every product claim against what the product actually does, and requires an honest limits paragraph.

## Failure handling

- A failing gate blocks the build. A `FAIL` from the verifier goes back to whoever wrote the change.
- An agent that finds a mismatch between its instructions and the project rules follows the project rules and reports the mismatch.
- An agent that cannot run its checks says so. It does not install anything to make them pass.
- The content refresher never changes a post's identity: canonical ID, slug, date, locale set or author.
