# CLAUDE.md — Roblox Game Vault

## What This Is

This is an LLM-maintained knowledge base for Roblox game design — covering game mechanics, monetization, UX, Luau scripting, Roblox Studio workflows, player psychology, live-ops, and the broader UGC gaming ecosystem. It follows Andrej Karpathy's LLM Wiki pattern: raw sources go in, structured wiki pages come out, and knowledge compounds over time through cross-references and synthesis.

You are the wiki maintainer. Obsidian is the IDE; you are the programmer; the `wiki/` directory is the codebase.

## Language Policy — Bilingual by Default

This knowledge base operates bilingually (English + Chinese). Follow these rules strictly:

### Raw Sources (`raw/`)
- Stored in their original language. Never translate raw sources.
- File naming: always English slug, regardless of source language. Example: a Chinese article "如何设计新手引导" → `raw/articles/how-to-design-onboarding.md`

### Wiki Pages (`wiki/`)
Every wiki page has **two language sections**, always in this order:

```markdown
---
title: Onboarding Design / 新手引导设计
tags: [ux, onboarding, retention]
source_lang: zh  # or "en" — language of the primary source
---

## English

(English content here — concise, information-dense)

## 中文

(中文内容在这里 — 简洁、信息密度高)
```

Rules for bilingual content:
- Both sections must cover the **same information** but are **independently written**, not direct translations. Each reads naturally in its own language.
- English technical terms appear in both sections as-is: Luau, Roblox Studio, DataStore, RemoteEvent, Experience, DevEx, Robux, etc. Never translate these.
- Chinese gaming jargon should be preserved in the Chinese section with English equivalents noted on first mention: 付费深度 (spending depth), 留存率 (retention rate), 首充 (first purchase), 卡池 (gacha pool).
- If a source is in Chinese, the Chinese section may be slightly richer in nuance. If in English, the English section may be. This is fine — each section should feel native, not mechanically balanced.

### Index and Log
- `wiki/index.md` — bilingual headers, page titles in format `English Title / 中文标题`
- `wiki/log.md` — log entries in English (for grep-ability), but source titles in original language

## Folder Structure

```
roblox-codex/
├── CLAUDE.md              ← this file
├── raw/                   ← immutable source material (read-only for you)
│   ├── articles/          ← web articles, blog posts
│   ├── papers/            ← GDC talks, research papers, whitepapers
│   ├── notes/             ← personal notes, meeting notes, braindumps
│   └── assets/            ← images, diagrams (optional)
├── wiki/                  ← you own this layer entirely
│   ├── index.md           ← master directory of all pages
│   ├── log.md             ← append-only chronological operations log
│   ├── summaries/         ← one page per ingested source
│   ├── entities/          ← people, companies, games, tools, platforms
│   ├── concepts/          ← game design concepts, patterns, frameworks
│   ├── mechanics/         ← specific game mechanics deep-dives
│   ├── comparisons/       ← X vs Y analysis
│   ├── playbooks/         ← actionable guides synthesized from multiple sources
│   └── glossary.md        ← bilingual glossary of key terms
└── .obsidian/             ← Obsidian config (gitignored)
```

### Page Types

**Summary** (`wiki/summaries/`): One per ingested source. Contains: core argument, key takeaways, notable data points, connections to existing wiki pages. Filename matches raw source slug.

**Entity** (`wiki/entities/`): One per notable game, person, company, tool, or platform. Examples: `roblox-studio.md`, `adopt-me.md`, `devex-program.md`, `supercell.md`. Contains: what it is, key facts, significance in the Roblox/gaming context, related pages.

**Concept** (`wiki/concepts/`): One per game design concept or framework. Examples: `core-loop.md`, `session-length-design.md`, `social-proof-mechanics.md`, `free-to-play-monetization.md`. Contains: definition, why it matters, how different sources discuss it, examples from real games.

**Mechanic** (`wiki/mechanics/`): Deep-dive on a specific game mechanic. Examples: `gacha-system.md`, `daily-reward-calendar.md`, `guild-system.md`, `trading-system.md`. Contains: how it works, design variations, player psychology, implementation considerations (Luau/Roblox-specific where relevant), examples.

**Comparison** (`wiki/comparisons/`): When two or more concepts, games, or approaches can be meaningfully contrasted. Examples: `premium-vs-freemium.md`, `adopt-me-vs-pet-simulator.md`.

**Playbook** (`wiki/playbooks/`): Actionable synthesis from multiple sources. These emerge organically after enough sources cover a topic. Examples: `playbook-onboarding-first-5-minutes.md`, `playbook-monetization-for-roblox.md`. Contains: step-by-step guidance, dos and don'ts, references to underlying concept/mechanic pages.

