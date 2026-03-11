# CLAUDE.md — Hugo Story Theme

## Project Overview

**Hugo Story** is a modular, responsive one-page Hugo theme ported from [Story by HTML5 UP](https://html5up.net/story). It is designed for portfolio and showcase sites. Content is managed entirely through YAML data files rather than Markdown content pages.

- **Min Hugo Version**: 0.67.3 Extended (Extended is required for SCSS/Hugo Pipes support)
- **License**: Creative Commons Attribution 3.0
- **Original design**: HTML5 UP; Hugo port by caressofsteel

---

## Repository Structure

```
hugo-story/
├── theme.toml                  # Theme metadata and min Hugo version
├── README.md                   # User-facing installation & usage docs
├── assets/                     # Source assets processed by Hugo Pipes
│   ├── js/                     # JavaScript source files
│   │   ├── main.js             # Primary JS (scroll animations, lightbox, etc.)
│   │   ├── util.js             # Utility functions
│   │   ├── demo.js             # Demo-specific interactivity
│   │   ├── jquery.min.js
│   │   ├── jquery.scrollex.min.js
│   │   ├── jquery.scrolly.min.js
│   │   ├── browser.min.js
│   │   └── breakpoints.min.js
│   └── sass/                   # SCSS source files
│       ├── main.scss           # Root stylesheet (imports all others)
│       ├── noscript.scss       # Styles applied when JS is disabled
│       ├── libs/               # Variables, mixins, functions, breakpoints
│       │   ├── _vars.scss      # Color palette & size tokens
│       │   ├── _breakpoints.scss
│       │   ├── _mixins.scss
│       │   └── _functions.scss
│       ├── base/               # Reset, page, typography
│       ├── components/         # Section-level styles (banner, spotlight, gallery, items, etc.)
│       └── layout/             # Wrapper layout
├── layouts/                    # Hugo template files
│   ├── _default/
│   │   └── baseof.html         # Base HTML shell (html, head, body, scripts)
│   ├── index.html              # Homepage template — renders all sections via partials
│   └── partials/
│       ├── head.html           # Meta tags, SCSS compilation via Hugo Pipes, FontAwesome CSS
│       ├── scripts.html        # JS bundling (jQuery + plugins + main + demo → bundle.js)
│       ├── favicon.html        # Favicon and web manifest links
│       ├── banner.html         # Hero banner section
│       ├── spotlight.html      # Feature spotlight section (reusable)
│       ├── gallery.html        # Image gallery with lightbox
│       ├── picture.html        # Individual gallery image card
│       ├── items.html          # Feature icon grid
│       ├── item.html           # Individual feature icon card
│       ├── footer.html         # Social links and credits
│       ├── modifiers.html      # CSS modifier class helper
│       ├── elements.html       # Elements demo section
│       └── elements_reference.html  # Elements reference section
├── static/                     # Static assets (copied as-is to output)
│   ├── images/                 # Site images (banner, spotlight, gallery)
│   │   └── gallery/            # Gallery thumbnails and full-size images
│   ├── css/
│   │   └── fontawesome-all.min.css
│   ├── js/
│   │   └── fontawesome-all.min.js
│   └── webfonts/               # FontAwesome web fonts
└── exampleSite/                # Self-contained example site
    ├── config/
    │   ├── config.toml         # Root config (sets theme = "hugo-story")
    │   ├── _default/
    │   │   └── config.toml     # Shared base config (URLs, disableKinds, params)
    │   └── production/
    │       └── config.toml     # Production config (title, social links, FontAwesome assets)
    ├── data/                   # Content source (YAML files drive all page sections)
    │   ├── banner.yml
    │   ├── spotlight1.yml
    │   ├── spotlight2.yml
    │   ├── spotlight3.yml
    │   ├── gallery.yml
    │   └── items.yml
    ├── layouts/                # Site-level layout overrides (empty by default)
    ├── archetypes/             # Content archetypes
    └── static/                 # Site-level static asset overrides
```

---

## Content Architecture

This theme uses a **data-driven** approach. All visible content lives in YAML files under `exampleSite/data/` (or `data/` at the site root when deployed as a theme). There are no Markdown content pages.

### Section → Data File Mapping

| Page Section    | Data File         | Partial Called              |
|-----------------|-------------------|-----------------------------|
| Hero banner     | `data/banner.yml` | `{{ partial "banner" site.Data.banner }}` |
| Spotlight 1     | `data/spotlight1.yml` | `{{ partial "spotlight" site.Data.spotlight1 }}` |
| Spotlight 2     | `data/spotlight2.yml` | `{{ partial "spotlight" site.Data.spotlight2 }}` |
| Spotlight 3     | `data/spotlight3.yml` | `{{ partial "spotlight" site.Data.spotlight3 }}` |
| Gallery         | `data/gallery.yml` | `{{ partial "gallery" site.Data.gallery }}` |
| Feature grid    | `data/items.yml`  | `{{ partial "items" site.Data.items }}` |

### Data File Schema

**`banner.yml`**:
```yaml
style: "style1 orient-left content-align-left image-position-right fullscreen onload-image-fade-in onload-content-fade-right"
title: "Page Title"
subtitle: "Subtitle text"
content: "Body HTML content"
button:
  label: "Button Label"
  link: "#first"
image: "images/banner.jpg"
```

**`spotlight{N}.yml`** (same schema as banner, with `id` for anchor links):
```yaml
style: "style1 orient-right content-align-left image-position-center onscroll-image-fade-in"
id: "first"
title: "Spotlight Title"
content: "Section body content"
button:
  label: "Learn More"
  link: "#"
image: "images/spotlight01.jpg"
```

**`gallery.yml`**:
```yaml
images:
  - title: "Image Title"
    description: "Caption text"
    image: "images/gallery/fulls/01.jpg"
    thumbnail: "images/gallery/thumbs/01.jpg"
```

**`items.yml`**:
```yaml
items:
  - name: "Feature Name"
    content: "Feature description"
    icon: "fa-solid fa-gem"
```

### CSS Style Modifiers

Sections accept space-separated CSS class strings in their `style:` field. Available modifiers:

- **Orientation**: `orient-left`, `orient-right`
- **Content alignment**: `content-align-left`, `content-align-center`, `content-align-right`
- **Image position**: `image-position-left`, `image-position-center`, `image-position-right`
- **Style variants**: `style1` through `style7`
- **Size**: `fullscreen`, `onehalf`, `onethird`, `onequarter`
- **Onload transitions**: `onload-image-fade-in`, `onload-content-fade-right`, `onload-content-fade-left`, `onload-content-fade-up`, `onload-content-fade-down`
- **Onscroll transitions**: `onscroll-image-fade-in`, `onscroll-content-fade-right`, `onscroll-content-fade-left`, `onscroll-content-fade-up`, `onscroll-content-fade-down`

---

## Hugo Configuration

The example site uses Hugo's environment-based configuration split across `config/`:

### `config/_default/config.toml`
- `theme = "hugo-story"` — links to the theme
- `relativeURLs = "true"` — enables relative URLs for portability
- `disableKinds = ["taxonomy", "taxonomyTerm", "section"]` — this is a single-page site, no taxonomy/section pages
- `baseURL = "/"` — set to actual domain for production

### `config/production/config.toml`
- Sets `title`, `copyright`
- Defines `[Params.social]` with links for: `github`, `twitter`, `instagram`, `linkedin`, `telegram`, `email`
- Defines `[Params.asset]` with:
  - `fontawesome_css` — array of CSS paths to inject into `<head>`
  - `fontawesome_js` — array of JS paths (loaded via FontAwesome)
- Optional: uncomment `googleAnalytics = "G-XXXXXXXXXX"` for analytics

### Google Analytics
Configured via the standard Hugo `googleAnalytics` param in config. The base template (`baseof.html`) will automatically include the tracking script when set.

---

## Asset Pipeline

### SCSS (Hugo Pipes)

SCSS is compiled at build time via Hugo Pipes in `layouts/partials/head.html`:

- **Dev server** (`hugo server`): Outputs unminified CSS without source maps
- **Production** (`hugo`): Outputs minified CSS

The SCSS entry point is `assets/sass/main.scss`, which imports:
1. Libraries: `_vars.scss`, `_functions.scss`, `_mixins.scss`, `_vendor.scss`, `_breakpoints.scss`, `_html-grid.scss`
2. External: FontAwesome CSS, Google Fonts (Source Sans Pro 300/400)
3. Base: reset, page, typography
4. Components: row, box, button, form, icon, image, list, actions, icons, section, table, banner, spotlight, gallery, wrapper, items, index
5. Layout: wrapper

**Breakpoints** (defined in `main.scss`):

| Name      | Range             |
|-----------|-------------------|
| `xlarge`  | 1281px – 1680px   |
| `large`   | 981px – 1280px    |
| `medium`  | 737px – 980px     |
| `small`   | 481px – 736px     |
| `xsmall`  | 361px – 480px     |
| `xxsmall` | up to 360px       |

### JavaScript (Hugo Pipes)

All JS is concatenated and minified via Hugo Pipes in `layouts/partials/scripts.html` into a single `js/bundle.js`:

```
jquery.min.js + jquery.scrollex.min.js + jquery.scrolly.min.js +
browser.min.js + breakpoints.min.js + util.js + main.js + demo.js
→ js/bundle.js (minified)
```

FontAwesome JS is loaded separately via `[Params.asset.fontawesome_js]` in config.

---

## Development Workflow

### Prerequisites

- Hugo **Extended** v0.67.3 or later (Extended is required for SCSS compilation)

### Running Locally

```bash
# From the exampleSite directory
cd exampleSite
hugo server

# Or from repo root with themesDir override
hugo server --themesDir=.. --theme=hugo-story
```

The dev server runs at `http://localhost:1313` with live reload.

### Production Build

```bash
cd exampleSite
hugo
# Output goes to exampleSite/public/
```

### Using the Theme in a New Site

1. Copy `exampleSite/` contents to your project root
2. Place the theme in `themes/hugo-story/` (e.g., via `git submodule`)
3. Edit `data/*.yml` files to update content
4. Edit `config/production/config.toml` to set your site title and social links
5. Replace images in `static/images/`
6. Run `hugo server` to preview

---

## Customization Guidelines

### Changing Content

Edit YAML files in `data/`. No template changes needed for text, images, or button links.

### Adding a New Spotlight Section

1. Create `data/spotlight4.yml` following the same schema as `spotlight1.yml`
2. Add to `layouts/index.html`:
   ```html
   {{ partial "spotlight" site.Data.spotlight4 }}
   ```

### Overriding Theme Files

Hugo's file precedence means files in your site root override theme files. To customize a partial:
1. Copy `themes/hugo-story/layouts/partials/footer.html` to `layouts/partials/footer.html`
2. Edit the copy — the site-level file takes precedence

### Styling

- Edit `assets/sass/libs/_vars.scss` to change the color palette
- Component styles are in `assets/sass/components/`
- Do not edit files in `static/css/` (those are pre-built FontAwesome files)

### Icons

FontAwesome 5 icons are used throughout. Use FontAwesome class strings in `items.yml` (e.g., `"fa-solid fa-gem"`). The CSS and JS for FontAwesome are loaded from `static/css/` and `static/js/` respectively, configured via `[Params.asset]` in production config.

---

## Key Conventions

- **No Markdown content files** — all content is in `data/*.yml`
- **Partials receive data directly** — e.g., `{{ partial "spotlight" site.Data.spotlight1 }}` passes the YAML map as context
- **Hugo Extended is required** — SCSS compilation fails without the Extended binary
- **Single-page architecture** — `disableKinds` disables all non-homepage page types
- **Environment config split** — dev vs. production differences live in `config/_default/` vs. `config/production/`
- **Static FontAwesome** — FontAwesome is bundled as static files (not via CDN) for offline use

---

## File Reference

| Task | File(s) to Edit |
|------|-----------------|
| Change site title, social links | `exampleSite/config/production/config.toml` |
| Change hero banner content | `exampleSite/data/banner.yml` |
| Change spotlight sections | `exampleSite/data/spotlight{1,2,3}.yml` |
| Change gallery images | `exampleSite/data/gallery.yml` |
| Change feature icons/grid | `exampleSite/data/items.yml` |
| Change footer | `layouts/partials/footer.html` |
| Change color palette | `assets/sass/libs/_vars.scss` |
| Add/remove page sections | `layouts/index.html` |
| Add custom CSS | `assets/sass/main.scss` (add imports) |
| Add custom JS | `assets/js/` (add to concat list in `partials/scripts.html`) |
| Replace images | `static/images/` |
