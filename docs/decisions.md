# Design decisions

## ADR-1: The orchestrator is the main session, not a subagent
- **Context:** Only the main session can talk to the human. A subagent orchestrator could not hold approval gates.
- **Decision:** The orchestrator is started as the main session. It writes general code and English source itself and sends specialist work to subagents and Codex workers.
- **Trade-off:** The orchestrator does real work, unlike the RevOps team's coordinator. On a website the code and the English source are the spine of every change, so splitting them out would add handoffs without adding safety.

## ADR-2: Approval moved from a question to a return value
- **Context:** Subagents do not get the tool that asks the human a question. Gates written as questions silently did nothing.
- **Decision:** Every gate is the subagent's final message, starting `APPROVAL NEEDED`. The orchestrator relays it unedited and resumes the same agent with the decision.
- **Trade-off:** One extra round trip per gate. In return, every approval is visible and the agent keeps the audit it built.

## ADR-3: Two writers never share a file
- **Context:** Parallel translators editing the same message bundle produced conflicts and lost keys.
- **Decision:** Agents in parallel get different files or different key trees. Agents that need the same file run in sequence.
- **Trade-off:** Some steps that could run in parallel do not. Correctness wins over speed.

## ADR-4: Every surface has one owner, and others leave a handoff
- **Context:** Meta titles written by several agents drifted in length and style. Turkish written by non-specialists read like a translation.
- **Decision:** `meta-editor` owns meta fields and the Turkish worker owns Turkish. Everyone else writes an English stand-in and lists it. An open handoff blocks the pull request.
- **Trade-off:** More steps per change, but each surface is consistent.

## ADR-5: Deterministic checks gate the build, not the model
- **Context:** A model saying "all locales updated" is not proof.
- **Decision:** Six scripts run before every build. The verifier picks extra checks from what the diff touched and never reports an unrun gate as passed.
- **Trade-off:** The gates must be maintained alongside the site. They catch errors on every commit, not only the ones a reviewer happens to notice.

## ADR-6: The human decides the locale set of every post
- **Context:** Translating every post into all six languages produced thin pages in markets where the topic did not matter.
- **Decision:** A hard gate after the draft. No default. The decision and its rationale are stored with the topic.
- **Trade-off:** One more human step per post, for content that fits each market.

## ADR-7: Industry article first, product last
- **Context:** Posts that sell in every paragraph do not rank and do not get cited by AI answer engines.
- **Decision:** The writer produces a product-free article. A separate agent writes one closing product section after the body exists, and an audit checks every claim.
- **Trade-off:** The product appears less often, and is trusted more when it does.
