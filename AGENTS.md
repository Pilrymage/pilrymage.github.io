# AGENTS.md — Working with this repository

This is a personal static-site blog built with [Hugo](https://gohugo.io/). The canonical source of content is **Org mode** files in `content-org/`; they are exported to `content/` via `ox-hugo` before Hugo builds the site.

## Project type and stack

- **Generator:** Hugo (Go-based static site generator), using the **extended** build in CI.
- **Theme:** Custom theme `sublime` located at `themes/sublime/`.
- **Content authoring:** Emacs Org mode, exported by `ox-hugo` to Markdown/TOML front matter in `content/`.
- **Styling:** Plain CSS in `themes/sublime/assets/css/main.css` (no Sass in the repo; CI installs Dart Sass because the extended Hugo workflow expects it).
- **Search:** Client-side search built from scratch in vanilla JS (`assets/js/search.js`) backed by a JSON index (`layouts/index.json`).
- **Math:** MathJax 3 loaded from CDN; passthrough delimiters configured in `hugo.toml`.
- **Deployment:** GitHub Pages via `.github/workflows/hugo.yaml`.

## Essential commands

| Command | Purpose |
|---------|---------|
| `hugo server` | Local development server with Fast Render Mode (default http://localhost:1313). |
| `hugo server --bind 127.0.0.1 --port 1313` | Explicit bind/port if the default is already in use. |
| `hugo --gc --minify` | Production build; outputs to `public/`. |
| `hugo --gc --minify --baseURL "https://pilrymage.github.io/"` | Match the production base URL locally. |
| `hugo new content posts/my-post.md` | Create a new Markdown post from `archetypes/default.md`. |

There is **no test suite, no lint command, and no package.json**. Validation is manual: build succeeds and the dev server renders the expected pages.

## Content workflow (source of truth is `content-org/`)

The author writes posts in Emacs Org mode files under `content-org/` and exports them to `content/` using `ox-hugo`.

- Main content file: `content-org/all-post.org`.
- Section-specific files: `content-org/game.org`, `content-org/film.org`, `content-org/music.org`, `content-org/drama.org`.
- `script.el` at the repo root is **legacy** — it configured the old `org-publish` workflow and is not used by the Hugo site.

### How `ox-hugo` maps content

- `#+hugo_base_dir: ../` in each Org file points `ox-hugo` at the repo root.
- `#+hugo_section: reviews/game` sets the target Hugo section.
- `:PROPERTIES:` drawers set `EXPORT_FILE_NAME` and `EXPORT_HUGO_SECTION` per subtree.
- Front-matter extras are injected via TOML source blocks:

  ```org
  #+begin_src toml :front_matter_extra t
    kicker = "subtitle / blurb"
    hero = "/ox-hugo/image.png"
  #+end_src
  ```

- Images attached to Org posts are exported to `static/ox-hugo/` and referenced from front matter as `/ox-hugo/<filename>`.

### Consequence for agents

**Do not edit `content/**/*.md` directly** unless you are making a one-off fix that the author will later backport to Org. Any durable content change should be made in `content-org/*.org` and exported with `ox-hugo`. If you only edit `content/`, the next Org export will overwrite your work.

## Site configuration

- `hugo.toml` (repo root) is the active site config.
- `themes/sublime/hugo.toml` is theme metadata/defaults and a separate, smaller menu definition; the root config overrides it.

Key settings from `hugo.toml`:

- `baseURL = 'https://pilrymage.github.io'` — production base URL.
- `theme = 'sublime'` — local theme path.
- `hasCJKLanguage = true` — enables CJK-aware word counting and summarization.
- `[markup.goldmark.renderer] unsafe = true` — allows raw HTML in Markdown.
- `[markup.goldmark.extensions.passthrough]` — enables `\( \)`, `\[ \]`, `$$ $$` passthrough for MathJax.
- `[markup.highlight]` — code fences, line numbers, table-based line numbers.
- `outputs.home = ["HTML", "RSS", "JSON"]` — generates `index.json` for search.
- Custom taxonomies: `genre = "genres"`, `recommendation = "recommendations"`.

## Theme architecture

Theme files live under `themes/sublime/`.

### Layouts

- `layouts/_default/baseof.html` — the active base template for all pages. It defines the two-sidebar layout (primary navigation sidebar + context sidebar), loads CSS/JS, SEO, MathJax, and highlight.js.
- `layouts/baseof.html` — older, simpler base template. It is **shadowed** by `layouts/_default/baseof.html` because Hugo resolves `_default/baseof.html` before `baseof.html`. Do not assume the root `baseof.html` is used.
- `layouts/_default/single.html` — default single-page layout (posts, reviews, standalone pages).
- `layouts/page.html` — standalone pages (`about.md`, `search.md`, etc.). Similar to `single.html` but without prev/next navigation.
- `layouts/home.html` — homepage feed mixing `posts` and `reviews` sections, paginated.
- `layouts/section.html` — generic section list (e.g., taxonomy lists not otherwise customized).
- `layouts/posts/list.html` — archive page for `/posts`, grouped by tags and year.
- `layouts/search.html` — search page template; relies on `layout = "search"` in front matter.
- `layouts/taxonomy.html` and `layouts/term.html` — minimal taxonomy/term listings.
- `layouts/index.json` — search index output.

### Partials

- `_partials/article-header.html` — hero image, date, lastmod, category, word count.
- `_partials/header.html` — primary sidebar brand + navigation.
- `_partials/sidebar-context.html` — table of contents panel.
- `_partials/footer.html` — site footer.
- `_partials/head/css.html` and `_partials/head/js.html` — asset pipeline (fingerprint in production).
- `_partials/seo/meta.html` — OpenGraph, Twitter card, JSON-LD.
- `_partials/analytics.html` — gtag/Plausible/GoatCounter/Umami dispatcher.
- `_partials/terms.html` — taxonomy term list.
- `_partials/wordcount.html` — CJK-aware word count helper.
- `_partials/menu.html` — generic menu walker (not currently used by header).

### Assets

- `assets/css/main.css` — single plain-CSS file loaded via Hugo Pipes.
- `assets/js/main.js` — sidebar toggles, TOC active state, collapsible TOC, code-block enhancements (copy button, language badge, collapse >5 lines, line highlight on hash change), and highlight.js integration.
- `assets/js/search.js` — search page logic: loads `index.json`, debounces input, performs substring search, renders snippets.

## Content front-matter conventions

Common fields observed in posts:

- `title`
- `date`
- `draft = true/false`
- `kicker` — short blurb used on home cards and article header.
- `summary` / `description` — fallback for SEO and card summaries.
- `hero` — hero image path. Accepted forms:
  - string: `/ox-hugo/image.png`
  - map: `{ image = "...", src = "...", url = "..." }`
  - fallbacks: `heroImage`, `featured_image`, `image`
- `cover` / `cover.hero` — additional hero image source checked by `article-header.html`.
- `tags`
- `categories`
- `genres` (custom taxonomy)
- `recommended = true/false` (custom taxonomy)
- `media_type`, `creator`, `creator_label`, `release_date`, `score` — review-specific fields used in review archetypes.

The home page uses a badge map keyed by section (`posts` → "想法", `reviews` → "评论"). Adding new top-level sections to the home feed requires updating the `$badgeMap` in `layouts/home.html`.

## Search

- Search is **enabled** via `params.features.search = true`.
- Search config under `params.search` controls `indexURL`, `minLength`, `debounce`, `maxResults`.
- `params.fuseOpts` exists in config but is **not consumed by the theme**. The current search implementation in `assets/js/search.js` does a simple case-insensitive substring match across title/summary/content/tags. Do not change `fuseOpts` expecting different ranking behavior unless you also refactor `search.js` to use Fuse.js.

## Gotchas and non-obvious patterns

1. **Only `_default/baseof.html` remains.** The simpler `themes/sublime/layouts/baseof.html` was removed; it previously referenced a non-existent `head.html` partial and caused build errors. The homepage uses a dedicated single-column layout path inside `_default/baseof.html`, while other pages keep the two-sidebar layout.
2. **`content-org/` is the source of truth.** Editing generated Markdown in `content/` is safe only for temporary fixes.
3. **`script.el` is legacy.** Do not use it or treat it as current build logic.
4. **Drafts are committed but not published.** Posts with `draft = true` are generated in development but excluded from production by default. Verify drafts with `hugo server` and `hugo --buildDrafts` if needed.
5. **Production base URL mismatch.** Local dev uses `http://localhost:1313`; production is `https://pilrymage.github.io`. Some absolute links may behave differently; use Hugo's `relURL`/`absURL` helpers and `.RelPermalink` where possible.
6. **Math passthrough delimiters.** Must match both `hugo.toml` and the MathJax config in `layouts/partials/math.html`: inline `\( … \)`, display `\[ … \]` or `$$ … $$`.
7. **Code highlighting is done twice.** Hugo/Chroma renders line-numbered code, and `main.js` may also call `window.hljs.highlightElement` if `window.hljs` is present. The theme adds copy/language/collapse UI on top.
8. **Line highlight behavior.** Long code blocks (>5 lines) are collapsed by default; a URL hash pointing to a Chroma line anchor (`#ln-12`) auto-expands the block and scrolls the line into view.
9. **No dependency management for JS/CSS.** The theme loads MathJax, highlight.js, and LXGW WenKai/Noto Serif SC fonts from CDNs; there is no local vendoring or lockfile.
10. **CI pins specific versions.** See `.github/workflows/hugo.yaml` for the canonical Hugo, Go, Node, and Dart Sass versions used in production.
11. **`index.html` at repo root** contains only placeholder text ("愿此行，终抵群星") and is not part of the Hugo build output; Hugo writes to `public/index.html`.
12. **`.gitignore`** ignores `public/` and `*ltximg*` (Org LaTeX preview image artifacts).

## Deployment

- GitHub Actions workflow: `.github/workflows/hugo.yaml`.
- Triggered on pushes to `master` and via `workflow_dispatch`.
- Builds with `hugo --gc --minify --baseURL "<pages-base-url>/"` and deploys the `public/` directory to GitHub Pages using `actions/deploy-pages@v4`.
- The workflow uses `submodules: recursive`, although the repo currently consumes the theme as a local directory, not a submodule.

## Local development checklist

1. Ensure Hugo (extended) is installed; CI currently uses `0.148.2`, local version observed was `0.151.0`.
2. Run `hugo server` and open http://localhost:1313.
3. If editing content, open the relevant `content-org/*.org` file, make changes, and export with `ox-hugo` (Emacs command `org-hugo-export-wim-to-md` or equivalent).
4. Verify the changed page renders and `hugo --gc --minify` completes without errors.
5. Commit both the updated `content-org/` source and the regenerated `content/` and `static/ox-hugo/` assets.
