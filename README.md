# blog

The musings of an Orthodox Christian reader and software engineer.

## Authoring

- **New posts/pages**: add Markdown files under `content/posts/YYYY/MM/DD/slug/index.md` or `content/pages/slug.md` (or scaffold with `blogcli`). The archetypes in `archetypes/` (`posts.md`, `pages.md`, and a `default.md` fallback) reflect the TOML front matter fields used across existing content — title-cased title, slug, date/lastmod, `draft = true`, and empty `summary` (plus `t` for posts) placeholders.
- **Preview**: `npm run dev` (`astro dev --port 8787`) for a live-reloading preview in the browser (includes drafts with `[draft]` badges pinned to the top of lists). For in-terminal rendering, use an editor plugin like [render-markdown.nvim](https://github.com/MeanderingProgrammer/render-markdown.nvim)'s `:RenderMarkdown`.
- **Build & check**: `npm run check` runs `astro check`; `npm run build` builds the static site to `dist/` and generates the Pagefind search index.
- **Scaffolding, footnotes, front matter, and linting**: see [`blogcli`](https://github.com/RdrSeraphim/blogcli), a separate tool — its README has usage.

Front matter across the site is **TOML (`+++`)** (supported directly by `srplife-theme`). (The bulk of the content originally arrived as YAML from a Ghost migration; `blogcli frontmatter` converted it.)

## Content linting

Front matter linting (via `blogcli lint`) runs in CI (`.github/workflows/lint-content.yml`) and is available as an opt-in pre-commit hook:

```sh
git config core.hooksPath .githooks
```

See [`RdrSeraphim/kickstart.nvim`](https://github.com/rdrseraphim/kickstart.nvim) for Neovim keymaps wired to `blogcli`'s commands.
