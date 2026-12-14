# Skathi offline skill · 0.12.0

English snapshot · 14 December 2026. [Changes](CHANGES.md) · [Instructions](SKILL.md) · [Index](INDEX.md) · [Complete catalog](CATALOG.md)

## Install or replace

Back up local edits. Replace the old `skathi` directory, rather than nesting a new copy inside it. Extract this archive into `.claude/skills/` in your project. The entry point is `.claude/skills/skathi/SKILL.md`. For a user-wide installation use `~/.claude/skills/`. Keep all neighboring files together. Open a new agent session and ask: “Using the local Skathi skill only, explain when a Worker helps and give the path to the guide.” Expect `references/guides/workers.md`.

## Scope and provenance

The reference is offline; the SDK, package cache and platform toolchains are not included. Installing dependencies, downloading a host for the first time and external services can require a network connection. No updater or executable is bundled.

Skathi documentation from https://skathi.land/ (Argon Inc. LLC). The snapshot covers 1,798 non-blog documentation routes in the published sitemap, excluding the home page. It includes 84 primary pages from the official llms.txt index, 1,726 articles in total from llms-full.txt, and 72 additional diagnostic pages from the individual Markdown exports. Source URLs are attribution, not required lookups. External links, literal code examples and language-specific keyboard or encoding samples are retained. The SHA-256 values in `manifest.json` cover the local article bytes after link conversion.
