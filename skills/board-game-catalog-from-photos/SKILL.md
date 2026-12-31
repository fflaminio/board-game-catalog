---
name: board-game-catalog-from-photos
description: Build or extend a Board Game Wall catalog. Turns photos of a board game shelf into the catalog Excel (data/Giochi_in_scatola_FINALE.xlsx), cover images and thumbnails ready for the site build; also adds a single game from a name or BoardGameGeek link.
---

# Board game catalog from photos

Produces everything the site build needs, inside a copy of the `board-game-catalog` repository (or as files to upload, see step 7):

- `data/Giochi_in_scatola_FINALE.xlsx`: sheet `Giochi` (one row per game), sheet `Glossary` (definitions) and sheet `QuickGuide` (optional setup checklists and rules recaps).
- `public/covers/NNN.webp`: front cover per game (NNN = 3-digit game ID). Optional: the build makes a cover with the title for a game that has none.
- `public/covers/thumbs/NNN.webp`: thumbnail per game. Optional: the build makes the missing ones.

Never invent data. A value that is not verified is either an estimate (yellow cell) or marked as missing. Ask the user only critical questions, one at a time, with options.

## Modes

- **From photos**: the user gives shelf photos (a folder or attachments) and the empty template `templates/Giochi_in_scatola_FINALE.xlsx` (same sheets and headers as the real catalog, no games, Glossary already filled with common terms). Build the full catalog in it (steps 1–7), with IDs from 1. If you get the sample catalog instead, delete its game rows first.
- **Add one game**: the user gives a name, a BoardGameGeek (BGG) link or a box photo. Skip step 1, append one row with the next free ID (steps 2–7).
- **Continue a catalog**: the user gives their latest Excel and new photos. Skip games already in it, then append the new ones with the next free IDs (steps 1–7).

## In a chat app, free plans included

The user may have a small usage allowance, no repository and no command line. Then:

- Work on about 10 games per session. With more, do the first 10 and say which remain.
- Edit the attached Excel file itself, for example with `openpyxl`: keep every sheet, header and existing row.
- Use web search for the data. If a page does not open, use another reliable source; if a value is still missing, estimate it and mark it yellow. Every required field needs a valid value or the build stops: ID, Titolo, DESCRIZIONE, Tipo, Players, Best players, Playing time, Age, Complexity, Score, Link traccia audio, Macro categoria.
- Return the Excel file at the end of every session, even if some games are still missing. The user continues from it in a new chat.
- If you cannot create an Excel file, give the new rows as tables with the exact headers of `Giochi` and `Glossary`, ready to paste.
- Do not spend the allowance on covers unless the user asks. If you cannot download images, crop the box fronts the user photographed; never draw or generate a fake cover.

Before writing, back up the existing Excel (`*_backup_<date>.xlsx`, outside `data/`) and never renumber or reorder existing rows.

## 1. Read the photos

- Analyse every photo at full resolution (zoom on spines). For each box record: title as printed, edition/language, publisher/designer, codes (EAN, article number), players/age/time printed on the box, photo file, certainty (High/Medium/Low).
- Merge duplicates (same game in several photos). Keep expansions as separate games.
- List unreadable boxes separately with photo and position, and show them to the user: ask for a close-up photo or the title before going on.
- Confirm the final list with the user (count, doubtful titles) before step 2.

## 2. Identify each game on BoardGameGeek

- Find the BGG ID: BGG search, the public ranking snapshot `https://github.com/beefsack/bgg-ranking-historicals` (CSV with ID, Name, Year, URL) for base games, web search for expansions (`boardgamegeek.com/boardgameexpansion/<ID>`). Use only IDs confirmed by a source.
- Get the data: BGG XML API2 (`/xmlapi2/thing?id=<ID>&stats=1`; it may require a registered application token) or, in a browser session on boardgamegeek.com, `fetch('/api/geekitems?objectid=<ID>&objecttype=thing')`. If BGG shows a bot check, ask the user to clear it; never bypass it.
- No BGG page: use the publisher or a shop page, mark the source and estimate Mechanic/Category with existing BGG labels (yellow).

## 3. Fill the row (sheet `Giochi`)

Headers in row 1 must match exactly (the build looks them up by name; columns 5, 10 and 20 are notes the site does not read). Players, Best players, Playing time and Age are text. Ranges use an en dash (`2–4`).

