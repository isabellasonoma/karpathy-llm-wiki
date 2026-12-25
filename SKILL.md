---
name: karpathy-llm-wiki
description: "Use when building or maintaining a personal LLM-powered knowledge base. Triggers: ingesting sources into a wiki, querying wiki knowledge, linting wiki quality, 'add to wiki', 'what do I know about', or any mention of 'LLM wiki' or 'Karpathy wiki'."
---

# Karpathy LLM Wiki

Build and maintain a personal knowledge base using LLMs. You manage two directories: `raw/` (immutable source material) and `wiki/` (compiled knowledge articles). Sources go into raw/, you compile them into wiki articles, and the wiki compounds over time.

Core ideas from Karpathy:
- "The LLM writes and maintains the wiki; the human reads and asks questions."
- "The wiki is a persistent, compounding artifact."

## Architecture

Three layers, all under the user's project root:

**raw/** — Immutable source material. You read, never modify. Organized by topic subdirectories (e.g., `raw/machine-learning/`).

**wiki/** — Compiled knowledge articles. You have full ownership. Organized by topic subdirectories, one level only: `wiki/<topic>/<article>.md`. Contains three special files:
- `wiki/index.md` — Global index. One row per article, grouped by topic, with link + summary + Updated date.
- `wiki/log.md` — Append-only operation log.
- `wiki/overview.md` — The living synthesis: what the wiki as a whole currently says, measured against the purpose in WIKI.md. Created on the first ingest that produces an article.

**Schema** — two files. **SKILL.md** (this file) holds the defaults: structure, workflows, and the Grounding Invariant. **WIKI.md** at the project root is this wiki's own schema: its purpose, the questions it is meant to answer, and local conventions. You and the user evolve WIKI.md together (see Evolving WIKI.md); SKILL.md stays generic so the skill can be updated without losing the user's choices.

Templates live in `references/` relative to this file. Read them when you need the exact format for raw files, articles, archive pages, the overview, WIKI.md, or the index.

### Read WIKI.md first

Before every Ingest, Query, or Lint, read `WIKI.md` if it exists. Where it conflicts with this file, WIKI.md wins — it records decisions the user made about their own wiki. One exception: WIKI.md can narrow or extend the Grounding Invariant (for example, adding forms of value to check) but a relaxation applies only if WIKI.md states it explicitly.

### Initialization

Triggers only on the first Ingest. Check whether `raw/` and `wiki/` exist. Create only what is missing; never overwrite existing files:

- `raw/` directory (with `.gitkeep`)
- `wiki/` directory (with `.gitkeep`)
- `wiki/index.md` — heading `# Knowledge Base Index`, empty body
- `wiki/log.md` — heading `# Wiki Log`, empty body
- `WIKI.md` at the project root, from `references/wiki-template.md`. Fill in Purpose and Key questions from whatever the user has already said about why they are building this wiki; leave the template's placeholders where you know nothing. If Purpose is still a placeholder, end the ingest summary with one question asking what the wiki is for.

If Query or Lint cannot find the wiki structure, tell the user: "Run an ingest first to initialize the wiki." Do not auto-create.

## The Grounding Invariant

Every load-bearing fact in wiki/ — numbers, dates, direct quotes — exists verbatim in the raw/ files linked by that article's Raw field. Compile *establishes* this invariant (locate before you write); lint *verifies* it (`scripts/check_evidence.py` greps the high-signal literals — suffixed or large numbers, decimals, ISO dates, longer quotes — in the linked raws; the compile-time locate-before-write rule covers the rest). Because raw/ is immutable, a verified article stays verified; the script re-checks the whole wiki in seconds, so there is no incremental state to maintain.

**Derived pages** — archive pages and `wiki/overview.md` — have no Raw field. They are held to the same invariant one step removed: every load-bearing literal must exist in the raw files behind the wiki articles they link to. Write such a value only after finding it in a linked article; the script follows the links and checks.

The invariant is about literals. Meaning can still drift — a paraphrase that overstates a hedge, or flips who claimed what. Compile guards against that by re-reading the raw passage before writing any sentence that characterizes a source's position; lint spot-checks it (see Judgment Reports).

---

## Ingest

Fetch a source into raw/, then compile it into wiki/ — unless the source adds nothing new. Always fetch; whether to compile depends on the triage below.

### Fetch (raw/)

1. Get the source content using whatever web or file tools your environment provides. If nothing can reach the source, ask the user to paste it directly.

2. Pick a topic directory. Check existing `raw/` subdirectories first; reuse one if the topic is close enough. Create a new subdirectory only for genuinely distinct topics.

3. Save as `raw/<topic>/YYYY-MM-DD-descriptive-slug.md`.
   - Slug from source title, kebab-case, max 60 characters.
   - Published date unknown → omit the date prefix from the file name (e.g., `descriptive-slug.md`). The metadata Published field still appears; set it to `Unknown`.
   - If a file with the same name already exists, append a numeric suffix (e.g., `descriptive-slug-2.md`).
   - Include metadata header: source URL, collected date, published date.
   - Preserve original text. Clean formatting noise. Do not rewrite opinions.

   See `references/raw-template.md` for the exact format.

### Triage

After saving the raw file and before editing wiki/, search wiki/ with the source's key entities and synonyms, then state the disposition:

- **New** — creates one or more new articles.
- **Update** — merges into existing article(s).
- **Disputed** — contradicts existing content; may combine with New or Update (see Compile for conflict annotation).
- **No material** — adds no knowledge beyond what the wiki already holds. Keep the raw file, log it (see Post-Ingest), and stop. Do not force an article out of a thin source.

New, Update, and Disputed may be combined. No material is exclusive.

If WIKI.md sets the ingest style to **discuss**, stop here: give the user the source's key takeaways (2–4 bullets), the disposition, and the pages you plan to create or change, and compile only after they respond. They may redirect emphasis. The default style, **auto**, compiles straight away and reports the takeaways afterwards (see Post-Ingest).

### Compile (wiki/)

Determine where the new content belongs:

- **Same core thesis as existing article** → Merge into that article. Add the new source to Sources/Raw. Update affected sections.
- **New concept** → Create a new article in the most relevant topic directory. Name the file after the concept, not the raw file.
- **Spans multiple topics** → Place in the most relevant directory. Add See Also cross-references to related articles elsewhere.
- **Recurring entity** → A person, organization, product, place, or dataset now mentioned in three or more articles, or one WIKI.md lists as worth tracking, gets its own article named after the entity. It collects what the wiki knows about the entity, with its own Raw field, and the articles that mention it link to it. An entity article lives in the topic directory where the entity matters most.

These are not mutually exclusive. A single source may warrant merging into one article while also creating a separate article for a distinct concept it introduces. In all cases, check for factual conflicts: if the new source contradicts existing content, mark the contested claims with a **Status: Disputed** block (see `references/article-template.md`). When the conflicting content lives in separate articles, mark both and cross-link them.

**Source fidelity.** Every number, date, and direct quote must be located in the raw file (grep or read) *before* it is written; write the value exactly as found — if the source says 42K, write 42K, not 42,000. Derived values (sums, deltas, counts you computed) must show their components so each component is findable in raw. If you cannot locate a value, do not write its exact form; drop it or state it without precision. Before writing a sentence that characterizes a source — what it claims, how strongly, about what scope — re-read the passage it rests on; keep hedges (may, in this sample, preliminary) that the source has.

See `references/article-template.md` for article format. Key points:
- Sources field: author, organization, or publication name + date, semicolon-separated.
- Raw field: markdown links to raw/ files, semicolon-separated.
- Relative paths from `wiki/<topic>/` use `../../raw/<topic>/<file>.md` (two levels up to project root).

### Cascade Updates

After the primary article, check for ripple effects. Do not rely on the index alone: search the full wiki for the source's key entities, aliases, and the claims it touches, then update every non-archive article whose content is materially affected. Each updated file gets its Updated date refreshed.

When the new source supersedes or contradicts an existing claim, keep the old claim for the record but mark it with a Status block (see `references/article-template.md`): **Outdated** when something newer replaces it, **Disputed** when sources disagree. Never silently rewrite history.

Archive pages are never cascade-updated (they are point-in-time snapshots). Compiled answers (see Archiving) are ordinary articles and are cascade-updated like any other.

### Post-Ingest

Update `wiki/index.md`: add or update entries for every touched article. When adding a new topic section, include a one-line description. The Updated date reflects when the article's knowledge content last changed, not the file system timestamp. See `references/index-template.md` for format.

Update `wiki/overview.md` when the ingest changes what the wiki says about one of WIKI.md's Key questions, adds a topic, or opens a dispute that matters to the purpose; create it from `references/overview-template.md` if it does not exist, and add the line `Start with the [Overview](overview.md).` directly under the index heading. Do not touch it for routine detail. Every load-bearing value in the overview must appear in an article it links to (see Derived pages).

Append to `wiki/log.md`:

```
## [YYYY-MM-DD] ingest | <primary article title>
- Disposition: <New; Update; Disputed>
- Raw: <raw file path>
- Updated: <cascade-updated article title>
```

Omit `- Updated:` lines when no cascade updates occur. For No material, log and stop. Use a project-root-relative raw path (for example, `raw/topic/file.md`):

```
## [YYYY-MM-DD] ingest | no material: <project-root-relative raw file path>
- Disposition: No material
```

The exact no-material heading is the machine-readable inventory key; the Disposition line remains required for a complete human-readable log entry.

Finish by telling the user, briefly: the source's key takeaways (2–4 bullets), the disposition, which pages were created or changed, and anything that now looks disputed or outdated.

### Research (multi-source ingest)

Use only when the user explicitly asks to research a topic or gather sources into the wiki. Ordinary knowledge questions go to Query, which never writes files.

1. Split the topic into a few angles. For each, search with a wide net — official names, abbreviations, and synonyms, not just the literal keywords.
2. For any core claim you expect to conclude, deliberately search the opposing side: failures, criticism, failed replications.
3. Save selected sources to raw/ as usual. Searching may run in parallel; compilation must not — compile one source at a time, because index.md, log.md, and cascade updates are shared state.

---

## Query

Search the wiki and answer questions. Examples of triggers:
- "What do I know about X?"
- "Summarize everything related to Y"
- "Compare A and B based on my wiki"

### Steps

1. Read `wiki/overview.md` (if present) for the current picture and `wiki/index.md` to locate candidate articles, then full-text search wiki/ with the topic's key terms *and their synonyms*. Never claim the wiki has no relevant content until both the index and the full-text search come back empty — and say that you searched.
2. Read the articles you found and synthesize an answer.
3. Prefer wiki content over your own training knowledge. Cite sources with markdown links: `[Article Title](wiki/topic/article.md)` (project-root-relative paths for in-conversation citations; within wiki/ files, use paths relative to the current file).
4. Output the answer in the conversation. Do not write files unless asked.
5. If the answer is a synthesis the wiki does not yet hold — a comparison, a connection across topics, an answer to one of WIKI.md's Key questions — say so in one line and offer to save it (see Archiving). Answers that disappear into chat history are the main way a wiki stops compounding.

### Archiving

When the user explicitly asks to archive or save the answer to the wiki, choose between two forms and tell the user which you used:

- **Snapshot (archive)** — the default. A record of what the wiki said on that day; never updated. Right for one-off questions and decisions taken at a point in time.
- **Living (compile)** — when the user wants the answer kept current, or it is a comparison or synthesis that will matter as new sources arrive. Write it as an ordinary article (`references/article-template.md`), not an archive: its Raw field is the union of the Raw fields of the articles it draws on, so it meets the Grounding Invariant directly, and cascade updates maintain it from then on. Index it normally, without the `[Archived]` prefix, and log `## [YYYY-MM-DD] query | Compiled: <page title>`.

For a snapshot:

1. Write the answer as a new wiki page. See `references/archive-template.md`. When converting conversation citations to the archive page, rewrite project-root-relative paths (e.g., `wiki/topic/article.md`) to file-relative paths (e.g., `../topic/article.md` or `article.md` for same-directory).
   - Sources: markdown links to the wiki articles cited in the answer.
   - No Raw field (content does not come from raw/).
   - File name reflects the query topic, e.g., `transformer-architectures-overview.md`.
   - Place in the most relevant topic directory.
2. Always create a new page. Never merge into existing articles (archive content is a synthesized answer, not raw material).
3. Update `wiki/index.md`. Prefix the Summary with `[Archived]`.
4. Append to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] query | Archived: <page title>
   ```

---

## Lint

Quality checks on the wiki. Three categories with different authority levels.

**Scope.** Safe fixes and mechanical reports always cover the whole wiki — they are cheap. Judgment reports are the expensive part, so by default they cover only *recent* pages: articles whose Updated (or Archived) date is on or after the date of the last `lint` entry in `wiki/log.md`, plus the articles those link to or are linked from. With no earlier lint entry, or when the user asks for a full lint, cover everything. State which scope you used in the report.

### Safe Fixes (auto-fix)

Fix these automatically:

**Index consistency** — compare `wiki/index.md` against actual wiki/ files (excluding index.md, log.md, and the root overview.md, which the index links to from its opening line rather than from a topic table):
- File exists but missing from index → add entry with `(no summary)` placeholder. For Updated, use the article's metadata Updated date if present (for archive pages, the Archived date); otherwise fall back to file's last modified date.
- Index entry points to nonexistent file → mark as `[MISSING]` in the index. Do not delete the entry; let the user decide.
- Index entry's Updated differs from the article's metadata Updated (or Archived, for archive pages) → update the index entry to match the article.

**Internal links** — for every markdown link in wiki/ article files (body text and Sources metadata), excluding Raw field links (validated by Raw references below), excluding See Also section links (handled by the See Also rule below), and excluding index.md/log.md (handled above):
- Target does not exist → search wiki/ for a file with the same name elsewhere.
  - Exactly one match → fix the path.
  - Zero or multiple matches → report to the user.

**Raw references** — every link in a Raw field must point to an existing raw/ file:
- Target does not exist → search raw/ for a file with the same name elsewhere.
  - Exactly one match → fix the path.
  - Zero or multiple matches → report to the user.

**See Also** — within each topic directory:
- Target of a See Also link does not exist → search wiki/ for a file with the same name elsewhere.
  - Exactly one match → fix the path.
  - Zero matches → remove the link (a dead cross-reference is not load-bearing).
  - Multiple matches → report to the user.

### Mechanical Reports (no fixes)

Run these mechanically with `python3 <skill-dir>/scripts/check_evidence.py <project-root>` (Python 3.9 or newer, standard library only) (optionally followed by project-root-relative article paths to limit scope). Default scope is the whole wiki; the script is fast. Report findings; never auto-fix facts.

**Source fidelity** — reported suspects are candidates, not verdicts: derived values and product names may appear. Judge each against the raw context and report only real mismatches.

**Evidence errors** — articles the script cannot verify (missing Raw field, unresolvable Raw links, or Raw links escaping `raw/`; for derived pages, links to wiki articles that do not resolve, or no wiki links at all). These always need a decision, not a fix from the script.

**Unreferenced raw files** — files logged with a No material disposition are excluded; everything else is a genuine backlog reminder.

### Judgment Reports (no fixes)

These rely on your judgment. Report findings without auto-fixing:

- Factual contradictions across articles
- Outdated claims superseded by newer sources but still presented without a Status block
- Missing conflict annotations where sources disagree
- Obviously missing cross-references between related articles (suggest them; do not add silently)
- Malformed Status blocks (Outdated missing its date, or either block missing its explanation; format reference: `references/article-template.md`)
- Orphan pages with no inbound links from other wiki articles
- Missing cross-topic references
- Concepts or entities mentioned in three or more articles but lacking a dedicated page
- Archive pages whose cited source articles have been substantially updated since archival — suggest re-running the query, or converting the page to a living compiled answer
- `wiki/overview.md` out of step with the articles it summarizes, or silent on a Key question the wiki can now answer
- **Claim spot-check** — for each in-scope article, pick its two or three most load-bearing claims, re-read the raw passages they rest on, and report any whose meaning has drifted: an overstated hedge, a narrowed or widened scope, a claim attributed to the wrong party. The script cannot see this; it only checks literals.
- **Schema suggestions** — patterns that WIKI.md should record: a convention you keep applying that is not written down, a topic directory the Key questions ignore, a recurring user correction. Propose; do not edit (see Evolving WIKI.md).

### Post-Lint

Append to `wiki/log.md`:

```
## [YYYY-MM-DD] lint | <N> issues found, <M> auto-fixed
```

---

## Evolving WIKI.md

WIKI.md is where the wiki's schema grows with use, as Karpathy describes: "you and the LLM co-evolve this over time as you figure out what works for your domain." Propose a change to it when:

- the user corrects the same kind of thing twice (emphasis, naming, what counts as worth an article);
- the user states a preference about how the wiki should work;
- lint finds a schema suggestion;
- the user's goals shift (a new question, a topic dropped).

Show the exact lines you would add or change and edit only once the user agrees, unless they asked for the change outright. Keep WIKI.md short — rules and reasons, not history. After each change, append to `wiki/log.md`:

```
## [YYYY-MM-DD] schema | <one-line description of the change>
```

---

## Conventions

- Standard markdown with relative links throughout.
- wiki/ supports one level of topic subdirectories only. No deeper nesting.
- Today's date for log entries, Collected dates, and Archived dates. Updated dates reflect when the article's knowledge content last changed. Published dates come from the source (use `Unknown` when unavailable).
- Inside wiki/ files, all markdown links use paths relative to the current file. In conversation output, use project-root-relative paths (e.g., `wiki/topic/article.md`).
- Ingest updates both `wiki/index.md` and `wiki/log.md` (a No material ingest updates only the log), and `wiki/overview.md` when the picture changes. Archive or compile (from Query) updates both. Lint updates `wiki/log.md` (and `wiki/index.md` only when auto-fixing index entries). Plain queries do not write any files. WIKI.md changes only with the user's agreement, and is logged as a `schema` entry.
