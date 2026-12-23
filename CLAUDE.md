# CLAUDE.md

Guidance for Claude (and any other contributor) working in this repository.

## What this is

The author website for **The Raven and the Dove** poetry series by Christopher Aaron Moore. It's a single static page hosted on GitHub Pages at https://ethicsyber.github.io/raven-dove/.

## Structure

- `index.html` holds the whole site: markup plus an inline `<style>` block. There's no build step or framework. The only JavaScript is a small inline script at the end of the page that draws the drifting-feather backdrop on a `<canvas>`. It stops when the visitor's system asks for reduced motion.
- `images/` holds the book covers (`raven-and-dove-1.jpg`, `raven-and-dove-2.jpg`), web-sized at 800×1200.
- `ROADMAP.md` lists what's done and what's next.
- `REFERENCE.md` holds the book facts, links, copy and design tokens. Use it as the source of truth for any text on the site.

## Rules

- **Keep paths relative** (`images/...`, `#section`). The site is served from the `/raven-dove/` subpath, so a leading `/` breaks it. The only absolute URL is the `og:image` meta tag.
- **Stay static.** Keep it as plain HTML and CSS unless a roadmap item needs more.
- **Match the covers.** Use only black, white and greys. Headings are set in Cinzel, body text in Cormorant Garamond (Google Fonts). Colors live as CSS variables in `:root`.
- **Never invent facts** about the author or the books. Use `REFERENCE.md`, or leave a visible `[Placeholder: ...]` and ask.
- **This repo is public.** Keep private contact details, personal information and secrets out of it.
- Images need meaningful `alt` text. Check the page at phone width (about 390px) and desktop width before you commit.

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server` in the repo and visit http://localhost:8000.

## Deploy

Pushing to `main` publishes the site. GitHub Pages is set to deploy from the `main` branch, root folder, and changes go live within a minute or two.
