# Board Game Wall from photos

Create a responsive catalog of your own board game collection, simply by photographing your games on their shelves.

From a slightly geeky board game lover to board game lovers: an open, free project, built with free tools.

**Live example:** https://board-game-catalog.fflaminio.workers.dev (site in English; the sample quick guides are in Italian)

![The wall of games with the analog filter panel](docs/images/wall-desktop.jpg)

## What you get

- **A colorful wall of your own games**: every game is a tile on a vertical wall. Favorites come first, then all the others, each group in alphabetical order. It works on desktop and mobile.
- **Analog vintage filters**: pick the right game for any occasion, easily and with a bit of fun:
  - four knobs: Duration, Players, Effort, Category;
  - a keyword search;
  - a game counter and a PANIC button that resets everything.
- **A detailed card for every game** with everything you need to know:
  - description, players, duration and age;
  - a stats chart (effort, score, duration);
  - rulebook and music links;
  - a **Quick Guide**: setup checklist with a GAME READY light, then a short rules recap, written only from the official rulebook (N/A when there is none). Tick each step, see player-count details at a glance, RESET for the next game;
  - category and mechanic chips with short definitions;
  - a share button, always in view, that sends a direct link to the game, with its cover as preview;
  - credits and a link to the source: BoardGameGeek (thanks, BGG!) or, for games not listed there, the publisher's site.
- **Owner features**:
  - mark your favorites: they move to the top of the wall automatically;
  - keep a play log with "Play it!": number of plays, share of all plays, last play.
  - Everyone can see them; only you can change them, with your password.
- **Installable app**: on Android and Mac the site installs as an app with its own icon; it opens straight on the wall and works offline with the last version seen.
- **Free from start to finish**: GitHub, Cloudflare and the AI assistant all work on their free plans, with no credit card and no server to manage. On a free AI plan a big collection takes more sessions, not money.

![A game card](docs/images/game-card-desktop.jpg)

![The Quick Guide: setup checklist and rules recap](docs/images/quick-guide-desktop.jpg)

![On mobile: wall, filters, game card and Quick Guide](docs/images/mobile.jpg)

## Contents

