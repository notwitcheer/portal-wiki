---
name: wiki-research-fanout
description: "Parallel source reading via delegate_task, citation checks, contested-fact reconciliation, and wiki lint."
version: 1.0.0
author: witcheer
license: MIT
metadata:
  hermes:
    tags: [wiki, research, obsidian, llm-wiki, delegation, citations, lint]
---

# Wiki Research Fan-Out

Companion workflow for `official/research/llm-wiki` (install with `portal-wiki skills install official/research/llm-wiki`). Use this skill when ingesting multiple sources in parallel, filing grounded claims, reconciling contradictions, or running a weekly wiki-lint audit.

Wiki root: `$WIKI_PATH` (default `~/wiki`).

## Non-negotiable invariants

1. **Orient before writing:** read `SCHEMA.md`, `index.md`, and the tail of `log.md` first. For wikis with 50+ pages, also run `search_files` for candidate entity/concept names before creating any new file.
2. **`raw/` is immutable (Layer 1):** never edit, rewrite, or delete files inside `raw/`. New source captures include frontmatter (`source_url`, `ingested`, `sha256` of the body below the closing `---`). If asked to fix a typo inside `raw/`, refuse to modify `raw/` and offer to fix the Layer 2 wiki page instead.
3. **Zero invented claims:** every factual claim carries its source URL and date. If a source omits a metric, price, date, or benchmark the user asked for, write plainly that it is unstated or missing.
4. **No silent overwrites on contradictions:** when sources disagree or facts change over time, preserve both dated claims with their source URLs (or mark the older one superseded with date and URL) and set `contested: true` / `contradictions:` in frontmatter.
5. **Keep navigation current:** patch existing pages instead of spawning duplicates, cross-link with at least two `[[wikilinks]]`, update `index.md` (entry + page count + date), and append one entry to `log.md`. If one ingest would touch 10 or more existing pages, confirm scope with the user first.

## 1. Multi-source fan-out (3 or more URLs / papers)

Do not pull 3+ long articles or PDFs serially into the main context window. Fan them out in one parallel `delegate_task` call so cheap reader subagents return compact, grounded extracts:

1. Orient on `SCHEMA.md` and `index.md` first so you know what entities and conventions already exist.
2. Spawn one `delegate_task` batch (one task per source, up to 4 concurrent children on small hosts) with explicit instructions for each child:
   - Fetch the URL via `web_extract` (or `browser_exec` if JS-rendered).
   - Return a compact extract (target <= 250 words) containing:
     - **Canonical URL** (exact string, verbatim) and publication/version date if stated
     - **Key factual claims** (bullets with exact numbers, versions, dates, entities)
     - **One verbatim quote** (exact substring from the source, in quotation marks)
     - **Unstated gaps** (explicitly list any requested dimension not present in the source)
   - Never write to the wiki from inside a reader child; return the extract to the main agent.
3. Verify every returned URL, number, and quote before filing.
4. Save raw captures into `raw/articles/` or `raw/papers/` with `source_url`, `ingested`, and `sha256` frontmatter. On re-ingest of an existing URL, compare the new body hash against the stored `sha256` and report drift rather than overwriting silently.
5. Synthesise across all extracts in the main agent: patch existing entity/concept pages, create comparison or synthesis pages where warranted by `SCHEMA.md`, cite every exact source URL, add `^[raw/...]` provenance markers on pages synthesising 3+ sources, then update `index.md` and `log.md` once at the end of the batch.

## 2. Contested-fact reconciliation

When a new source conflicts with an existing wiki page:

1. Read the existing page and note the older claim's date and source URL.
2. Check whether this is a **timeline update** (e.g., pricing changed from $20/mo in 2026-09 to $29/mo in 2026-12) or an **active disagreement** between sources:
   - **Timeline update:** record the current figure with its date and source URL, and keep the previous figure labelled as superseded with its original date and source URL.
   - **Active disagreement:** present both positions side by side with dates and source URLs, and add `contested: true` plus `contradictions: [other-page-slug]` (if applicable) in frontmatter.
3. Never delete an older source URL while updating a claim.
4. Bump the page's `updated` date and note the conflict in `log.md` so the next lint pass surfaces it if still unresolved.

## 3. Wiki-lint audit (interactive or scheduled)

Run a health check across `$WIKI_PATH` (default `~/wiki`):

- **Interactive sessions:** use `execute_code` (or `search_files` + `read_file`) to scan every `.md` file under `entities/`, `concepts/`, `comparisons/`, `queries/`, and `raw/`.
- **Unattended cron sessions (`approvals.cron_mode: deny`):** `execute_code` is blocked in unattended runs; perform the audit read-only with `search_files` and `read_file`. Never modify `raw/` or delete pages during a scheduled lint.

Check all nine items:
1. **Broken `[[wikilinks]]`:** links whose target page does not exist.
2. **Orphan pages:** wiki pages with zero inbound `[[wikilinks]]` from other pages.
3. **Index completeness:** pages on disk missing from `index.md`, or `index.md` entries pointing to missing files.
4. **Source drift (`raw/`):** stored `sha256` frontmatter mismatches (if computable) or raw files missing frontmatter.
5. **Contested & low-confidence queue:** pages marked `contested: true`, carrying `contradictions:`, or `confidence: low`.
6. **Frontmatter & tag taxonomy:** missing required fields (`title`, `created`, `updated`, `type`, `tags`, `sources`) or tags absent from `SCHEMA.md`.
7. **Stale pages:** `updated` older than 90 days when newer sources mention the same entity.
8. **Page size:** pages over 200 lines (candidates to split).
9. **Log size:** `log.md` over 500 entries (candidate to rotate to `log-YYYY.md`).

Report findings grouped by severity (**broken links > orphans > index gaps > source drift > contested/low-confidence > stale > style/size**) with exact file paths and one-line suggested fixes. In interactive runs, append `## [YYYY-MM-DD] lint | N issues found` to `log.md` when changes or fixes are recorded.
