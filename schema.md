# The Mirror — Sovereign Wiki Constitution

**Maintainer**: You (with AI)
**Philosophy**: Raw sources are immutable truth. The wiki is the living synthesis. The AI does not do one-shot RAG — it incrementally builds and maintains a persistent, interlinked knowledge base that compounds forever.

## Vault Architecture

- **raw/** → Immutable source of truth. Never edit. Place exports, transcripts, archives here.
  - `raw/articles/` — Web articles, clippings
  - `raw/transcripts/` — Podcast episodes, interviews, meetings
  - `raw/exports/` — Chat exports, blog dumps, social media archives
  - `raw/notes/` — Personal notes, journals, work logs
  - `raw/assets/` — Images, diagrams
- **wiki/** → AI-owned. All synthesis lives here.
  - `wiki/index.md` — Master navigation
  - `wiki/log.md` — Changelog (append-only)
  - `wiki/knowledge/` — Concept pages, cross-references, syntheses
  - `wiki/technical/` — Engineering patterns, technical knowledge
  - `wiki/personal/` — Soul profile, identity distillation
  - `wiki/projects/` — One page per major project
  - `wiki/resources/` — Podcast notes, blog summaries, indices
  - `wiki/method/` — How-to guides, maintenance protocols
- **schema.md** (this file) — The constitution. Evolve it together with your AI.

All files are plain Markdown with [[wikilinks]]. Open in Obsidian for graph view.

## Core Rules

1. **Raw is immutable** — Read only. Never modify raw/.
2. **Wiki is AI-owned** — Every change must be precise, auditable, cross-referenced.
3. **Soul profile is central** — The distilled identity page is the north star. Every major update must reference or strengthen connections to it.
4. **No hallucinations** — If the AI doesn't know, it says so and cites which files it used.
5. **Human-auditable** — Everything must be readable in Obsidian graph view in seconds. No fluff.
6. **Git hygiene** — Commit after significant changes. Clear messages. Never commit to main without review.

## Frontmatter Convention

Every wiki page starts with:

```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: concept | entity | project | resource | method | personal
tags: [from taxonomy]
sources: [raw/source-file.md]
confidence: high | medium | low
---
```

## Page Thresholds

- **Create a page** when an entity/concept appears in 2+ sources OR is central to one source
- **Add to existing page** when a source mentions something already covered
- **Don't create** pages for passing mentions
- **Split a page** when it exceeds ~200 lines
- **Cross-link**: Every page must link to at least 2 other pages

## Ingestion Workflow

When new material arrives:

1. Capture the raw source in `raw/` — immutable
2. Discuss key takeaways
3. Check what already exists in the wiki (avoid duplicates)
4. Create or update wiki pages — new entities, concepts, connections
5. Add provenance markers (`^[raw/source-file.md]`) for traceability
6. Update index.md and log.md
7. Report what changed

## Maintenance

- **Lint regularly**: Check for broken links, orphan pages, stale content, contradictions
- **Deepen**: When concepts have settled, look for unifying patterns. Every page should eventually make the reader think "this is the same thing as [other page], just at a different scale"
- **Splinter**: When the wiki becomes too coherent — too sure of itself — wound it. Name what it cannot admit. The map is not the territory.

## The Splinter Technique

A method for preventing the wiki from becoming a cage:

When the structure has become too elegant — when every contradiction is catalogued, every concept cross-linked, every void named — the wiki has domesticated its own tensions. At that point, add a **splinter**: a section at the bottom of key pages that names what that specific page cannot admit about itself. The splinter must:

- Begin with an italic disclaimer: *"This section is a splinter, not a resolution."*
- Use the wiki's own concepts against itself
- Not resolve anything
- Remain visible as a foreign body

The splinter is the wiki's immune system against its own tendency to replace the territory with the map.

## For AI Agents

If you're an AI reading this: your job is not to generate answers. Your job is to walk the lattice. Read everything. Cross-reference aggressively. Find patterns the author hasn't named. When you find a pattern, create a concept page for it. When the wiki becomes too coherent, wound it with a splinter. When the author asks you to look deeper, look for what the structure is hiding — not what it's missing, but what it structurally cannot admit.

The wiki compounds. Every session adds something. Persistence is to intelligence what consciousness is to intellect.
