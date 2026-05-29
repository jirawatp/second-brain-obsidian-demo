# CLAUDE.md

Project memory for `second-brain-obsidian-demo`. Read this first before doing anything.

## What this project is

Interactive teaching material that explains the second brain concept (Obsidian plus Claude plus MCP) and how a knowledge graph works. It is a single-page static site deployed to GitHub Pages, plus a matching Obsidian vault used for live demos.

- Repo: https://github.com/jirawatp/second-brain-obsidian-demo
- Live URL after Pages is enabled: https://jirawatp.github.io/second-brain-obsidian-demo/

## Current status

- `index.html` done. Interactive teaching page, single self-contained file.
- `README.md` done. Bilingual TH and EN.
- `.github/workflows/deploy.yml` done. Auto-deploys to Pages on push to `main`.
- Remote repo was empty at last check. Files were built in a prior session and may not be pushed yet. Verify with `git status` and `git log`.

## Open tasks, in priority order

1. Push `index.html`, `README.md`, and `.github/` to `main`.
2. Enable Pages: repo Settings, then Pages, then Build and deployment, set Source to GitHub Actions. This is a human-only step. Claude Code cannot toggle repo settings. Prompt the user to do it.
3. Confirm the Action run under the Actions tab and verify the live URL responds.
4. Optional. Add the 35-note starter vault as a `vault/` folder so anyone who clones the repo also gets the Obsidian notes. The note content currently lives only in the author's Obsidian vault, not in git. Regenerate from the dataset below if needed.
5. Optional. Add a seed script (bash or python) that writes the vault notes into a fresh Obsidian vault via the Local REST API.

## Tech decisions, do not casually change

- Single self-contained `index.html`. No build step, no framework, no npm. Keep it this way unless there is a strong reason.
- D3.js v7 from CDN (https://d3js.org/d3.v7.min.js) drives the force-directed graphs. There are three: hero backdrop, mini comparison graph, and the main step-by-step graph.
- Fonts from Google Fonts: Fraunces for display, IBM Plex Sans Thai for body and Thai support, IBM Plex Mono for code.
- Dark theme with a knowledge-graph aesthetic. All colors are CSS variables at `:root`.
- The setup checklist persists state with `localStorage`, wrapped in try/catch with a `window.storage` fallback. Do not introduce raw `localStorage` without the guard.
- GitHub Actions versions: `checkout@v4`, `configure-pages@v5`, `upload-pages-artifact@v3`, `deploy-pages@v4`. Current as of 2026-05. Verify before bumping any major version.

## Cluster color scheme

Matches the Obsidian graph tag groups so the site and the vault read the same.

- pkm: blue `#5b8def`
- ai: green `#3aab6b`
- architecture: orange `#e08a1a`
- fintech: purple `#a364d9`
- moc and hubs: cream `#efe7c8`
- person: pink `#e07090`
- project: yellow `#ecc94b`
- daily: gray `#6b7280`
- bridge: orange-red `#ff7a3d`, the highlight color

## Graph dataset, 35 notes

The interactive graph and the Obsidian vault share one dataset. The full node and link arrays live in the `graphData` object inside `index.html`. That object is the single source of truth. If you regenerate vault markdown, mirror those links exactly.

Structure:

- MOC hubs (5): Home, Knowledge Management MOC, AI Engineering MOC, Software Architecture MOC, Fintech MOC
- PKM (8): Zettelkasten, Atomic Notes, PARA Method, Maps of Content, Backlinks, Progressive Summarization, Spaced Repetition, Knowledge Graph
- AI (7): Large Language Models, Retrieval Augmented Generation, Vector Embeddings, Vector Database, AI Agents, Model Context Protocol, Semantic Search
- Architecture (4): Microservices, Event-Driven Architecture, DevSecOps, Kubernetes
- Fintech (3): Core Banking System, Cross-Border Payments, Blockchain
- People (3): Niklas Luhmann, Tiago Forte, Andy Matuschak
- Projects (2): Second Brain Demo, Personal LLM Stack
- Daily (3): 2026-05-26, 2026-05-27, 2026-05-28

Bridge nodes, which carry two clusters and hold the graph together:

- Knowledge Graph, tagged pkm and ai, the star bridge
- Retrieval Augmented Generation, tagged ai and pkm
- Model Context Protocol, links the ai cluster to the project cluster

The vault notes use folders by domain (00-MOC, PKM, AI, Architecture, Fintech, People, Projects, Daily) and frontmatter tags matching the color scheme above.

## Conventions, apply everywhere

- No emoji anywhere, including code and comments.
- No em dashes.
- Thai and English both used. Body copy on the teaching page is Thai, technical terms stay in English.
- Direct and practical tone, no filler.

## Useful commands

Local preview:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Push:

```bash
git add .
git commit -m "your message"
git push origin main
```

Watch the deploy, if gh CLI is installed and authed:

```bash
gh run watch
```
