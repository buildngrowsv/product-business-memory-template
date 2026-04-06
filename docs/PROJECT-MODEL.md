# Project model — business repo + code repo(s)

## One product, two sides of Git

| Sub-repo role | Count | Purpose | Typical name |
|---------------|-------|---------|----------------|
| **Business memory** | **Exactly one** per product | Departments, `PRODUCT-TRACKER.md`, GTM, pricing, lifecycle, SEO briefs — **not** production source code | `your-org/business-<github-path-with-slashes-as-dashes>` |
| **Implementation** | **One or more** | Application, API, workers, static site, mobile — **anything that deploys** | `your-org/web-app`, `your-org/api`, … |

**Why separate:** Business memory changes when strategy changes; code changes when implementation changes. Agents and humans file durable strategy in **business**; `STATUS.md` / `NEXT-ACTION.md` live in **each code** repo.

## Pairing rules

1. The **business** repo root `README.md` lists **every** code repo (name, role, Git URL).
2. **BridgeMind** (or your task system) can reference both; execution detail stays in code repos’ engineering docs.
3. **`PRODUCT-TRACKER.md`** lives only on the **business** repo root — it is the cross-department roll-up for the product.

## Multi-repo code (split stack)

Examples:

- Monolith: one Next.js repo only.
- Split: `web`, `api`, `workers`, `marketing-site`, `ios`.

The **business** repo still stays **one**; complexity is in **multiple remotes** under `code/` when using an optional shell (see [ON-DISK-LAYOUT.md](ON-DISK-LAYOUT.md)).
