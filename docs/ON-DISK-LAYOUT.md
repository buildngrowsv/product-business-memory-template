# On-disk layout — parent folder, project shell, parent nodes

## Optional parent folder (project shell)

Not required. Many teams keep **separate clones** of `business-*` and each code repo anywhere on disk. When you want **one folder per product** in the file manager or IDE:

```text
<ProjectRoot>/                    # e.g. portfolio-product-shells/<product-key>/
├── README.md                     # BridgeMind id, links to business + all code remotes
├── business/                     # Symlink → clone of business-<product>
└── code/                         # One subfolder per implementation repo
    ├── <primary>/                # e.g. nextjs-app
    ├── <api>/                    # optional second remote
    └── <site>/                   # optional marketing site
```

Each path under `code/<name>/` is typically a **symlink** to `../Github/<repo>` or a full clone.

## “Parent node” without shell

If you skip `<ProjectRoot>`, the **same logical structure** exists as independent clones; the **business** repo README is the pairing document.

## Portfolio / operator parent

A **company-wide** repo (often private) can sit **above** products: it holds `central-best-practices/`, `general-sops/`, `central-playbooks/capabilities/` (SEO hub, internal linking, paid media, email). That repo is **not** a substitute for per-product `business-*` trees — it is **cross-product** policy.

## Parent / child **products** (collections)

Some offerings are **collections**: a **parent** product (template, fleet, suite) and **child** SKUs (each with its own business leaf and code repo). See [PARENT-AND-CHILD-NODES.md](PARENT-AND-CHILD-NODES.md).
