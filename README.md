# design-references

A mirror of design + frontend resources scraped from [aura.build](https://www.aura.build) on 2026-05-13. Built as a reference library for AI-assisted design and frontend development.

**This is a read-only mirror. All content is the work of the aura.build community — see each file's metadata for source URL and credit.**

## What's in here

| Folder | Count | Size | What it is |
|---|---|---|---|
| `skills/` | 86 | 1.4 MB | Reusable design/code recipes in SKILL.md format. Each is a self-contained pattern with use-cases, HTML/CSS/JS, tuning knobs, and avoid-lists. Examples: `dither-background`, `three-js-animation`, `landing-page-high-conversion-web-design`. |
| `design-systems/` | 511 | 4.0 MB | Full visual languages in DESIGN.md format. Tokens (colors, typography, spacing), sections, components, voice — a complete style guide per file. Featured systems are tagged ★ in INDEX.md. |
| `design-systems-html-previews/` | 511 | 10 MB | Rendered HTML previews of each design system. Open in a browser to see what the system actually looks like. |
| `components/` | 2,827 | 46 MB | Standalone UI components. Each has `html/<slug>.html` (Tailwind-wrapped, openable in browser) + `meta/<slug>.json` (full metadata). 1,305 unique tags. |
| `shared-code-templates/` | 20,660 | 942 MB | The full curated `shared_code` library. Featured + categorized templates, with auto-generated previews filtered out. Each has `html/<slug>.html` + `meta/<slug>.json`. 9,633 unique tags. |

## How to use this remotely (recommended)

This repo is meant to be **searched and fetched on-demand**, not cloned wholesale.

### Search by title or tag
```bash
gh api -X GET "search/code" -f q="hero pricing repo:ashesh2621/design-references" --jq '.items[].path'
```

### Browse an index file directly
```bash
curl -s https://raw.githubusercontent.com/ashesh2621/design-references/main/components/INDEX.md | grep -i "pricing"
```

### Fetch a single HTML/meta file
```bash
curl -s https://raw.githubusercontent.com/ashesh2621/design-references/main/components/html/<slug>.html
curl -s https://raw.githubusercontent.com/ashesh2621/design-references/main/components/meta/<slug>.json | jq
```

### List directory contents via API
```bash
gh api repos/ashesh2621/design-references/contents/skills | jq -r '.[].name'
```

### Index files for fast scanning
Every folder has an `INDEX.md` (sortable markdown table) and where relevant a `TAGS.md` (tag frequency) and `CATEGORIES.md`. Hit those first to find what you need before fetching individual files.

## Source

| Resource | Original URL |
|---|---|
| Skills | https://www.aura.build/skills |
| Design systems | https://www.aura.build/design-systems |
| Components | https://www.aura.build/browse/components |
| Shared code templates | shared_code table (no single browse URL) |

Each file's metadata includes the original aura.build URL. Use that for attribution if you adapt content.

## Re-scraping

The scrape scripts that built this mirror are not included here. The data comes from aura.build's public Supabase API (anon key, RLS-gated). Schema/tables: `skills`, `design_systems`, `components`, `shared_code`.

## License / attribution

Content here is the work of individual contributors on aura.build. This mirror is for reference and study. If you adapt or re-publish any content, credit the original creator (see `credit_name` / `credit_url` / `source_url` fields in metadata JSON files).
