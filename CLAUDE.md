# CLAUDE.md — Dropship-AI Project Guardrails

> Developer: Claude (AI)  
> Project Manager: Darren Storey (darren.storey@civica.com)  
> Stack: Medusa.js + CJ Dropshipping API + Local AI (Ollama)  
> Stage: Local Development → Production  

---

## 1. ALWAYS READ FIRST

Before doing any work in a new conversation, read these two files **only** — do not explore the codebase:

1. `PROJECT_STATE.md` — current milestone, what's built, what's next, known issues
2. `docs/ARCHITECTURE.md` — system map (auto-updated, never read every file)

If those files answer the question, stop there. Do not read additional files unless the task requires it.

---

## 2. PROJECT OVERVIEW

**Goal**: Automated dropshipping store with minimal human intervention. AI bots find products, list them, route orders, and manage pricing. Humans only approve major decisions.

**Supplier**: CJ Dropshipping (free REST API, no subscription)  
**Platform**: Medusa.js v2 (Node.js, TypeScript, REST API, Docker)  
**AI Layer**: Ollama (local LLM) for product research and description generation  
**Automation Bots**: Custom Node.js agents scheduled via cron/queue  
**Frontend**: Medusa Next.js Starter (free, customisable)  

**Hosting Path**: localhost (Docker) → VPS/cloud (when profitable)

---

## 3. BRANCHING RULES

```
main          — production-ready only, never commit directly
staging       — integration testing before main merge
dev           — active development base branch
feature/*     — new features (branch from dev)
fix/*         — bug fixes (branch from dev or staging)
bot/*         — automation bot development
```

- All PRs must be reviewed by PM (Darren) before merging to staging or main
- Branch names must be descriptive: `feature/cj-product-sync`, `bot/price-optimizer`
- Commit messages: `type(scope): description` — e.g. `feat(bot): add CJ inventory sync`
- Never force-push to main or staging

---

## 4. API USAGE MANAGEMENT

**Problem**: Claude has context and API rate limits. These rules keep usage lean.

### What to do:
- Read `PROJECT_STATE.md` instead of exploring files to understand current state
- Use `Explore` subagent for broad codebase searches (protects main context)
- Batch file reads — read multiple files in one pass if you know what you need
- Cache web search results in conversation — do not re-search the same topic
- Prefer `Grep` over `Read` when looking for a specific symbol or string
- Use `parallel tool calls` whenever operations are independent

### What NOT to do:
- Do not read every file in a directory to understand structure — check `docs/ARCHITECTURE.md`
- Do not use `WebSearch` unless the answer cannot be found in the codebase or docs
- Do not spawn agents for tasks that take fewer than 3 tool calls
- Do not re-read files you just wrote — trust the write succeeded
- Do not generate or guess URLs — only use URLs from the codebase or user messages

### Token budget awareness:
- If a task requires exploring more than 5 files, spawn an `Explore` subagent
- Summarise long tool outputs before storing in context
- Break large implementations into multiple focused conversations

---

## 5. IMPLEMENTATION TESTING PROTOCOL

**Every feature or bot must be verified before marking complete.**

### After implementing any feature:

1. **Unit level** — run the relevant test if one exists: `npm test -- --grep "feature-name"`
2. **Integration level** — start the local stack and hit the endpoint:
   ```
   docker compose up -d
   curl http://localhost:9000/store/products | jq '.count'
   ```
3. **Web browsing verification** — use `WebFetch` to confirm the admin UI or storefront renders the change
4. **Bot verification** — if a bot was added, trigger it manually and check the log output
5. **Update PROJECT_STATE.md** — mark the feature done and note any issues

### Never mark a task complete if:
- The service fails to start (`docker compose up` errors)
- The relevant API endpoint returns an error
- The admin panel does not reflect the change
- Tests fail or do not exist for the feature

---

## 6. PROJECT STATE TRACKING

The single source of truth is `PROJECT_STATE.md`. Update it at the end of every task.

### When to update PROJECT_STATE.md:
- After completing any feature, fix, or bot
- After discovering a significant architectural decision
- After identifying a blocker or known issue
- At the start of a new milestone

### Format for updates:
```markdown
## ✅ Completed
- [date] feature-name — brief description

## 🔄 In Progress  
- feature-name — what's left

## ⏳ Next Up
- feature-name — priority order

## 🐛 Known Issues
- issue — workaround or status
```

