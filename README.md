# Product business memory — open template

**What this is:** A portable specification for how to organize **one product** as:

1. **One business-memory repository** (GTM, departments, `PRODUCT-TRACKER`, pricing, SEO briefs — *how the business runs*).
2. **One or more implementation (code) repositories** (*what ships*: web, API, workers, marketing site, mobile, etc.).

Optional **on-disk parent folder** (“project shell”) groups `business/` + `code/<repo>/` with symlinks.

**Who it is for:** Teams using Cursor, Claude Code, or similar agents that apply rules via **path globs** and need a **stable folder vocabulary** across repos.

## Documentation in this repo

| Doc | Contents |
|-----|----------|
| [docs/PROJECT-MODEL.md](docs/PROJECT-MODEL.md) | One product = business repo + N code repos; pairing rules |
| [docs/ON-DISK-LAYOUT.md](docs/ON-DISK-LAYOUT.md) | Parent folder, project shell, multi-repo `code/` |
| [docs/RULES-AND-GLOBS-BY-LAYER.md](docs/RULES-AND-GLOBS-BY-LAYER.md) | **Glob rules at each level** — UserRoot, `business-operations`, `business-*`, code repos, parent/child |
| [docs/PARENT-AND-CHILD-NODES.md](docs/PARENT-AND-CHILD-NODES.md) | Collection products, nested `children/`, clone-fleet pattern |
| [docs/DEPARTMENT-TREE-REFERENCE.md](docs/DEPARTMENT-TREE-REFERENCE.md) | Abbreviated `departments/` tree + `AREA-TASKS-CURRENT.md` convention |

## Architecture (high level)

```mermaid
flowchart TB
  subgraph optional["Optional on-disk parent (e.g. portfolio shell)"]
    B["business/ → symlink to business-* repo"]
    C["code/"]
    C --> C1["repo A / web"]
    C --> C2["repo B / api"]
    C --> C3["repo C / …"]
  end
  subgraph git["Git remotes — canonical"]
    BR["business-<product-path> — ONE per product"]
    R1["implementation repo 1"]
    R2["implementation repo 2"]
  end
  B -.-> BR
  C1 -.-> R1
  C2 -.-> R2
```

**Portfolio / operator hub (optional):** A separate private repo (e.g. `business-operations`) holds **cross-product** SOPs, `central-best-practices/`, and `central-playbooks/capabilities/` — not required to adopt this template for a single product.

## Adoption

1. Create `business-<your-product-path>` with `README.md`, `PRODUCT-TRACKER.md`, `departments/` (see [DEPARTMENT-TREE-REFERENCE.md](docs/DEPARTMENT-TREE-REFERENCE.md)).
2. Create or link each code repo; list **all** remotes in the business repo README.
3. Add `.cursor/rules/*.mdc` (Cursor) or `.claude/rules/*.md` (Claude) per [RULES-AND-GLOBS-BY-LAYER.md](docs/RULES-AND-GLOBS-BY-LAYER.md).
4. If you use a monorepo workspace root, add **scoped** rules with globs that match **stable path segments** (`departments/`, `seo-and-content/`, `internal-linking/`, …).

## License

MIT — see [LICENSE](LICENSE). Templates and documentation are provided as-is.

## Relationship to upstream

This template was extracted from a production **portfolio business-operations** layout. You can fork and adapt naming (`your-org/business-*`) without depending on any private repository.
