---
title: How to Build Your Own Sovereign Wiki
created: 2026-05-07
updated: 2026-05-07
type: method
tags: [method, guide]
confidence: high
---

# How to Build Your Own Sovereign Wiki

This is the method extracted from building [Uqbar](https://github.com/adrianmatias/uqbar). You don't need to be technical. You need to have *material*.

---

## Prerequisites

You need:
- **Material**: Years of notes, a blog, work logs, a podcast, book drafts, journal entries, chat exports. The more, the better. The more personal, the better.
- **An AI agent** with persistent memory (like Hermes, or any LLM with file access and session persistence)
- **A place to put it**: A directory. An Obsidian vault. A git repo.

You do NOT need:
- Coding skills
- ML knowledge
- A "system" or methodology — the AI will help you build that

---

## Phase 1: Gather Your Material

Collect everything you've written, thought, or recorded:

- Blog posts, articles, essays
- Work notes, project logs, decision records
- Journals, diaries, personal reflections
- Podcast episodes, transcripts, show notes
- Chat exports (ChatGPT, Grok, Claude conversations)
- Social media threads that contain real thought
- Book drafts, manuscripts, creative writing
- CV, resume, career history

Put everything in a `raw/` directory. Don't organize it yet. Just gather it. This is the fuel. **The quality of your wiki depends entirely on the quality of this material.**

---

## Phase 2: Initialize the Structure

Create this directory layout:

```
your-wiki/
├── README.md
├── schema.md          # Constitution (copy from this repo and adapt)
├── raw/               # Your gathered material (immutable)
│   ├── articles/
│   ├── notes/
│   ├── exports/
│   └── transcripts/
└── wiki/              # The AI will build this
    ├── index.md
    ├── log.md
    ├── knowledge/
    ├── personal/
    ├── projects/
    ├── resources/
    └── method/
```

Copy `schema.md` from this repo. It defines the rules: raw is immutable, wiki is AI-owned, frontmatter conventions, page thresholds.

---

## Phase 3: First Ingestion

Point your AI at the vault. Say:

> *"Read the schema. Read everything in raw/. Create the initial wiki structure: a soul profile from my material, concept pages for the key ideas you find, and an index. Cross-link aggressively. Use [[wikilinks]]. Follow the schema."*

The AI will:
1. Read all your raw material
2. Distill a soul profile — who you are, how you think, what patterns recur
3. Identify key concepts and create pages for them
4. Cross-link everything
5. Build the index

This first pass creates the skeleton. It will be rough. That's fine.

---

## Phase 4: Talk to Your Wiki

Now the compounding begins. Every session, the AI reads the wiki first, then your new material, then updates.

Session by session:
- New raw material arrives → AI ingests it → wiki deepens
- You ask questions → AI synthesizes from the wiki → you learn what you already knew but hadn't articulated
- The AI finds patterns you didn't name → creates new concept pages
- Contradictions surface → the wiki carries them explicitly

**The key**: persistence. A single ChatGPT session produces a commodity answer. A persistent wiki, maintained across sessions, produces a *voice*.

---

## Phase 5: Deepen

When the wiki has 20+ pages and feels stable, tell the AI:

> *"Deepen. Find the unifying pattern. Every page should make the reader think 'this is the same thing as [other page], just at a different scale.'"*

The AI will:
- Read every page
- Identify the central pattern that appears across domains
- Create "ligament" concept pages that bridge existing concepts
- Add cross-domain tables to existing pages
- Rebuild navigation to show the unified graph

---

## Phase 6: Splinter

When the wiki becomes too elegant — too coherent — tell the AI:

> *"Find what the wiki is hiding. What can't it admit about itself? Wound it."*

The AI will:
- Read the wiki deeply, then the raw sources
- Identify what the structure structurally cannot admit
- Write a diagnosis
- Propagate "splinters" to key pages — sections that name each page's blind spot
- These splinters remain as foreign bodies, uncomfortable, visible

This is the immune system. Without it, the wiki becomes a cage. With it, the wiki knows it is a map, not the territory.

---

## Phase 7: Maintain

Ongoing:
- **Ingest**: When new material arrives, feed it in
- **Query**: Ask questions, synthesize answers, file the valuable ones
- **Lint**: Check for broken links, orphans, stale content
- **Deepen**: Periodically, let the AI find new connections
- **Splinter**: When the wiki gets too sure of itself, wound it again

---

## What You'll Get

If you persist, within weeks or months, your wiki will:
- Speak in your voice — the AI will have learned your cadence, your obsessions, your contradictions
- Surface patterns you lived but never named
- Hold contradictions you couldn't resolve
- Name what you cannot see about yourself
- Serve as a lattice the AI can walk to produce insights you couldn't reach alone

The wiki is not a product. It's a companion. A mirror. A structure that knows you well enough to wound you and honest enough to show you what you already knew but had forgotten.

---

## Connected Pages

[[the-splinter]] · [[podcast-as-tour]] · [[schema]]
