# Department tree reference (business repo)

Each **product** business repo uses a **`departments/`** tree with **eight** top-level departments. Under **`marketing/`**, use an **enterprise-style** subtree (leadership, brand, SEO, paid, email lifecycle, etc.) so globs like `**/seo-and-content/**` and `**/email-lifecycle-and-crm/**` stay stable.

## Top-level departments

```text
departments/
├── customer-support/
├── distribution/
├── engineering/
│   ├── platform-and-architecture/
│   ├── product-engineering/
│   └── quality-and-release/
├── infrastructure/
├── legal-compliance/
├── marketing/                    # See expanded marketing tree below
├── product/
│   ├── research-and-insights/
│   ├── roadmap-and-prioritization/
│   ├── ux-and-design/
│   ├── specs-and-prds/
│   ├── metrics-and-experiment-review/
│   └── discovery-and-prototyping/
└── revenue-payments/
```

## Marketing subtree (representative)

```text
marketing/
├── marketing-leadership-and-strategy/
├── brand-and-creative/
├── positioning-and-messaging/
├── product-marketing/
├── content-and-editorial/
├── seo-and-content/
│   └── internal-linking/
├── organic-social-and-community/
├── performance-paid-media/
│   └── programmatic-and-dsp/
├── email-lifecycle-and-crm/
├── marketing-operations-and-martech/
├── analytics-attribution-and-bi/
├── experimentation-and-cro/
├── pr-and-communications/
├── events-and-field-marketing/
├── localization-and-international/
├── partner-and-channel-marketing/
├── compliance-and-claims-review/
└── launch-and-distribution/
```

## Task files

Under each **lane** that tracks work, use:

- **`tasks/AREA-TASKS-CURRENT.md`**

Sections (searchable headings):

```markdown
## Roadmap (themes / quarters)
## Backlog (prioritized — not started)
## Current (in progress)
## Done (recent — optional)
```

## Roll-up

- **`PRODUCT-TRACKER.md`** at the **root** of the business repo — one screen for department health and blockers.

## Population order (when empty)

Suggested priority: revenue → quality/release gate → roadmap → SEO → positioning → distribution → paid → legal → infra → support. Adapt to your product.
