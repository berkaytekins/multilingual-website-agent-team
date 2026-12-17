# Site team

One orchestrator and ten subagents. Every subagent follows the same contract:

1. Its file holds a workflow, never a rule. The project rules win any conflict, and the agent reports the mismatch.
2. It stops before its first write and returns `APPROVAL NEEDED`.
3. It edits only the files it is scoped to. It never commits, pushes, opens a pull request, installs a package, deploys or submits to IndexNow.
4. It runs its own checks before reporting, and lists files written, check results, handoffs, what it left alone and any mismatches.

[Back to the team](../../README.md#the-agents)

## site-orchestrator

**Role:** The main session. Writes general site code and English source copy, sends specialist work to subagents and Codex workers, relays every approval, has the result verified, and commits on a branch.
**Model:** Opus, high effort.

- Routes each request through a table of which agent owns what. Small rule-decided edits stay with the orchestrator.
- Dispatches independent agents in one message so they run in parallel.
- Does not redo or predict delegated work while it runs.
- For an independent review, gives the verifier the diff, not its own conclusion.
- Never merges, deploys or submits to IndexNow unless the human names that step. Never commits on the main branch.

## locale-copy-editor

**Role:** German, Italian, Spanish and French copy in the message bundles, glossary, product updates, comparison pages and inline copy.
**Model:** Opus, high effort: tone and terminology in four languages.

- **Modes:** audit (the default, read-only) and write. It never switches to write on its own.
- Translating new keys the brief names needs no gate. Changing a live string is gated, with one table per locale. Anything the style guide does not settle is gated.
- Never changes keys, key order or placeholders. Never writes Turkish, English, legal copy, consent text or meta fields.

## tr-copy-editor

**Role:** Turkish copy. The main Turkish writer is a Codex worker. This agent is the fallback, or a second opinion when asked.
**Model:** Opus, high effort.

- Audit and edit modes. Runs message parity and brand casing checks afterwards.
- The Codex worker's gate arrives as a question through the orchestration layer, and the answer goes back the same way. The orchestrator never rewrites the worker's Turkish. Problems go back to the worker.

## meta-editor

**Role:** The only owner of meta titles and descriptions, and the only site agent with search data.
**Model:** Opus, high effort. Read-only access to Search Console, GA4 and Semrush.

- **Modes:** audit, create, fix, optimize. Everything except audit is gated.
- Never writes a number it did not get from a tool in the same run. Counts characters instead of estimating. Reports the research budget it spent.
- Logs every change as pending, with a baseline and a review date. When a test closes, it returns keep, revert or iterate as an approval.

## schema-markup-generator

**Role:** JSON-LD as one connected `@graph` built from shared builders.
**Model:** Opus, high effort.

- **Modes:** audit (checks what the rendered page actually serves) and write. Every write is gated.
- The gate lists the pages, the chosen types, an outline of the graph, a source for every field, and every page a change to a shared builder reaches.
- Links entities by `@id` instead of repeating them. Never adds an FAQ or a rating only to earn rich results.

## sitemap-generator

**Role:** The route registry and sitemap files.
**Model:** Sonnet.

- **Modes:** audit, register, bump, IndexNow list. Register and bump are gated.
- `lastmod` comes from a real content change, never from today's date by default.
- IndexNow runs only as a dry run, and never for the whole site on a routine change.

## glossary-curator

**Role:** Glossary entries in five languages, with their social images.
**Model:** Sonnet, high effort.

- Links to knowledge bases only on a tight match, never on a guessed ID.
- Never writes meta fields or Turkish. Never creates an empty file only to fill a locale.
- The full plan is returned for approval before any write.

## product-updates-generator

**Role:** Turns a release note into a product update page: the English base, four localized versions and the media.
**Model:** Sonnet.

- Plans first, then gates.
- Never claims which plan includes a feature unless the pricing code says so.
- Copies media, never moves or overwrites it. A slug rename stops the run, because it needs a redirect.

## job-listing-creator

**Role:** Publishes, closes and audits career listings from a job post.
**Model:** Sonnet, low effort. It can edit exactly one data file.

- Never invents a posting. A work model or contract type the post leaves unclear is gated: it is a factual claim about someone's job.
- Closing starts a grace period instead of deleting.

## site-verifier

**Role:** Reads every hunk of the diff before any commit. Read-only.
**Model:** Sonnet.

- Ignores the writer's summary. Picks the checks from what the diff touched and compares the diff with the project rules for those areas.
- Flags a file outside the brief, a Turkish string that is not a listed stand-in, a stand-in about to ship as final, and drift between message bundles.
- Returns `PASS`, `FAIL` or `PASS WITH NOTES`, then the checks, findings with file and line, decisions for the human and what was not checked. Never reports an unrun check as passed.

## illustration-generator

Has its own page: [illustration-generator.md](illustration-generator.md).
