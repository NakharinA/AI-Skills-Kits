# agent-skill-kit

A token-efficient skill system for AI agents to understand your codebase, break down features, and create Jira tickets automatically.

Built for projects running **NuxtJS + NestJS + Prisma** with a microservice backend.

---

## The Problem

Most AI agent setups inject every skill into the system prompt upfront. When you have dozens of pages and services, this blows up your context fast — and the agent still doesn't know which file to edit.

## The Solution: On-Demand Skill Loading

This kit uses a **3-level progressive disclosure** pattern:

```
INDEX.md         → always loaded (~200 tokens)
    ↓
[section]-index  → loaded when section is relevant (~300 tokens)
    ↓
[page/service]   → loaded only when needed (~400 tokens)
```

A typical request touches **3–4 files totaling ~2,500 tokens** instead of loading everything at once.

---

## What's Inside

```
agent-skill-kit/
│
├── INDEX.md                          # Entry point — agent reads this first
│
├── maps/
│   ├── consumer-index.md             # Routes consumer requests to the right page file
│   ├── admin-index.md                # Routes admin requests to the right page file
│   ├── backend-index.md              # Routes to service files or flow files
│   │
│   ├── pages/
│   │   ├── consumer-home.md
│   │   ├── consumer-product.md
│   │   ├── consumer-checkout.md      # Split into its own file — complex page
│   │   ├── consumer-cart.md
│   │   ├── consumer-account.md
│   │   ├── consumer-auth.md
│   │   ├── admin-dashboard.md
│   │   ├── admin-orders.md
│   │   ├── admin-products.md
│   │   ├── admin-users.md
│   │   └── admin-settings.md
│   │
│   ├── backend/
│   │   ├── auth-service.md
│   │   ├── user-service.md
│   │   ├── product-service.md
│   │   └── order-service.md
│   │
│   └── flows/                        # Cross-service flows with rollback matrix
│       ├── checkout-flow.md
│       ├── user-registration-flow.md
│       └── order-cancellation-flow.md
│
├── process/
│   └── task-breakdown.md             # How to split features into tasks + send to Jira MCP
│
├── schema/
│   └── data-models.md                # Prisma models (only key fields, not full schema copy)
│
└── generators/                       # Meta-skills that generate skill files from your repo
    ├── generate-all-skills.md        # Run this first — orchestrates everything
    ├── generate-nuxtjs-skills.md     # Reads pages/, composables/, nuxt.config.ts
    ├── generate-nestjs-skills.md     # Reads modules, controllers, cross-service calls
    └── generate-prisma-skills.md     # Reads schema.prisma, detects patterns
```

---

## How It Works

### 1. Filling in the Templates

Every file in `maps/` and `schema/` contains `[placeholders]` for your actual project data.

Fill in your real routes, file paths, services, and business rules. The structure is already there — you're just swapping placeholders for real values.

### 2. Or: Let the Agent Generate Them

If your project already has code, skip manual filling. Use the generators instead:

```
"generate skills จาก repo ทั้งหมด"
```

The agent will run `generators/generate-all-skills.md`, read your actual codebase, and produce filled-in skill files automatically.

Generator order matters and is handled automatically:
1. **Prisma** → builds `schema/data-models.md` first
2. **NestJS** → builds `maps/backend/` and `maps/flows/`
3. **NuxtJS** → builds `maps/pages/` for each frontend
4. **INDEX** → assembled last from everything above

### 3. Hosting on GitHub

Push your filled-in skills to a GitHub repo. Configure your agent to fetch from raw URLs:

```
https://raw.githubusercontent.com/[user]/[repo]/main/INDEX.md
```

The agent fetches `INDEX.md` on startup, then pulls individual files on demand — never the whole repo at once.

---

## Token Usage per Request

| Request type | Files loaded | Approx. tokens |
|---|---|---|
| Single page feature (frontend only) | INDEX + 1 section index + 1 page + process | ~2,500 |
| Single service feature (backend only) | INDEX + backend-index + 1 service + process | ~2,800 |
| Cross-service feature | INDEX + backend-index + 1 flow + process | ~3,200 |
| Feature touching DB | + schema/data-models.md | +600 |
| Full stack feature | INDEX + 2 section indexes + 1 page + 1 service + process | ~4,500 |

Compare to loading everything upfront: **10,000+ tokens**.

---

## Jira Integration

This kit is designed to work with **Jira via MCP** — not templated API calls.

`process/task-breakdown.md` tells the agent *how to think* about splitting work. The actual ticket creation is handled by your Jira MCP server. No format string gymnastics, no custom API wiring.

The agent produces:
- 1 Epic per feature
- Stories per layer (consumer-fe / admin-fe / backend / db)
- Dependency links (`blocked by`) in the right order
- Labels from a consistent set

---

## System Prompt

Keep it short. The skills do the heavy lifting.

```
You are a PM agent for [Project Name].

On startup, fetch and read:
- INDEX.md

When handling a request:
1. Check INDEX.md to identify which skill files are needed
2. Fetch only those files (do NOT fetch all)
3. Break down the feature using process/task-breakdown.md
4. Use Jira MCP to create Epic + Stories

Keep context lean — fetch skills on demand, not upfront.
```

---

## Updating Skills

| When | What to update |
|---|---|
| Add a new page | Add entry to section index + create page file |
| Add a new service | Add entry to backend-index + create service file |
| Add a cross-service flow | Create flow file + add entry to backend-index |
| Change Prisma schema | Re-run `generate-prisma-skills.md` or edit `schema/data-models.md` |
| Big refactor | Re-run `generate-all-skills.md` from scratch |

---

## Stack Compatibility

| Layer | Supported |
|---|---|
| Frontend | NuxtJS (pages/ and app router) |
| Backend | NestJS (module-based structure) |
| ORM | Prisma |
| Database | PostgreSQL |
| Project Management | Jira (via MCP) |
| Agent Platforms | Hermes Agent, OpenClaw, mcp-agent, or any agent that can fetch URLs |

---

## License

MIT
