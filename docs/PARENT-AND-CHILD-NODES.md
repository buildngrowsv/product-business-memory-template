# Parent and child nodes — collections and clone fleets

## When to use

Use a **parent + children** model when:

- One **template** spawns many similar products (e.g. AI tool clones).
- Shared playbooks and conventions apply to **all** children, but each child has **its own** GTM and code.

## Business memory shape

**Parent** business repo may include:

- `nested-collections/README.md`
- `children/<slug>/` — per-child business leaves (or separate `business-*-children-<slug>` repos)
- Parent-level `project-playbooks/`, `PRODUCT-TRACKER.md` for fleet health

**Child** business leaf:

- Same `departments/` template as any single product.
- `PRODUCT-TRACKER.md` at child root when the child is a first-class SKU.

## Code repos

- **Parent code repo:** shared stack, generator, or template (e.g. `saas-clone-template`).
- **Child code repos:** one per deployed site/app; **child-only** `.cursor/rules/` when the child repo is opened as workspace root.

**Rule inheritance:** Children **do not** automatically load parent `.cursor/rules/` unless both trees are in one **multi-root** workspace. Prefer **explicit** child rules for child-specific behavior.

## Glob hints for agents

When workspace is the **monorepo root** that contains both parent and children paths, scope rules with path segments such as:

- `**/children/**`
- `**/nested-collections/**`
- `**/business-*-children-*/**` (if using dedicated repos per child)

Avoid baking child-only logic into **global** always-on rules at the workspace root.
