# blog.federicorossi.com.ar (`KmoM88/blog-federicorossi`)

Personal engineering blog for **Federico Rossi** covering ROS 2 infrastructure, DevOps, Linux systems, electronics/signaling, and homelab architecture.

- **Live:** [https://blog.federicorossi.com.ar](https://blog.federicorossi.com.ar)
- **Parent Landing:** [https://federicorossi.com.ar](https://federicorossi.com.ar)
- **Theme:** `evangelion` (NERV / MAGI tactical aesthetic)
- **Generator:** Built offline via the shared Jinja2 static blog engine in **`KmoM88/infra-hub`** (`tools/blog-generator/`).

---

## Repository Structure

```text
blog-federicorossi/
├── blog.yaml               # Site configuration (metadata, theme, nav links, feature flags)
├── posts/                  # Markdown articles with YAML frontmatter (YYYY-MM-DD-slug.md)
├── assets/                 # Local SVG diagrams & open-licensed images
├── docs/                   # Generated static output for GitHub Pages (HTML, tags, RSS, sitemap, llms.txt, CNAME)
└── .github/
    ├── dependabot.yml      # Weekly GitHub Actions dependency updates (assigned to KmoM88)
    └── workflows/ci.yml    # PR sanity checks (static artifacts, SEO/GEO files & frontmatter)
```

---

## Authoring & Publishing Workflow (from `infra-hub` root)

```bash
# Visual local Blog Studio GUI (editor, live preview, Run with agy, Verify, Publish & Open PR):
npm run blog:studio

# Or via CLI:
npm run blog:draft -- federicorossi --topic "My Topic" --mode research --tags linux,devops
npm run blog:verify -- modules/domains/federicorossi.com.ar/blog/posts/<file>.md
npm run blog:publish -- modules/domains/federicorossi.com.ar/blog/posts/<file>.md
npm run blog:build -- federicorossi.com.ar
npm run staging             # Local preview on http://127.0.0.1:8080
```

Merge the generated PR into `main` to publish automatically via GitHub Pages (`/docs`).
