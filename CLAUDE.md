# CLAUDE.md

079club.in: a local's guide to Ahmedabad, as an auto ride you scroll through. It is one static page. All markup, CSS, data and JS are in `index.html`. There are no dependencies, build step or tests; the only outside resource is Google Fonts.

## Check after a change

- a phone width (about 375px), a desktop width, and a short screen (under 560px high, which has its own CSS)
- light and dark mode
- the browser console, for errors
- driving to the changed stop, its map links, and finding it through search and the List

## Keep

- The lippan kaam look: white clay relief and coloured mirrors.
- English text only. Notes are a few words, not sentences of praise.
- No personal details in the page or repo, beyond the existing "by tirth.today" credits (end card and README).
- The veg sign shows only on Lollo Rosso's Vijay Cross Roads link (`v:1`).
- Ahmedabad Cartel is always the last stop.
- One file, no framework, no build step.
- Don't invent facts about places (area, year, hours, closing days). Ask if unsure.

## Stops

`STOPS` is in driving order. An entry is one of:

- **Area sign:** `{z:'Bodakdev'}`, with `km` for trips. Stops after it belong to that area, and search uses the area name.
- **Food place:** `t` (shop front, a key of `FRONT`) + `f` (food drawing, a key of `FOOD`) + `c` (glass colour: `a` amber, `g` green, `b` blue).
- **Landmark:** `m` (a key of `MARK`) in place of `t`, `f` and `c`. Without `n` it is scenery only, not a stop.
- **Title and end cards:** `start:1` and `start:2`.

| Field | Meaning |
|---|---|
| `n`, `note` | name, short note |
| `k` | group: See, Gujarati, Breakfast, Meals, Cafés, Events, Trips, Transport, Group |
| `q` | Google Maps search text |
| `o` | branches; each becomes a map link searching `q` + branch + "Ahmedabad" |
| `old:1` | iconic places and every Hindu temple: shows a ★, and search finds it under “iconic” |
| `stay:1` | a trip that needs a night; other Trips show as “Day trip”. The page adds this and the `km` to the note |
| `out:1` | outside the city: the map search ends in "Gujarat" instead |
| `l` | `[label, url]` links shown in place of map links. These stops don't count as places, and have no “Been here” |
| `aka` | other spellings, for search only |
| `w` | width; default 320, or 160 for area signs |
| `soon`, `join` | Cartel only; setting `join` to the form link turns on "Ask to join" and the ribbon |

Gotchas:

- Group names are hard-coded in two lists: the List (`$('all').innerHTML`) and the title card buttons (in `see`). A stop with an unlisted `k` won't appear in the List.
- An unknown `t`, `f` or `m` key throws and breaks the whole page.
- Use a curly apostrophe (’) in `n` and `note`. In `q`, use a straight one inside double quotes.
- `llms.txt` lists every place in plain text for AI tools. Update it whenever `STOPS` changes.
- `KW` adds search words by `f` or `m` key. Add an entry when adding a new drawing.
- Emoji beside names come from `EM` (by `f` or `m` key), with per-name overrides in `ONE`.

## Drawings

Everything is SVG drawn by the `Pen` class: clay lines (`l`, `s`, `r`, `o`, `arch`, `leaf`) and mirrors (`mi`, `row`). Reuse it for new `FOOD`, `FRONT` and `MARK` drawings so they match, and draw mirrors with it so they catch the light. The scene is 646 units high and scales to fit the screen.

Colours that differ by theme use `light-dark()` variables in `:root`. The site opens in light for everyone, whatever the device setting. The button (`#th`) sets `data-theme`, saved in `localStorage` as `theme`.

The stamp card (“Been here”, `#been`) saves visited place names in `localStorage` as `been`, and `#wall` draws one mirror per place. Renaming a stop's `n` loses its stamp, so avoid it.

Near me (`#near`) sorts stops by distance to the nearest branch, using `AT` (rough centre of each area name used in `o`). Add new area names to `AT`. The location is never sent or saved, and needs HTTPS.

Music (`#mu`) is an original tune made in the page with Web Audio, so there is no file or licence. It stays off until tapped.

Motion must respect `prefers-reduced-motion` (`still` in the JS).

## Safety

- The `Content-Security-Policy` tag in the head blocks outside scripts, network requests, forms and frames. A new outside font, image or script needs its host added there, or the browser blocks it.
- Never put user input or URL text into `innerHTML`; use `textContent`. `innerHTML` is only for data written in this file.
- Links that open a new tab need `rel="noopener"`.
- Never commit keys, tokens or phone numbers. The repo is public.

## Pending

- Ahmedabad Cartel: add the form link in `join:''`.