| # | Header | Content |
|---|---|---|
| 1 | ID | integer, unique, never reused |
| 2 | Titolo | title as on the box |
| 3 | DESCRIZIONE | English, max 30 words, engaging, from BGG/publisher text; expansions say what they add |
| 4 | Tipo | `Base` or `Expansion` |
| 5 | Autore / Editore (da scatola) | `Designer; Publisher` as printed, `n.d.` if unknown |
| 6 | BGG ID | integer or empty |
| 7 | Nome su BGG | BGG name |
| 8 | Anno BGG | year (integer) or empty |
| 9 | Link BGG | hyperlink (`/boardgame/` or `/boardgameexpansion/`) or external page |
| 10 | Stato link | free note on the link check, e.g. `Verified via web` (not shown on the site) |
| 11 | Players | `2–7` or `2` |
| 12 | Best players | `4–5` or `2, 4` (BGG poll) |
| 13 | Playing time (min) | `30` or `40–70` |
| 14 | Age | `10+` |
| 15 | Complexity (1-5) | number, 2 decimals (BGG weight) |
| 16 | Score (voto medio) | number 0–10, 2 decimals (BGG average) |
| 17–19 | Designer / Artist / Publisher | max 4 / 3 / 3, comma separated; `Non accreditato (BGG)` if absent |
| 20 | Fonte dati | free note, e.g. `BGG (ID 68448)`, `Web (domain) + estimate` (not shown on the site) |
| 21 | Mechanic (BGG) | BGG labels, comma separated, alphabetical; `Non classificato su BGG` if none |
| 22 | Category (BGG) | BGG labels; expansions include `Expansion for Base-game` |
| 23 | Link regolamento | rulebook hyperlink; `Non reperito` if none |
| 24 | Regolamento: lingua · tipo · fonte | e.g. `EN · PDF · Publisher`, `—` if none |
| 25 | Link traccia audio (Melodice) | Melodice playlist; if there is none or you cannot check it, `https://www.youtube.com/@DerekBrandonFiechter/playlists` |
| 26 | Traccia audio: stato | e.g. `Dedicated playlist (209 tracks)` |
| 27 | Macro categoria | one or more of the 6 macros below, comma separated |

**Estimates**: any estimated or uncertain value gets the yellow fill `FFF2CC`; the site shows it with "≈".

**Rulebook priority**: official in the user's language > community in the user's language > official English > community/summary (for example Board Game Arena). Check that BGG files belong to the right game.

**Music**: Melodice (`https://melodice.org/api/autocomplete/?term=<name>`, header `X-Requested-With: XMLHttpRequest`; confirm the match, since unknown slugs still return 200).

**Macro categoria** (derive from Category: write every matching macro, in this order; no other values allowed):

- `Kids`: Children's Game, Educational
- `Party`: Party Game, Humor, Word Game, Trivia
- `Skill & Reflexes`: Action / Dexterity, Real-time, Racing, Sports, Memory
- `Bluff & Deduction`: Deduction, Bluffing, Murder / Mystery, Spies / Secret Agents, Negotiation, Puzzle, Maze
- `Strategy`: Abstract Strategy, Territory Building, City Building, Economic, Civilization, Farming, Industry / Manufacturing, Trains, Political, Wargame, Transportation, Number
- `Adventure & Fantasy`: Fantasy, Adventure, Exploration, Horror, Science Fiction, Mythology, Fighting, Novel-based, Movies / TV / Radio theme, Comic Book / Strip, Pirates, Space Exploration, Miniatures, Video Game Theme

If no macro results, propose the closest one to the user.

## 4. Glossary (sheet `Glossary`)

Columns: `Term` · `Type` (`Mechanic` or `Category`) · `Definition (max 10 words)`. Every Mechanic and Category used by any game needs exactly one row, in English, max 10 words. Without it the build stops. Reuse the existing rows; add only the missing terms; unused rows are allowed.

## 4b. Quick guide (optional, sheet `QuickGuide`)

Shown on the game card as **Quick Guide**: a setup checklist and a rules recap, in the language of the rulebook summary (the sample catalog uses Italian). Games without rows show the button as N/A.

- Write it only from the official rulebook (or an equivalent official source) linked in `Link regolamento`; never from memory. If no reliable rulebook is available, add no rows.
- Columns: `ID` · `Titolo` · `Sezione` (`Preparazione` or `Regole`) · `Gruppo` (Regole only: short heading, e.g. `IL TURNO`) · `Testo` · `Per giocatori` (Preparazione only, optional).
- One row per setup step, in order; one row per rule point, grouped by `Gruppo`. Keep each text short (one or two sentences); `**word**` makes it bold.
- `Per giocatori`: player-count details as chips, `2G: 1 · 3G: 2` (a label alone, like `2G`, is allowed).
- Each game with rows needs at least one `Preparazione` and one `Regole` row.

## 5. Covers and thumbnails

- Front of the box only (BGG main image, then publisher or a reliable shop; or crop from the user's photo). No borders, watermarks or people.
- No image available: skip it and tell the user. JPG and PNG are accepted too (`NNN.jpg`), and the build resizes them.
- `public/covers/NNN.webp`: WebP, long side 800 px (do not upscale), quality ~80, ≤ 230 KB.
- `public/covers/thumbs/NNN.webp` (optional): WebP, long side 320 px, quality ~75.

## 6. Quality check

- IDs unique and sequential; no duplicate BGG IDs; list the games without a cover.
- Headers unchanged; types and formats as in the table; yellow only on estimates.
- DESCRIZIONE ≤ 30 words; Tipo and Macro only from the allowed values; every term in Glossary.
- Links open and belong to the right game.
- If you can run commands, run `npm install && npm run build`: it must end with `OK: <n> games`. Fix every error it lists (each names the Excel row, the game ID and the field).

## 7. Deliver

Report: games added (ID, title), estimated cells, unresolved items, backup location. Publishing = commit the changed files to the repository's `main` branch; Cloudflare rebuilds the site.

If you cannot write to the repository (for example in a chat app), deliver ready-to-upload files instead:

- the Excel file `Giochi_in_scatola_FINALE.xlsx` (it goes in `data/`);
- if there are covers, a ZIP with a `covers` folder inside (`covers/NNN.webp`, at most 100 images per ZIP): the user uploads that folder into `public/`.
