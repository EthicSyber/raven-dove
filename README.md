# The Raven and the Dove

The author website for **The Raven and the Dove** poetry series by Christopher Aaron Moore.

**Live site:** https://ethicsyber.github.io/raven-dove/

## The books

| | Book | Buy |
|---|---|---|
| <img src="images/raven-and-dove-1.jpg" width="90" alt="Cover of The Raven and the Dove"> | **The Raven and the Dove**<br>Poems that range from the haunting and the wrathful to the gracious hope of God, with each one a look at humanity and the modern world as if it were an artist's painting. | [Amazon](https://a.co/d/08yAKG07) |
| <img src="images/raven-and-dove-2.jpg" width="90" alt="Cover of The Raven and the Dove 2"> | **The Raven and the Dove 2**<br>A second collection exploring hope, judgment and politicized emotion in our contemporary world. | [Amazon](https://a.co/d/0bHW8kjv) |

## About this site

This is a single static page: plain HTML and CSS, with no build step. A small inline script draws the drifting-feather backdrop. It is hosted free on GitHub Pages.

```
index.html      the whole site (markup and inline styles)
images/         book covers
CLAUDE.md       working rules for Claude and other contributors
ROADMAP.md      what's done and what's next
REFERENCE.md    book facts, links, copy and design tokens
```

## Run it locally

```
git clone https://github.com/EthicSyber/raven-dove.git
cd raven-dove
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish

Pushing to `main` updates the live site. GitHub Pages is set to deploy from the `main` branch, root folder, under Settings → Pages.

## Copyright

© 2026 Christopher Aaron Moore. All rights reserved. The poems, book text and cover art may not be reused without permission.
