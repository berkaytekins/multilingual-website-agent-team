<!-- Layer: Attract -->
# Multilingual Website Agent Team

> **TL;DR:** Two agent teams run a website in 6 languages. A site team ships pages, copy, metadata, structured data and illustrations through one orchestrator. A content team takes a blog post from keyword research to a pull request, with two hard human gates.

`20 agents` · `6 languages` · `6 build gates` · `2 hard human gates` · part of the [AI Growth Stack](https://github.com/berkaytekins/ai-growth-stack)

```mermaid
flowchart LR
  U((Human)) <--> O[site-orchestrator<br/>writes code and English source]
  O --> L[locale-copy-editor<br/>DE · IT · ES · FR]
  O --> T[Turkish copy worker]
  L --> M[meta-editor]
  T --> M
  M --> S[schema and sitemap]
  S --> V[site-verifier<br/>reads the diff]
  V --> PR[Branch and pull request]
  G[[Build gates: hreflang, messages,<br/>brand casing, links, consent]] -.-> PR
```

## Why I built it

A site in six languages multiplies every change by six. A new feature page means English copy, four European translations, Turkish, meta titles in every locale, structured data, a sitemap entry and often a new illustration. Done by hand, one of those is always missed, and a missing translation or a broken hreflang does not show up until search engines index it. I wanted each of these jobs to have one owner that knows its rules, and a final check that reads what actually changed.

## The approach

**One writer per file, one owner per surface, one gate before every write.** The orchestrator writes the code and the English source. Specialists own their surface: translations, metadata, structured data, the sitemap, glossary entries, product updates, illustrations. Two writers never share a file. A subagent stops before its first write and returns `APPROVAL NEEDED`. The orchestrator passes that to the human unedited and resumes the same agent with the answer. Deterministic build gates check every commit, and a verifier reads the diff instead of the writer's summary.

## Architecture

The site team works in a fixed order. Steps on the same line run in parallel:

1. The orchestrator writes routes, components and English copy.
2. Translations: `locale-copy-editor` for German, Italian, Spanish and French, and a Turkish copy worker, on different files or different parts of the message bundles.
3. `meta-editor`, including every missing meta title the earlier agents reported.
4. `schema-markup-generator` and `sitemap-generator`.
5. `site-verifier`.

The content team follows one command, step by step, from a cannibalization check to a pull request on the site repo. Details in [docs/architecture.md](docs/architecture.md).

## The agents

### Site team (11)

| Agent | Role | Writes | Model |
|---|---|---|---|
| [site-orchestrator](docs/agents/site-team.md#site-orchestrator) | Main session: routes work, writes code and English source, relays approvals, commits | Code, English copy | Opus |
| [locale-copy-editor](docs/agents/site-team.md#locale-copy-editor) | German, Italian, Spanish and French copy | Its locales, after approval for live strings | Opus |
| [tr-copy-editor](docs/agents/site-team.md#tr-copy-editor) | Turkish copy fallback and second opinion | Turkish, after approval | Opus |
| [meta-editor](docs/agents/site-team.md#meta-editor) | The only owner of meta titles and descriptions, with search data | Meta fields, after approval | Opus |
| [schema-markup-generator](docs/agents/site-team.md#schema-markup-generator) | JSON-LD as one connected graph | Schema builders, after approval | Opus |
| [sitemap-generator](docs/agents/site-team.md#sitemap-generator) | Route registry, `lastmod`, IndexNow lists | Registry, after approval | Sonnet |
| [glossary-curator](docs/agents/site-team.md#glossary-curator) | Glossary entries in five languages | Glossary files, after approval | Sonnet |
| [product-updates-generator](docs/agents/site-team.md#product-updates-generator) | Product update pages from a release note | Update entries and media | Sonnet |
| [job-listing-creator](docs/agents/site-team.md#job-listing-creator) | Career listings from a job post | One data file | Sonnet |
| [illustration-generator](docs/agents/illustration-generator.md) | New animated React and SVG feature illustrations | Component, copy in 6 languages, preview entry | Opus |
| [site-verifier](docs/agents/site-team.md#site-verifier) | Reads every hunk of the diff and runs the right gates | Nothing | Sonnet |

### Content team (9)

| Agent | Role | Writes | Model |
|---|---|---|---|
| [post-performance-analyst](docs/agents/content-team.md#post-performance-analyst) | Cannibalization check before, query review after | Nothing | Sonnet |
| [keyword-researcher](docs/agents/content-team.md#keyword-researcher) | Primary and secondary keywords, questions, a do-not-target list | Nothing | Sonnet |
| [blog-writer](docs/agents/content-team.md#blog-writer) | The English article, with no product in the body | One article file | Sonnet |
| [product-mapper](docs/agents/content-team.md#product-mapper) | The closing product section, and a claim audit | Brief and audit only | Sonnet |
| [blog-translator](docs/agents/content-team.md#blog-translator) | Exactly the locale set the human decided | Translated files | Sonnet |
| [blog-link-editor](docs/agents/content-team.md#blog-link-editor) | PASS or FAIL punch list: links, locales, meta length, style | Nothing | Sonnet |
| [glossary-curator](docs/agents/content-team.md#glossary-curator) | Fills glossary gaps the post reveals | Glossary files | Sonnet |
| [content-refresher](docs/agents/content-team.md#content-refresher) | The only agent that edits a live post | Gated edits, its own PR | Sonnet |
| [notion-calendar-sync](docs/agents/content-team.md#notion-calendar-sync) | Keeps the editorial calendar and pipeline state in sync | Calendar fields, after a diff | Sonnet |

## Guardrails

- **Approval is a return value.** Subagents cannot ask the human, so each one stops before its first write and returns `APPROVAL NEEDED` with every change as current, proposed and reason. The orchestrator relays it unedited and resumes the same agent. A partial approval approves only that part. Silence approves nothing.
- **One writer per file.** While an agent may edit a file, nothing else touches it. Two agents that need the same bundle run one after the other.
- **Ownership by surface.** Only `meta-editor` writes meta titles. Only the Turkish worker writes Turkish. Other agents leave English stand-ins and list them as a handoff. An open handoff means the task is not finished and no pull request is opened.
- **Subagents never ship.** No commit, push, pull request, package install, deploy or IndexNow submission. IndexNow runs only as a dry run.
- **Deterministic gates.** Every build runs six checks: hreflang, message key parity, client message usage, brand casing, internal links and consent defaults. A failing gate blocks the build.
- **A verifier that reads the diff.** `site-verifier` ignores the writer's summary, reads every hunk and picks the gates from what was touched. It never reports an unrun gate as passed.
- **No invented numbers.** `meta-editor` only writes a number it got from a tool in the same run, and logs each change with a baseline and a review date.

## Walkthrough

A worked example: a new feature page.

1. The orchestrator builds the route and the components and writes the English copy.
2. It asks `illustration-generator` for a hero illustration. The agent reads the design contract and the closest existing illustrations, writes the component, adds copy in six bundles with Turkish stand-ins, registers it in the preview page and runs its checks.
3. `locale-copy-editor` translates the new keys into four languages. The Turkish worker writes the Turkish keys, including the illustration's stand-ins. They work on different key trees at the same time.
4. Both translators report missing meta titles as a meta handoff. `meta-editor` checks search data, drafts the titles and descriptions per locale, counts characters, and returns `APPROVAL NEEDED`. The human approves two and rewrites one.
5. `schema-markup-generator` links the page into the site graph. `sitemap-generator` registers the route with a real `lastmod` and prepares an IndexNow dry run.
6. `site-verifier` reads the diff, runs the gates and returns `PASS WITH NOTES`: the illustration still needs a human look at three widths and both themes.
7. The orchestrator commits on a branch and stops at the pull request.

## Stack

Claude Code (main-session orchestrator, subagents, commands) · Claude Opus and Sonnet · Codex workers · Next.js · MDX · ICU message bundles · JSON-LD · IndexNow · Search Console, GA4 and Semrush (read-only MCP) · Notion · GitHub

---
*Tool showcase. The code is private; this repo explains what the tool does and how it works.*
