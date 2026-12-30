# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is Josh Garlitos’s personal portfolio website. The homepage includes his current role, previous experience, and links to his project notes. The site is a single-page static HTML website with no build process or dependencies.

## Architecture

**Single File Structure**: The homepage is contained in `index.html` with inline CSS styling. There are no external stylesheets, JavaScript files, or build dependencies. Each note under `notes/` is a standalone HTML file with its own inline styles.

**Assets Directory**: The `images/` directory exists for assets but is not currently used by the homepage.

**Design Philosophy**: Clean, minimal, text-first design. White background, generous whitespace, system fonts, and a single blue accent color for links. No cards, banners, or profile photos on the homepage.

**Responsive Design**: Mobile-first approach with a single breakpoint at 768px that bumps body padding and h1 size.

## Development

Since this is a static HTML site with no build tools:

- **Preview changes**: Open `index.html` directly in a browser
- **Run tests**: `npm test` runs HTML validation, accessibility checks, and notes validation
- **Test individual suites**: `npm run test:html`, `npm run test:a11y`, `npm run test:notes`

## Content Structure

The homepage (`index.html`) follows this section order:
1. Header — Name (h1), title/subtitle, and contact links (Email, LinkedIn, Notes)
2. About — Two short professional summary paragraphs
3. Recent Notes — Latest note(s) surfaced inline, with a "View all notes →" link to `/notes/`
4. Experience — Current Biorce role, Amazon role timeline (with vertical dotted timeline UI), followed by prior roles as flat entries

There is no footer on the homepage.

## Styling Conventions

- **Font System**: Uses system fonts via `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif`
- **Color Palette**:
  - Primary text: `#1a1a1a`
  - Secondary text: `#666`
  - Accent blue (links/hover): `#0066cc`
  - Borders/separators: `#e5e5e5` (notes pages), `#d0d0d0` (timeline rail)
  - Background: `#ffffff`
  - Tag background: `#f5f5f5`
- **Layout**:
  - Centered container, `max-width: 48rem`
  - Body padding: `2rem 1.5rem` (mobile), `4rem 1.5rem` (≥768px)
  - Section spacing: `4rem` bottom margin between sections
- **Timeline (Experience → Amazon)**:
  - `.positions-timeline` uses a 1px vertical rail with circular dots on each `.position-item`
- **Tags (Recent Notes)**: Pill-shaped, `#f5f5f5` background, `12px` border-radius, used inline under note descriptions
- **Interactive Elements**: Links transition `color` on hover (0.2s); accent blue (`#0066cc`) on hover

## Notes Section

The site includes a **Notes** section (`/notes/`) - a collection of living topic pages organized by tags.

### Notes Structure

```
notes/
├── index.html                              (notes listing page)
├── product-management-ai-hardware.html     (individual note)
└── [future-note].html                      (new notes added over time)
```

### Adding a New Note

1. Create a new HTML file in `notes/` using an existing note as a template
2. Required meta tags for each note:
   - `<title>` - Note title followed by "- Josh Garlitos"
   - `<meta name="description">` - Brief description for SEO
   - `<meta name="keywords">` - Comma-separated tags
   - `<link rel="canonical">` - Full URL to the note
3. Update `notes/index.html` to include the new note card with:
   - Title and link
   - Last updated date
   - Description
   - Tags
4. Add the note's canonical URL to `sitemap.xml` with today's date as `<lastmod>`, and bump the `<lastmod>` on `https://www.garlitos.com/notes/` since the index changed
5. Run `npm test` to validate all notes

### Note Page Template Structure

- Breadcrumb: Home → Notes → Note Title
- Title (h1)
- Tags displayed as visual labels
- Last updated date (subtle)
- Content sections (h2, h3, paragraphs, lists)
- Related notes section (optional)
- Footer with links back to home and notes index

### Validation

The `test-notes.js` script checks:
- All HTML files in `notes/` are listed in the index
- No broken internal links between notes
- All note pages have required meta tags (title, description, canonical)

## Discoverability

- `sitemap.xml` at the repo root lists every public canonical URL with a `<lastmod>` date. Update it whenever a page is added, removed, or meaningfully changed.
- `robots.txt` at the repo root allows all crawlers and points to `https://www.garlitos.com/sitemap.xml`.
- Every page should declare its canonical URL via `<link rel="canonical" href="...">` in `<head>`, matching the URL listed in `sitemap.xml`.