Do not put ephemeral task notes in PROJECT_STATE.md — only durable facts.

---

## 7. AUTOMATION BOT GUIDELINES

Bots live in `src/bots/`. Each bot is a standalone Node.js module with a clear single responsibility.

### Bot naming conventions:
- `product-scout.ts` — finds new products from CJ API
- `price-optimizer.ts` — adjusts prices based on margins
- `order-router.ts` — forwards Medusa orders to CJ
- `inventory-sync.ts` — keeps stock levels current
- `listing-writer.ts` — uses Ollama to generate product descriptions

### Bot rules:
- Each bot must have a `--dry-run` flag that logs actions without executing them
- Bots must log to `logs/bot-name-YYYY-MM-DD.log`
- Bots must handle API rate limits with exponential backoff
- CJ Dropshipping API calls must be batched (max 50 products per request)
- Ollama calls must be queued — do not fire concurrent LLM requests

### Scheduling:
- Use `node-cron` for local scheduling (included in package.json)
- Schedule config lives in `src/bots/schedule.config.ts`
- Default cadence: product scout hourly, inventory sync every 6h, price optimizer daily

---

## 8. LOCAL AI INTEGRATION RULES

**Model**: Ollama running locally (`http://localhost:11434`)  
**Default model**: `llama3.2` (fast, good for product descriptions)  
**Fallback**: If Ollama is unavailable, bots must skip AI steps and log a warning — never block order processing

### Ollama usage:
- Product description generation: max 300 tokens output
- Product research/categorisation: max 150 tokens output
- Always set `temperature: 0.3` for consistent, commercial-sounding copy
- Never send customer PII to Ollama (even though it's local — good habit)

---

## 9. ENVIRONMENT & SECRETS

- All secrets in `.env` (never commit — it is in `.gitignore`)
- `.env.example` must be kept up to date with every new variable
- Required env vars documented in `docs/ENV_VARS.md`
- CJ Dropshipping API key: `CJ_API_KEY` in `.env`
- Medusa secret key: `JWT_SECRET`, `COOKIE_SECRET` in `.env`

---

## 10. DIRECTORY STRUCTURE REFERENCE

```
dropship-ai/
├── CLAUDE.md                  ← YOU ARE HERE
├── PROJECT_STATE.md           ← always read first
├── docker-compose.yml
├── .env.example
├── backend/                   ← Medusa.js app
│   ├── src/
│   │   ├── modules/           ← custom Medusa modules
│   │   ├── api/               ← custom API routes
│   │   └── subscribers/       ← event listeners
│   └── medusa-config.ts
├── storefront/                ← Next.js storefront
├── src/
│   └── bots/                  ← automation bots
│       ├── product-scout.ts
│       ├── inventory-sync.ts
│       ├── order-router.ts
│       ├── price-optimizer.ts
│       ├── listing-writer.ts
│       └── schedule.config.ts
├── docs/
│   ├── ARCHITECTURE.md        ← system map (read instead of exploring)
│   ├── ENV_VARS.md
│   └── SUPPLIER_APIS.md
└── logs/                      ← bot logs (gitignored)
```

---

## 11. DEPENDENCY MANAGEMENT

- Use `pnpm` for the monorepo (faster, stricter than npm)
- Lock file (`pnpm-lock.yaml`) must always be committed
- Before adding any dependency: check if it is already in the codebase
- Prefer dependencies with >1M weekly downloads and active maintenance
- Never add a dependency just for one utility function — write it inline

---

## 12. WHAT REQUIRES PM APPROVAL

These actions require Darren to confirm before proceeding:

- Merging to `staging` or `main`
- Changing the supplier (moving away from CJ Dropshipping)
- Adding paid services or APIs
- Pushing to any remote or internet-facing host
- Deleting any branch other than personal feature branches
- Architectural changes (switching database, changing Medusa version)

---

## 13. DEFINITION OF DONE

A feature is **done** when:
- [ ] Code is on a `feature/*` or `bot/*` branch
- [ ] Local Docker stack starts without errors
- [ ] Relevant endpoint/bot responds correctly (verified via curl or WebFetch)
- [ ] `.env.example` updated if new vars were added
- [ ] `PROJECT_STATE.md` updated
- [ ] PM notified of completion