- [How it works](#how-it-works)
- [Make your own catalog](#make-your-own-catalog)
  - [Step 1. Photograph your games](#step-1-photograph-your-games)
  - [Step 2. Create three free accounts](#step-2-create-three-free-accounts)
  - [Step 3. Put the demo site online: choose A or B](#step-3-put-the-demo-site-online-choose-a-or-b)
    - [Option A. Automatic: fewer steps, for beginners](#option-a-automatic-fewer-steps-for-beginners)
    - [Option B. Manual: more steps, more control](#option-b-manual-more-steps-more-control)
  - [Step 4. Empty the demo catalog](#step-4-empty-the-demo-catalog)
  - [Step 5. Turn your photos into your catalog](#step-5-turn-your-photos-into-your-catalog)
  - [Step 6. Upload your catalog](#step-6-upload-your-catalog)
- [Keep your catalog up to date](#keep-your-catalog-up-to-date)
- [Troubleshooting](#troubleshooting)
- [For developers](#for-developers)
- [Data, images and credits](#data-images-and-credits)
- [License](#license)

## How it works

```
Your photos ──(AI assistant + instructions)──> Excel file + covers
                                                │ upload to GitHub
                                                ▼
                    GitHub repository ──> Cloudflare builds and publishes your site
                                                │
                    favorites and plays <──> Cloudflare database
```

- **Your catalog is one Excel file** with one row per game, plus one cover image per game. Covers are optional: a game without one gets a simple cover with its title.
- **An AI assistant writes them for you.** It reads your photos, looks up each game on BoardGameGeek and follows the instructions in the included file `SKILL.md`.
- **GitHub keeps your files.** Every time you change them there, Cloudflare checks the data and publishes the updated site in 1–2 minutes. If the data has an error, nothing is published and the previous version stays online.
- **Favorites and plays are saved in a small Cloudflare database.** Your password is stored as a Cloudflare secret, never in the code.

## Make your own catalog

**What you need:** a computer with a web browser, a phone or camera, about 30 minutes for the setup, plus the time the AI needs for your collection. Free plans are enough for everything. No programming and no software to install.

**How it goes:**

1. Take the photos.
2. Create the accounts.
3. Put a demo site online, with the sample collection.
4. Empty the demo catalog.
5. Let the AI build your catalog.
6. Upload it: your site now shows your games.

### Step 1. Photograph your games

- Use good, even light and avoid reflections on glossy boxes.
- Shoot each shelf straight on, with the titles on the box spines readable.
- Prefer several close photos to one wide photo: about 10–15 boxes per photo.
- Take a close-up of small boxes and of titles printed sideways or very small.
- Optional, for the covers: photograph the front of each box, one box per photo, straight on. You can do it later, a few games at a time.

### Step 2. Create three free accounts

| Account | Where | What to do |
|---|---|---|
| GitHub | https://github.com/signup | Enter email, password and a username. The username is public and appears in your addresses. Confirm the code GitHub sends by email. |
| Cloudflare | https://dash.cloudflare.com/sign-up | Enter email and password and confirm your email. The free plan is enough and needs no credit card. |
| Claude | https://claude.ai | Sign up: the free plan is enough. Open **Settings → Capabilities** and turn on **Code execution and file creation** (it may be called **Create and edit files**). Claude needs it to read and create the Excel file. |

**Prefer another AI assistant?** What the free plans allow (December 2026; limits change often):

| Free plan | Good for | Limits to know |
|---|---|---|
| **Claude** (recommended) | the whole job | 20 files per chat; when you reach the usage limit, you wait up to 5 hours |
| **Google Gemini**, https://gemini.google.com | the Excel file | 10 files per message; add the covers yourself ([step 6](#step-6-upload-your-catalog)) |
| **ChatGPT**, https://chatgpt.com | adding one game now and then | 3 file uploads per day |

This project was built with Claude; the other two have not been tested with it.

### Step 3. Put the demo site online: choose A or B

Both options give the same result: your own copy of the project on GitHub, connected to Cloudflare, with a site online showing the sample collection. In steps 4–6 you replace it with your games.

#### Option A. Automatic: fewer steps, for beginners

1. Click this button:

   [![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/fflaminio/board-game-catalog)

2. Log in to Cloudflare when asked. The page **Set up your application** opens.
3. **Git account**: choose GitHub and allow Cloudflare to access it. Cloudflare creates a copy of the project in your GitHub account. You can tick **Create private Git repository** to keep that copy private.
4. **Project name** (`board-game-catalog`) and **D1 database** (`board-game-db`, new): keep them or change them as you like. The project name becomes part of your site address.
5. **ADMIN_PASSWORD**: type your owner password (max 16 characters) and note it somewhere safe.
6. Leave **Build command** (`npm run build`), **Deploy command** (`npm run deploy`) and the other settings as they are, then click **Deploy**.
7. Wait 2–3 minutes. Cloudflare shows the address of your site, ending in `.workers.dev`. Open it: you see the demo collection.

Cloudflare has created everything: the copy of the project on GitHub, the database with its tables, the password and automatic publishing. Go to [step 4](#step-4-empty-the-demo-catalog).

#### Option B. Manual: more steps, more control

**B1. Copy the project to your GitHub**

1. Open https://github.com/fflaminio/board-game-catalog
2. Click **Fork**, then **Create fork**. You now have your own copy, called your *repository*.

**B2. Create the database**

1. In Cloudflare, open **Storage & databases → D1 SQLite Database → Create**.
2. Name it `board-game-db` and confirm.
3. Open its **Console** tab.
4. In your repository, open `migrations/0001_init.sql` and copy all its text.
5. Paste the text in the Console and run it. This creates the tables.
6. Copy the **Database ID** shown on the database page.

**B3. Point the project to your database**

1. In your repository, open `wrangler.jsonc` and click the pencil icon (**Edit**).
2. Replace the value of `database_id` with your Database ID, keeping the quotes.
3. Click **Commit changes**.

**B4. Publish the site**

1. In Cloudflare, open **Workers & Pages → Create application** and choose **GitHub** (it may be under **Import a repository**).
2. Connect GitHub when asked and select your repository.
3. Fill in the settings:
   - **Project name**: `board-game-catalog`. It must match `name` in `wrangler.jsonc`.
   - **Build command**: `npm run build`.
   - **Deploy command**: `npx wrangler deploy`.
4. Click the deploy button.
5. Wait 1–2 minutes. If Cloudflare asks you to choose a `workers.dev` subdomain, pick any name: it becomes part of your site address.

**B5. Set the owner password**

1. In Cloudflare, open your Worker → **Settings → Variables and Secrets → Add**.
2. Name it `ADMIN_PASSWORD` and enter your password (max 16 characters).
3. Tick **Secret**, so the value is encrypted and never shown again.
4. Click the deploy button.

**B6. Check:** open your Worker's address, ending in `.workers.dev`. You see the demo collection.

### Step 4. Empty the demo catalog

Your site shows the sample collection. Replace it with an empty catalog, ready for your games. Every build in this step succeeds, so the site always stays online.

1. **Download the project:** on your repository page on GitHub click **Code → Download ZIP** and unzip it on your computer. You need it in step 5 too.
2. **Upload the empty catalog:**
   - in your repository open the folder `data`, then **Add file → Upload files**;
   - drag the file `templates/Giochi_in_scatola_FINALE.xlsx` from the unzipped folder. It has the same name, so it replaces the sample;
   - click **Commit changes**.
3. **Delete the sample images:**
   - open the folder `public/covers`;
   - click **…** at the top right, then **Delete directory**, then **Commit changes**.
4. **Check:** after 1–2 minutes your site shows *No games in the catalog yet.*

### Step 5. Turn your photos into your catalog

You need two files from the unzipped project:

- `skills/board-game-catalog-from-photos/SKILL.md`: the instructions for the AI;
- `templates/Giochi_in_scatola_FINALE.xlsx`: the empty catalog.

**First session:**

1. Start a new chat and attach the two files and your first photo, with about 10 games.
2. Write:

   > Follow the instructions in SKILL.md. Build my catalog from this photo in the attached empty template, then give me the Excel file to download.

3. The AI lists the games it found and asks about the boxes it could not read. Answer and confirm the list.
4. Download the Excel file. It is your catalog so far: keep it safe.

**Next sessions, until all your games are in:**

1. Start a new chat: long chats use up a free plan faster.
2. Attach `SKILL.md`, **your latest Excel file** (not the empty template) and the next photo.
3. Write:

   > Follow the instructions in SKILL.md. Add the games in this photo to my catalog, then give me the updated Excel file to download.

You do not have to finish first: you can go to step 6 after any session and add the other games later.

**If something stops you:**

- *You reach the usage limit*: wait for the time shown, then continue from your latest Excel file. Nothing is lost.
- *The AI cannot return an Excel file*: ask for the new rows as a table with the same columns, then paste them into your Excel file. Do the same for the `Glossary` sheet.
- *You have no Excel*: open and save the file with Google Sheets or LibreOffice, both free. Keep the `.xlsx` format and the file name.
- *You prefer no AI at all*: fill in the Excel file by hand. `SKILL.md` explains every column.

**Covers (optional).** Free chats often cannot download images from the web. Choose what suits you, even game by game:

- **do nothing**: the site makes a simple cover with the title;
- **use your photos**: name each photo of a box front with the game ID from the Excel file, in three digits: `001.jpg`, `002.jpg`. JPG, PNG and WebP work; the site resizes them. iPhone photos in HEIC format must be saved as JPG first;
- **ask Claude**: attach the photos of the box fronts and ask it to crop them and give you a ZIP file with the covers.

### Step 6. Upload your catalog

1. **Add the Excel file:**
   - in your repository open the folder `data`, then **Add file → Upload files**;
   - drag `Giochi_in_scatola_FINALE.xlsx` (same name: it replaces the empty one) and click **Commit changes**.
2. **Add the covers, if you have them:**
   - put them in a folder named `covers` on your computer (a ZIP from Claude already contains it: unzip it);
   - in your repository open the folder `public`, then **Add file → Upload files**;
   - drag the whole `covers` folder onto the page and click **Commit changes**. GitHub accepts up to 100 files at a time.
3. **Check:**
   - in Cloudflare open your Worker → **Deployments**: after 1–2 minutes the latest one is successful;
   - open your site and refresh the page: your games are there.

## Keep your catalog up to date

- **Add a game:**
  - in a new chat, attach `SKILL.md` and your current Excel file and write: *Follow the instructions in SKILL.md and add this game:* followed by its name, its BoardGameGeek link or a photo of the box;
  - upload the Excel file, and the cover if you have one, as in step 6.
- **Add or change a cover**: name the image with the game ID, like `007.jpg`, and upload it as in step 6. If the game already has a `.webp` cover, delete that file from `public/covers` (and from `public/covers/thumbs`, if present).
- **Skip attaching `SKILL.md` every time** (optional, Claude only, free plan included): compress the folder `skills/board-game-catalog-from-photos` into a ZIP file, then in Claude open **Customize → Skills → + → Create skill → Upload a skill**. If you see **Plugins** instead of **Customize**, use **Plugins → Add → Upload plugin**.
- **Add a quick guide**: attach `SKILL.md`, your Excel file and the rulebook PDF, and ask for the setup checklist and rules recap in the `QuickGuide` sheet. Then upload the Excel file.
- **Fix a detail**: edit the Excel file and upload it again to `data`. The rules for each column are in `SKILL.md`.
- **Favorites and plays**: on your site, open a game. Tap the heart, or **Play it!** after a game night. The password is asked once per visit. **Undo** removes a play recorded by mistake within 10 seconds.
- **Install the app**:
  - Android (Chrome): open your site → menu **⋮ → Add to home screen → Install**;
  - Mac: in Chrome, click the install icon at the right of the address bar; in Safari, **File → Add to Dock**.
- **Change the password**:
  - in Cloudflare open your Worker → **Settings → Variables and Secrets**;
  - edit `ADMIN_PASSWORD` and deploy.

## Troubleshooting

| What you see | What to do |
|---|---|
| The site does not change after an upload | Open your Worker → **Deployments** → latest build → log. Under **ERRORS**, each line names the Excel row, the game ID and what to fix. Fix the Excel file and upload it again, then refresh the page with Ctrl+F5. Lines under **WARNINGS** do not stop publishing. |
| You cannot fix an error yourself | Copy the lines under **ERRORS** into the AI chat with `SKILL.md` and your Excel file, and ask for a corrected file. |
| A game shows a cover with only its title | It has no cover yet, or the image name does not match its ID: use `007.jpg` for game 7. |
| Build error about the database (option B) | `database_id` in `wrangler.jsonc` is still the original one: repeat B3. |
| Build error about the Worker name (option B) | The project name in Cloudflare must be `board-game-catalog`, as in `wrangler.jsonc`. |
| "The password is not set up yet" | The `ADMIN_PASSWORD` secret is missing: see B5. |
| The FAVORITES button, the hearts and "Play it!" do not appear | The database is not reachable or has no tables: check that `migrations/0001_init.sql` was run (B2). |
| "Too many attempts" | After 5 wrong passwords the site waits 15 minutes. |

## For developers

The site is plain HTML, CSS and JavaScript, with no framework. The build reads the Excel file with `exceljs`; the API is a Cloudflare Worker with a D1 database.

| Path | Content |
|---|---|
| `data/` | catalog Excel: sheet `Giochi` (one row per game), sheet `Glossary` (definitions) and sheet `QuickGuide` (optional quick guides) |
| `templates/` | the same Excel file, empty, to start a catalog from scratch |
| `public/` | website: `index.html`, `css/`, `js/`, `fonts/`, `covers/` and `covers/thumbs/` (thumbnails are optional); app install: `manifest.webmanifest`, `sw.js`, `icons/` |
| `scripts/build-catalog.mjs` | Excel → `public/catalog.json` and `public/guides/<id>.json` (generated, not versioned), with validation. Prepares missing covers and thumbnails in `public/covers-auto/` |
| `src/worker.js` | API: `/api/state`, `/api/login`, `/api/favorite`, `/api/play`, `/api/play/undo` |
| `migrations/` | D1 tables |
| `skills/board-game-catalog-from-photos/` | AI instructions (also a Claude skill): photos → Excel and covers |
| `wrangler.jsonc`, `.dev.vars.example` | Cloudflare configuration; the password secret |

Run it locally with Node.js 20 or later:

```
npm install
npm run build
echo ADMIN_PASSWORD="choose-one" > .dev.vars
npx wrangler d1 migrations apply DB --local
npx wrangler dev
```

`npm run deploy` applies the database migrations and publishes the Worker.

## Data, images and credits

- **Game data**: most of it comes from [BoardGameGeek](https://boardgamegeek.com), whose terms allow non-commercial use with attribution. Every game card links to its source: the BoardGameGeek page or, for games not listed there, the publisher's site.
- **Quick guides**: short summaries of the official rulebooks, which belong to their publishers. The game card links to the full rulebook when available.
- **Cover images**: they belong to their publishers. The sample covers are included only as a demo: use covers of your own games.
- **Music**: links point to [Melodice](https://melodice.org) playlists.
- **Fonts**: Fredoka, Nunito and Share Tech Mono are under the SIL Open Font License (see `public/fonts/LICENSES.txt`); `scripts/fonts/` holds a copy of Fredoka for the title covers.

## License

The code is released under the MIT License (see `LICENSE`). The license does not cover cover images, game data from BoardGameGeek or the fonts, which keep their own terms.

Made with the help of Claude (Anthropic).
