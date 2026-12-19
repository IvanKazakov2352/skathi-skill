# Skathi offline · 0.14.0 · English · 2026-12-19

Replace the previous `skathi` folder rather than overlaying files. Install `skathi/SKILL.md` under `.claude/skills/` for one project or `~/.claude/skills/` globally. Other agents can read [SKILL.md](SKILL.md) directly. Do not copy the entire reference into a prompt.

## What is included

- 1873 documentation pages including 76 diagnostic pages. [Start here](INDEX.md) or go to [task recipes](WORKFLOWS.md), [implementation patterns](PATTERNS.md) or [upgrade checks](MIGRATION.md).
- [Changes](CHANGES.md) counts local reference files against the previous offline 0.13.0 package. A new page need not mean a new API. For behavior see the [official release](https://skathi.land/blog/skathi-0-14/).
- `lookup.json` stores path, title, section, status and snapshot delta. `manifest.json` stores page URLs and SHA-256 of local page bytes. Source: Skathi team, [index](https://skathi.land/llms.txt), [full export](https://skathi.land/llms-full.txt) plus individual diagnostic Markdown files, matched to the [site map](https://skathi.land/sitemap-0.xml). Site home, blog, media, SDK and dependencies are not mirrored. Links to the original site are provenance, not mandatory reading. Upstream documentation and examples belong to their authors.