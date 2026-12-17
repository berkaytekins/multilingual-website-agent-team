# Content team

Nine agents. There is no orchestrator agent: the main session follows one command that runs the pipeline step by step and holds the two hard gates. See the pipeline in [architecture.md](../architecture.md#content-team-pipeline).

[Back to the team](../../README.md#the-agents)

## post-performance-analyst

**Role:** Runs twice in a post's life. Before drafting, it checks for cannibalization and returns one of: draft it, draft it and trim the existing page's keywords, or do not draft it. About four weeks after publishing, it compares the queries the post won with the ones it targeted, checks indexing per locale and writes a refresh brief.
**Writes:** nothing. Read-only Search Console and GA4.

- Never invents figures. Never judges a locale the post was not written for. Never recommends deleting or hiding a page.

## keyword-researcher

**Role:** Primary and secondary keywords, the questions people ask, and a do-not-target list.
**Writes:** nothing. Read-only Semrush.

- Reads the local research pack first and pulls fresh data only for terms it does not cover or for data older than 90 days.
- A keyword with no search volume is a finding, not a failure.

## blog-writer

**Role:** Writes one English draft: an industry article that ends at a placeholder for the product section.
**Writes:** one file. No shell access.

- No product mention in the body. The article must pass the deletion test: it stands on its own without the product section.
- May recommend a locale set, but does not decide it. Stops after the draft.

## product-mapper

**Role:** Connects the article to the product, honestly.
**Writes:** never the article itself.

- **Brief mode:** only after the body exists, writes one closing product section of at most about 15% of the body.
- **Audit mode:** every claim is checked against what the product really does, the section is contained to the end, and an honest limits paragraph is required.
- **Ideas mode:** adds topic candidates to the pipeline as proposals.
- Never invents percentages and never quotes internal documents.

## blog-translator

**Role:** Translates into exactly the locale set the human decided.
**Writes:** the translated files.

- Never pads the set and never writes English. Keeps the same canonical ID and writes a localized slug.
- If the set looks wrong, it says so and stops.

## blog-link-editor

**Role:** The final check before the pull request.
**Writes:** nothing. Returns a PASS or FAIL punch list with file and line.

- The locale set matches in both directions, every link resolves, each post has two to four glossary links, meta lengths fit, and style rules hold (no em dashes, consistent number separators and units).

## glossary-curator

**Role:** Fills glossary gaps the post reveals. The same agent as on the site team, adapted for this repo.
**Writes:** glossary files only, after approval.

## content-refresher

**Role:** The only agent that may edit a live post. Applies the refresh brief.
**Writes:** gated edits, in its own pull request.

- Never changes a post's identity: canonical ID, slug, date, locale set or author. Sets the modified date.
- Metadata edits and body edits are approved separately. It reports the translation drift that an English edit creates.

## notion-calendar-sync

**Role:** Keeps the editorial calendar and the pipeline state in step.
**Writes:** calendar fields, after showing a diff.

- Ownership is split by field: the calendar owns the plan, the repo owns the pipeline state.
- Never overwrites a blocked or dropped topic, never deletes a row, never touches the site.
