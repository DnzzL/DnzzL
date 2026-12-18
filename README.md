## Thomas Legrand

**Data scientist for five years, full-stack engineer since.**
I shipped NLP at 1,000 req/s before it was fashionable. Now I build the products around the models —
agentic pipelines, retrieval, self-hosted tools on my own time.

```ts
interface Engineer {
  focus: "ml → product";
  since: "2018, in production";
  stack: [TypeScript, Effect, Vue, Go, Python];
  rule: "a number beats an adjective";
}
```

### Flagship

- **[notara](https://github.com/DnzzL/notara)** ![stars](https://img.shields.io/github/stars/DnzzL/notara?style=flat-square&label=stars) — the notes app you actually own. A self-hosted Notion
  alternative: block editor, inline databases, real-time collaboration. Entire backend in Effect, one
  SQLite file per workspace, one container, no cloud. [Live demo](https://demo.notara.legrand.sh).
  Architecture and licensing decisions recorded as ADRs in the repo. The largest thing I have built solo.

### Agent tooling — the Herdr suite

- **[herdr-automations](https://github.com/DnzzL/herdr-automations)** ![stars](https://img.shields.io/github/stars/DnzzL/herdr-automations?style=flat-square&label=stars) — scheduled tasks for coding
  agents. A prompt, a cron line, a fresh git worktree per run. Go, prebuilt binaries, no store.
- **[herdr-docket](https://github.com/DnzzL/herdr-docket)** — give a task to a named coding agent: it
  opens a PR, a second agent verifies it, a merge gate in code merges it — or hands it to you.
- **[herdr-idle](https://github.com/DnzzL/herdr-idle)** — idle agent panes give back their RAM;
  Enter resumes the same conversation.
  **[herdr-huddle](https://github.com/DnzzL/herdr-huddle)** — live-share an agent pane with teammates.

### Also building

- **[cantine](https://github.com/DnzzL/cantine)** — unofficial Swile CLI. Read-only, no password, Go.
- **[permis-bateau-rag](https://github.com/DnzzL/permis-bateau-rag)** — a full RAG pipeline with a real
  benchmark: 60 stratified questions, 10 out-of-domain traps. The knowledge graph I spent weeks on
  *lost* to plain cosine similarity on ranking, so I cut it and
  [wrote up why](https://thomas.legrand.sh/blog/260817-permis-bateau-rag/).
- **[DishNow v2](https://thomas.legrand.sh/projects/dishnow)** — AI recipe extraction and meal
  planning. Nuxt 4, PocketBase, Mistral for extraction and generation, shipped to iOS and Android
  via Capacitor, pay-what-you-want.
- **gostrap** (private beta) — a Strapi-compatible headless CMS in Go, verified page-by-page against
  a production website before cutover. Happy to discuss.

### At work

Full-stack engineer at FREELANCEREPUBLIK on **Jemmo**, an AI talent-matching SaaS: a plan-then-execute
agentic pipeline, vector search over 22M profiles, and a remote MCP server exposing it to AI assistants
over authenticated OAuth sessions.

### Elsewhere

[thomas.legrand.sh](https://thomas.legrand.sh) · [case studies](https://thomas.legrand.sh/projects) ·
[X](https://x.com/thomasd_legrand) · [LinkedIn](https://www.linkedin.com/in/thomas-d-legrand/) ·
[Data for Good](https://www.dataforgood.fr/) contributor