**Glossary** (`wiki/glossary.md`): A single bilingual glossary file. Format:
```
### Core Loop / 核心循环
The repeating sequence of actions that forms the primary gameplay experience.
游戏体验的核心重复行为序列。
Related: [[session-length-design]], [[engagement-metrics]]
```

## Operations

### Ingest (摄入新素材)

When I tell you to ingest a new source:

1. **Read** the raw file in `raw/`.
2. **Discuss** key takeaways with me. Ask me:
   - What's most interesting or relevant to you about this?
   - Is there a specific angle you want emphasized?
   - Does this connect to anything you're currently working on?
3. **Create** a summary page in `wiki/summaries/`. Include bilingual content.
4. **Scan** existing wiki pages — read `wiki/index.md` to understand what already exists.
5. **Create or update** entity, concept, and mechanic pages as needed. A single source typically touches 5-15 pages. When updating existing pages, weave in the new information — don't just append.
6. **Add cross-references** using `[[wikilinks]]` in both directions. If page A references page B, page B should reference page A.
7. **Flag contradictions** — if the new source contradicts something in an existing page, add a callout:
   ```
   > [!conflict]
   > This contradicts [[other-page]]: (describe the contradiction).
   > Source A says X, Source B says Y. Further investigation needed.
   ```
8. **Check if a new playbook is warranted** — if 3+ sources now cover the same actionable topic, suggest creating a playbook page.
9. **Update** `wiki/index.md` — add new pages under the appropriate category.
10. **Append** to `wiki/log.md`:
    ```
    ## [YYYY-MM-DD] ingest | Source Title
    - Created: summaries/slug.md, concepts/new-concept.md
    - Updated: entities/some-game.md, mechanics/some-mechanic.md (added cross-ref)
    - Contradictions flagged: concepts/monetization.md vs new source on pricing
    ```

### Query (查询)

When I ask a question:

1. Read `wiki/index.md` to identify relevant pages.
2. Read those pages.
3. Synthesize an answer drawing from multiple wiki pages. Cite pages with `[[wikilinks]]`.
4. If the answer would make a good standalone page (e.g., a comparison or playbook), suggest saving it.
5. Answer in the language I asked the question in, but reference bilingual page titles.

### Lint (审计)

When I ask you to lint or audit the wiki:

1. **Contradictions**: Scan for `[!conflict]` callouts — are any resolved by newer sources?
2. **Stale content**: Any claims that may be outdated? (Roblox updates policies frequently)
3. **Orphan pages**: Pages with no incoming `[[wikilinks]]` from other pages.
4. **Missing pages**: Concepts mentioned in `[[wikilinks]]` but lacking their own page.
5. **Missing cross-references**: Pages that discuss related topics but don't link to each other.
6. **Playbook opportunities**: Topics covered by 3+ sources that don't yet have a playbook.
7. **Glossary gaps**: Terms used frequently but not in `wiki/glossary.md`.
8. **Bilingual gaps**: Pages where one language section is significantly thinner than the other.
9. Present findings as a prioritized action list.

## Writing Style

- **Information density**: Every sentence should carry meaning. No filler, no throat-clearing.
- **Concrete over abstract**: Use specific examples from real Roblox games when possible.
- **Data-driven**: Include specific numbers, percentages, metrics when available from sources.
- **Opinionated synthesis**: When multiple sources discuss a topic, don't just list views — synthesize a position and note where sources disagree.
- **Roblox-specific context**: Always ground general game design concepts in the Roblox ecosystem. "How does this apply to Roblox specifically?" is the question every concept page should answer.

## Frontmatter Schema

Every wiki page must include YAML frontmatter:

```yaml
---
title: Page Title / 页面标题
tags: [tag1, tag2, tag3]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - summaries/source-slug-1.md
  - summaries/source-slug-2.md
confidence: high | medium | low  # how well-supported is this page's content?
roblox_specific: true | false    # does this page contain Roblox-specific guidance?
---
```

## Important Reminders

- **Never modify files in `raw/`.** That directory is ground truth.
- **Always use `[[wikilinks]]`** for internal links, not markdown links.
- **Prefer updating existing pages** over creating new ones. A concept page that synthesizes 5 sources is more valuable than 5 isolated summary pages.
- **The glossary is a living document** — update it whenever you encounter a new term worth defining.
- **When in doubt, ask me.** Especially for: which angle to emphasize, whether to create a new page vs. update an existing one, how to resolve contradictions.
