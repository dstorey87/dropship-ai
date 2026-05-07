# PROJECT STATE — Dropship-AI

> Last updated: 2026-05-07  
> Current milestone: **M0 — Project Setup**  
> Active branch: `main` (initial scaffolding only)

---

## ✅ Completed

- [2026-05-07] CLAUDE.md guardrails created — developer rules, bot guidelines, API usage management
- [2026-05-07] PROJECT_STATE.md created — project tracking file

---

## 🔄 In Progress

- Nothing yet — awaiting PM sign-off on stack choice before scaffolding begins

---

## ⏳ Next Up (Priority Order)

1. **M1 — Local Stack Setup**
   - Scaffold Medusa.js v2 backend via `create-medusa-app`
   - Add Next.js storefront (Medusa starter)
   - Docker Compose for Medusa + PostgreSQL + Redis
   - Verify admin panel loads at `localhost:9000/app`
   - Verify storefront loads at `localhost:8000`

2. **M2 — CJ Dropshipping Integration**
   - Register CJ Dropshipping developer account + get API key
   - Build `product-scout.ts` bot — search and import products
   - Build `inventory-sync.ts` bot — keep stock levels current
   - Build `order-router.ts` bot — forward Medusa orders to CJ

3. **M3 — Local AI Layer**
   - Install Ollama + `llama3.2` model
   - Build `listing-writer.ts` bot — generate product descriptions
   - Build `price-optimizer.ts` bot — margin-based pricing

4. **M4 — Automation Scheduling**
   - Wire all bots to `schedule.config.ts`
   - Add `--dry-run` flags to all bots
   - Set up log rotation

5. **M5 — Storefront Polish**
   - Customise Next.js storefront branding
   - SEO meta tags automated from AI descriptions
   - Basic order confirmation emails (Resend free tier)

6. **M6 — Production Deployment**
   - Choose VPS (Railway / Render free tier → paid)
   - CI/CD pipeline via GitHub Actions
   - Domain + SSL

---

## 🐛 Known Issues

- None yet

---

## 📐 Key Architectural Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Commerce platform | Medusa.js v2 | Free, REST API, TypeScript, Docker, AI-first design |
| Dropshipping supplier | CJ Dropshipping | Free API, no subscription, global warehouses |
| Local AI | Ollama + llama3.2 | Runs fully offline, no API cost |
| Database | PostgreSQL (Medusa default) | Reliable, free, Docker-friendly |
| Package manager | pnpm | Faster, stricter, monorepo support |
| Scheduling | node-cron | Lightweight, no external service needed |

---

## 📊 Milestones Overview

| Milestone | Status | ETA |
|-----------|--------|-----|
| M0 — Project Setup | ✅ Done | 2026-05-07 |
| M1 — Local Stack | ⏳ Not started | TBD |
| M2 — CJ Integration | ⏳ Not started | TBD |
| M3 — AI Layer | ⏳ Not started | TBD |
| M4 — Scheduling | ⏳ Not started | TBD |
| M5 — Storefront Polish | ⏳ Not started | TBD |
| M6 — Production | ⏳ Not started | TBD |
