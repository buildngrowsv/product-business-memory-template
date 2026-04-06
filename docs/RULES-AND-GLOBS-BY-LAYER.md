# Rules and globs by layer

Agents (Cursor, Claude Code, etc.) should use **stable path segments** so rules apply predictably. This document maps **where rule files live** and **example globs / paths** at each level.

**Frontmatter:**

| Tool | File pattern | Scope field |
|------|----------------|-------------|
| Cursor | `.cursor/rules/*.mdc` | `globs` (array or comma-separated), `alwaysApply` |
| Claude Code | `.claude/rules/*.md` | `paths:` or `globs:` |
| Legacy | `.cursorrules` | entire repo when that folder is workspace root |

---

## Layer 0 — Workspace root (monorepo / UserRoot style)

**When:** Workspace root is a **large tree** containing many repos (e.g. `Github/*`).

**Behavior:** Globs are usually **relative to workspace root**. Paths under nested repos often need a prefix such as `**/Github/...` or `**/Github/business-*/**`.

**Example — Cursor (illustrative):**

| Rule topic | `alwaysApply` | Example `globs` |
|------------|---------------|-------------------|
| Always on (coordination, tooling) | `true` | *(omit globs)* |
| Business operations hub | `false` | `**/Github/business-operations/**` |
| Portfolio SEO capability hub | `false` | `**/central-playbooks/capabilities/seo/**` |
| Internal linking program | `false` | `**/internal-linking/**` |
| Per-product SEO lane | `false` | `**/departments/marketing/seo-and-content/**`, `**/seo-and-content/**` |
| Performance paid media (Meta, Google, etc.) | `false` | `**/performance-paid-media/**` |
| Programmatic / DSP (not Meta/Google UI) | `false` | `**/programmatic-and-dsp/**`, `**/capabilities/paid-media-and-dsp/**` |
| All department lanes (business memory) | `false` | `**/Github/business-*/**/departments/**` |
| Task files | `false` | `**/tasks/**/AREA-TASKS-CURRENT.md` |
| Parent/child business trees | `false` | `**/Github/business-*/**/children/**`, `**/nested-collections/**` |

Prefer **fixed segments** (`seo-and-content`, `internal-linking`) over fuzzy `**/*seo*/**` to reduce false positives.

---

## Layer 1 — `business-operations` (portfolio hub) as workspace

**When:** Cursor opens **only** the portfolio repo (workspace root = that repo).

**Behavior:** Globs are **shorter** — no `Github/business-operations/` prefix.

**Examples:**

| Concern | Example globs |
|---------|----------------|
| Repo-wide structure | `**/*` or `alwaysApply: true` |
| Capability hubs | `central-playbooks/capabilities/seo/**`, `central-playbooks/capabilities/internal-linking/**` |
| Paid / DSP hub | `central-playbooks/capabilities/paid-media-and-dsp/**` |
| General SOPs | `general-sops/**` |

---

## Layer 2 — Dedicated `business-<product>` repo as workspace

**When:** Workspace root is **one** business-memory repo.

**Behavior:** Use globs like `departments/**`, `**/marketing/**`, `**/tasks/**`. UserRoot-style `Github/business-*/**` is unnecessary.

**Optional rule:** `business-memory-pointer.mdc` with `globs: "**/*"` pointing engineers to the code repo(s).

---

## Layer 3 — Single **code** repo as workspace

**When:** Workspace root is **one** implementation repo.

**Behavior:** Rules here **do not** load when the workspace is a parent monorepo — **project rules stay in the project**.

**Examples:**

| File | Example globs |
|------|----------------|
| Whole repo | `**/*` |
| Source only | `src/**/*`, `app/**/*` |

---

## Layer 4 — Parent **code** repo with embedded children (clone fleet)

**When:** One git repo contains `clone-1-foo/`, `clone-2-bar/` as subprojects.

**Behavior:**

- **Parent** rules under repo root `.cursor/rules/` — shared defaults, `globs` e.g. `**/*` or `packages/**/*`.
- **Child** rules under `clone-1-foo/.cursor/rules/` — **only** when that subfolder is the workspace root or included in multi-root.

---

## Layer 5 — Claude Code `paths:` (UserRoot workspace)

When using **Claude Code** with workspace = monorepo root, mirror the same concerns with `paths:`:

| Concern | Example `paths:` |
|---------|-------------------|
| Business operations | `Github/business-operations/**/*` |
| Portfolio SEO | `Github/your-org/business-operations/central-playbooks/capabilities/seo/**/*` |
| Single product code | `Github/your-org/my-app/**/*` |
| Parent + business + children | Multiple path lines for `saas-clone-template`, `business-saas-clone-template`, `business-*-children-*` |

---

## Quick lookup by concern

| Concern | Typical glob / path segment |
|---------|----------------------------|
| Portfolio SEO hub | `**/capabilities/seo/**` |
| Product `seo-and-content` | `**/departments/marketing/seo-and-content/**` |
| Internal linking | `**/internal-linking/**` |
| Paid media (channels) | `**/performance-paid-media/**` |
| DSP / programmatic | `**/programmatic-and-dsp/**` |
| Email / lifecycle (marketing dept) | `**/email-lifecycle-and-crm/**` |
| Department lanes | `**/departments/**` |
| Capability hub (paid) | `**/capabilities/paid-media-and-dsp/**` |

---

## Samples

See [examples/cursor-rule-samples.md](../examples/cursor-rule-samples.md) for copy-paste YAML frontmatter.
