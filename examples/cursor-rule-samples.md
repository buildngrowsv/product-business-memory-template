# Cursor rule samples (YAML frontmatter)

Copy into `.cursor/rules/<name>.mdc`. Adjust paths for your org and workspace layout.

## Always-on (coordination)

```yaml
---
description: Swarm coordination and shared artifacts
alwaysApply: true
---
```

## Scoped to business operations hub (monorepo workspace)

```yaml
---
description: Filing and structure inside portfolio business-operations
alwaysApply: false
globs:
  - "**/Github/business-operations/**"
---
```

## Portfolio SEO capability hub

```yaml
---
description: Portfolio SEO hub — project log and resources
alwaysApply: false
globs:
  - "**/central-playbooks/capabilities/seo/**"
---
```

## Per-product SEO (business memory)

```yaml
---
description: Product marketing SEO and content lanes
alwaysApply: false
globs:
  - "**/departments/marketing/seo-and-content/**"
  - "**/seo-and-content/**"
---
```

## All business-memory departments (per-product repos)

```yaml
---
description: Department README and task hygiene
alwaysApply: false
globs:
  - "**/Github/business-*/**/departments/**"
---
```

## Single code repo (when this repo is workspace root)

```yaml
---
description: Implementation defaults for this service
alwaysApply: false
globs:
  - "**/*"
---
```

## Parent/child business memory

```yaml
---
description: Nested children under business-saas-clone-template style trees
alwaysApply: false
globs:
  - "**/Github/business-*/**/children/**"
  - "**/nested-collections/**"
---
```

**Note:** Cursor versions differ on whether `globs` accepts YAML lists or comma-separated strings — test in your build.
