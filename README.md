# Family Projects

The master landing page linking out to all of Dan's family web apps (Michelle, Lillian, Nolan, Dan, shared Web Apps, and Seasonal sections).

## How it's built

- `index.html` — a single static page of linked cards, one per project, grouped into sections
- No backend; just static HTML, CSS and a couple of Google Fonts
- Hosted on GitHub Pages at `https://danspengeman-creator.github.io/masterlinks/`, also reachable via `spengeman.com/links` through a Cloudflare redirect

## Making changes

Add, remove, or move a project card by editing the relevant section in `index.html` and pushing to `main`.

## Search

The search bar at the top filters cards as you type. Each card is indexed by its name, description, tags, URL, the section it sits in (who it's for, with words like mom, dad, daughter, son, kids) and a hidden `data-keywords` attribute of synonyms and related terms. When adding a card, give it a `data-keywords="..."` list of words someone might search for (for example Pong has game, arcade, paddle, play). Sections with no matches hide, Archived opens when it has a match, Enter opens the first result, `/` focuses the box and Esc clears it. `?q=word` in the URL pre-fills a search.

## Kid links stay in sync

The [kidlinks](https://github.com/danspengeman-creator/kidlinks) page mirrors the kid cards from this page. Whenever a card in the Lillian or Nolan section (or a kid's card in Seasonal) is added, removed, moved or changed here, make the identical change in kidlinks: same links, same order.
