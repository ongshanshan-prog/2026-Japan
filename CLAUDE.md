# Kansai Winter Trip site

A one-page trip planner for a family Kansai trip, 12–25 Dec 2026. The live site is
https://ongshanshan-prog.github.io/2026-Japan/ and GitHub Pages serves `index.html`
from this repo.

The owner edits from a phone while travelling, so keep replies short and plain:
say what changed, in the owner's words (day, time, place), not in code terms.

## Rules

- **The site is public. Never add booking numbers, confirmation codes, passport
  details, phone numbers of people, or payment details.** If the owner asks for one,
  say why it's left out and suggest keeping it in their own notes instead.
- Edit only `index.html` (plus this file if the structure changes). There is no
  build step here: what is committed is what is published.
- Change only what was asked. Don't restyle the page or reorder days unasked.
- If times or opening hours come from general knowledge rather than a source,
  say so in the reply.
- Get the change onto the branch GitHub Pages publishes from (usually `main`).
  If you open a pull request instead, tell the owner they must tap **Merge** for
  the site to update.

## Where things are in index.html

All content is in JavaScript data near the top of the `<script>`:

- `DAYS`: one object per day, in date order. `id` is `d12`…`d25` (= the date
  in December), plus `num`, `dow` (Sat, Sun…), `city`, `c` (colour, e.g.
  `--kobe`, `--osaka`), `title`, `stay`, `stops`, optional `notes`.
  - `stay: ["Name shown", "map search text"]`
  - `notes: ["…", "…"]` appear under the day's stops.
  - Each stop in `stops`:
    - `t`: time, e.g. `"4:30pm"`, `"~11:15am"`, `"Evening"`
    - `n`: name (the bold line)
    - `d`: details (optional)
    - `q`: Google Maps search text, which makes the name a map link (optional)
    - `ql`: short label for that map link (optional)
    - `more`: extra map links, `[["label","map search"], …]` (optional)
    - `tag`: `"booked"`, `"book"` (book ahead), `"check"` or `"optional"`
    - `tr: 1`: marks a travel/transport row
- `PREP`: the "Bookings and checks" page. Groups `{g:"Book", items:[…]}` and
  `{g:"Check a few days before", items:[…]}`; each item is `["what", "when / detail"]`.
  When a stop gets `tag:"book"` or `tag:"check"`, add a matching `PREP` item; when
  it's done or dropped, remove it.
- `FUN`: one fun fact per day id. `ALBUMS`: photo-folder link per day.
- `JP`: Japanese names for `city` values. A new city needs an entry here.

## After editing

- Make sure the JavaScript still parses: matching quotes, brackets, and commas
  between stops. A single typo blanks the whole page.
- Keep times in order within a day, and adjust later stops if a change pushes
  them back.

## Note for the owner's Mac copy

The original source is `kansai-trip.html` on the owner's Mac, which builds this
file. Changes made here during the trip will be copied back after the trip.
