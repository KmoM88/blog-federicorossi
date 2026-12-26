# blog.federicorossi.com.ar (`KmoM88/blog-federicorossi`)

Personal engineering blog for **Federico Rossi** covering ROS 2 infrastructure, DevOps, Linux systems, and homelab architecture.

- **Parent Landing:** [https://federicorossi.com.ar](https://federicorossi.com.ar)
- **Theme:** `evangelion` (NERV / MAGI tactical aesthetic)
- **Generator:** Built offline via the generic Jinja2 static blog engine in **`KmoM88/infra-hub`** (`tools/blog-generator/`).

---

## Repository Structure

```text
blog-federicorossi/
├── blog.yaml          # Site configuration (core metadata, theme, nav links, feature flags)
├── posts/             # Markdown articles with YAML frontmatter (YYYY-MM-DD-slug.md)
├── docs/              # Generated static output for GitHub Pages (HTML, tags, RSS, sitemap, CNAME)
├── CNAME              # Custom domain (blog.federicorossi.com.ar)
└── .github/
    └── dependabot.yml # Weekly GitHub Actions dependency updates
```

---

## Authoring & Publishing Workflow

1. Add a new Markdown post in `posts/YYYY-MM-DD-my-topic.md` with core frontmatter (`title`, `date`, `summary`) and optional fields (`tags`, `series`, `draft`).
2. Build static output offline from `infra-hub`:
   ```bash
   npm run blog:build -- federicorossi.com.ar
   # Or include draft posts for local review:
   npm run blog:build -- federicorossi.com.ar --include-drafts
   ```
3. Preview locally before pushing:
   ```bash
   npm run staging
   ```
4. Commit & push `posts/` + `docs/` to `main` to publish via GitHub Pages (`/docs`).
