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
  - [Choose your mode](#choose-your-mode)
  - [Words you will meet](#words-you-will-meet)
  - [Step 1. Create your free accounts](#step-1-create-your-free-accounts)
  - [Step 2. Put the demo site online](#step-2-put-the-demo-site-online)
  - [Step 3. Download the project to your computer](#step-3-download-the-project-to-your-computer)
  - [Step 4. Remove the sample games](#step-4-remove-the-sample-games)
  - [Step 5. Write your catalog](#step-5-write-your-catalog)
  - [Step 6. Prepare the covers (optional)](#step-6-prepare-the-covers-optional)
  - [Step 7. Upload your catalog](#step-7-upload-your-catalog)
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
- **An AI assistant can write it for you**, or you can fill it in yourself. The AI reads your photos, looks up each game on BoardGameGeek and follows the instructions in the included file `SKILL.md`.
- **GitHub keeps your files.** Every time you change them there, Cloudflare checks the data and publishes the updated site in 1–2 minutes. If the data has an error, nothing is published and the previous version stays online.
- **Favorites and plays are saved in a small Cloudflare database.** Your password is stored as a Cloudflare secret, never in the code.

## Make your own catalog

You do not need to know how to program. Follow the steps in order and do not skip any: each one ends with what you should see.

**What you need:**

- a computer with a web browser (these steps are hard to do on a phone);
- your email address;
- about one hour for the first setup, plus the time to add your games.

**What it costs:** nothing. Every service used here has a free plan that is enough, and none of them needs a credit card. If a page offers you a paid plan, you can ignore it.

**What other people can see:** your site is public, so anyone with its address can open it. Only you, with your password, can change favorites and plays.

### Choose your mode

| | Mode A. Automatic | Mode B. Do it yourself |
|---|---|---|
| **Best for** | beginners, or many games | those who want to control every step, or prefer not to use AI |
| **Put the site online** | one button does almost everything | you create each part yourself |
| **Fill in the catalog** | you take photos, a free AI assistant writes the Excel file | you write the Excel file yourself |
| **Accounts needed** | GitHub, Cloudflare, Claude | GitHub, Cloudflare |

If you are not sure, choose **Mode A**. Both modes give the same site. Steps 2 and 5 have two versions, A and B: follow only yours. All the other steps are the same for everyone. You can also mix them, for example A in step 2 and B in step 5.

### Words you will meet

- **Repository**: the online folder, on GitHub, that holds all the files of your site.
- **Commit changes**: the GitHub button that means "save".
- **Deploy**: publish the site.
- **Worker**: the name Cloudflare gives to your site.
- **ZIP file**: one file that contains many files. To open it, on Windows right-click it and choose **Extract All**; on a Mac double-click it.

### Step 1. Create your free accounts

**GitHub** (keeps your files)

1. Open https://github.com/signup
2. Enter your email, a password and a username. The username is public.
3. GitHub sends you a code by email. Type it on the page.

**Cloudflare** (publishes your site)

1. Open https://dash.cloudflare.com/sign-up
2. Enter your email and a password.
3. Open the email from Cloudflare and click the link to confirm your address.

**Claude** (only for mode A: reads your photos and writes the Excel file)

1. Open https://claude.ai and sign up.
2. Click your name at the bottom left, then **Settings**, then **Capabilities**.
3. Turn on **Code execution and file creation**. It may be called **Create and edit files**.

*You should have:* your accounts ready. Stay logged in to all of them in the same browser.

<details>
<summary>Can I use another AI assistant instead of Claude?</summary>

Yes. This is what the free plans allow (December 2026; limits change often). This project was built with Claude; the other two have not been tested with it.

| Free plan | Good for | Limits to know |
|---|---|---|
| **Claude** (recommended) | the whole job | 20 files per chat; when you reach the usage limit, you wait up to 5 hours |
| **Google Gemini**, https://gemini.google.com | the Excel file | 10 files per message |
| **ChatGPT**, https://chatgpt.com | adding one game now and then | 3 file uploads per day |

</details>

### Step 2. Put the demo site online

First you publish a site that shows a sample collection. You will replace it with your games later.

#### Mode A: with one button

1. Click this button:

   [![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/fflaminio/board-game-catalog)

2. If Cloudflare asks, log in. The page **Set up your application** opens.
3. Under **Git account**, choose GitHub. A GitHub page asks for permission: approve it. Cloudflare can now create your repository.
4. Leave **Project name** as `board-game-catalog` and **D1 database** as `board-game-db`.
5. In **ADMIN_PASSWORD**, invent a password of at most 16 characters. Write it down: you will use it on your site. Do not reuse one you use elsewhere.
6. Do not change anything else. Click **Deploy**.
7. Wait 2–3 minutes. Cloudflare shows the address of your site, which ends in `.workers.dev`.
8. Open the address and save it in your bookmarks.

*You should see:* a wall of board games. This is the sample collection. Go to [step 3](#step-3-download-the-project-to-your-computer).

#### Mode B: by yourself

**B1. Copy the project to your GitHub**

1. Open https://github.com/fflaminio/board-game-catalog
2. Click **Fork** at the top right.
3. Do not change anything. Click **Create fork**.

*You should see:* a page with your username, followed by `/board-game-catalog`. This is your repository. Keep this page open.

**B2. Create the database** (it stores favorites and plays)

1. Open https://dash.cloudflare.com
2. In the menu on the left, open **Storage & databases**, then **D1 SQLite Database**.
3. Click the button to create a database. Type the name `board-game-db` and confirm.
4. On the page of the new database, open the **Console** tab.
5. Go back to your repository on GitHub. Click the folder `migrations`, then the file `0001_init.sql`.
6. Click the copy icon above the text (**Copy raw file**).
7. Go back to the Cloudflare Console, paste the text and run it.
8. On the database page, find **Database ID** and copy it. You need it now, in B3.

*You should see:* in the database, the tables `favorites`, `plays` and `login_fail`.

**B3. Connect the project to your database**

1. In your repository, click the file `wrangler.jsonc`.
2. Click the pencil icon at the top right of the text.
3. Find the line that starts with `"database_id"`. Replace only the code between the second pair of quotes with your Database ID. Keep the quotes.
4. Click **Commit changes**, then **Commit changes** again in the window that opens.

*You should see:* your Database ID in the file.

**B4. Publish the site**

1. In Cloudflare, open **Workers & Pages** from the menu on the left.
2. Click **Create application** and choose **GitHub**. It may be under **Import a repository**.
3. A GitHub page asks for permission: approve it.
4. Select your repository `board-game-catalog`.
5. Check these three settings and correct them if they are different:
   - **Project name**: `board-game-catalog`
   - **Build command**: `npm run build`
   - **Deploy command**: `npx wrangler deploy`
6. Click the button to deploy.
7. If Cloudflare asks you to choose a `workers.dev` subdomain, type any name: it becomes part of your site address.
8. Wait 1–2 minutes.

*You should see:* a message that the deployment succeeded.

**B5. Set your password**

1. In Cloudflare, open **Workers & Pages** and click `board-game-catalog`.
2. Open **Settings**, then find **Variables and Secrets** and click **Add**.
3. As type, choose **Secret**.
4. As name, type `ADMIN_PASSWORD`, exactly like this.
5. As value, invent a password of at most 16 characters. Write it down. Do not reuse one you use elsewhere.
6. Click the button to deploy.

**B6. Open your site**

1. On the same Cloudflare page, find the address that ends in `.workers.dev` and open it.
2. Save it in your bookmarks.

*You should see:* a wall of board games. This is the sample collection.

### Step 3. Download the project to your computer

1. Open https://github.com and log in.
2. Click your picture at the top right, then your repositories, then `board-game-catalog`. This page is your repository: you will come back here often.
3. Click the green **Code** button, then **Download ZIP**.
4. Find the ZIP file in your Downloads folder and open it (see [Words you will meet](#words-you-will-meet)).

*You should see:* a folder that contains, among others, the folders `data`, `public`, `skills` and `templates`. Below it is called the *project folder*.

### Step 4. Remove the sample games

**Replace the sample Excel file with the empty one:**

1. In your repository on GitHub, click the folder `data`.
2. Click **Add file**, then **Upload files**.
3. On your computer, open the project folder, then the folder `templates`.
4. Drag the file `Giochi_in_scatola_FINALE.xlsx` from there onto the GitHub page. Do not rename it: it replaces the sample because it has the same name.
5. Wait until the file name appears on the page, then click **Commit changes**.

**Delete the sample images:**

1. Go back to the main page of your repository. Click the folder `public`, then the folder `covers`.
2. Click the **…** button at the top right, then **Delete directory**.
3. Click **Commit changes**, then confirm.

**Check:** wait 2 minutes, open your site and refresh the page.

*You should see:* the message *No games in the catalog yet.*

### Step 5. Write your catalog

Your catalog is an Excel file with one row per game. In mode A the AI writes it; in mode B you do.

#### Mode A: the AI writes it from your photos

**Take the photos**

1. Photograph your shelves with good light and no reflections, standing straight in front of them.
2. Put about 10 games in each photo. You must be able to read the titles.
3. Take a closer photo of small boxes and small titles.
4. Copy the photos to your computer.

**First chat**

1. Open https://claude.ai and start a new chat.
2. Drag these three files into the chat:
   - `SKILL.md`, from the project folder: `skills`, then `board-game-catalog-from-photos`. It contains the instructions for the AI;
   - `Giochi_in_scatola_FINALE.xlsx`, from the project folder: `templates`. It is the empty catalog;
   - your first photo.
3. Copy this message, paste it in the chat and send it:

   ```
   Follow the instructions in SKILL.md. Build my catalog from this photo in the attached empty template, then give me the Excel file to download.
   ```

4. Claude lists the games it found. Correct any mistake and answer its questions.
5. Download the Excel file that Claude gives you. If its name is different, rename it `Giochi_in_scatola_FINALE.xlsx`.

*You should have:* an Excel file with one row for each game in the photo. This is **your catalog**: keep it in a safe folder.

**Next chats, one for each photo**

1. Start a **new** chat: long chats use up the free plan faster.
2. Drag in `SKILL.md`, **your catalog** (the last Excel file you downloaded, not the empty one) and the next photo.
3. Copy, paste and send this message:

   ```
   Follow the instructions in SKILL.md. Add the games in this photo to my catalog, then give me the updated Excel file to download.
   ```

4. Download the new Excel file. It replaces the previous one.

You can stop whenever you like, go on to step 6 and add the other games another day.

**If something goes wrong**

- *Claude says you reached the limit*: wait until the time it shows, then start a new chat with your last Excel file. You lose nothing.
- *The AI cannot give you an Excel file*: write "Give me the new rows as tables, with the same columns as the sheets Giochi and Glossary". Copy each table into the sheet with the same name.

#### Mode B: you write it yourself

1. In the project folder, open the folder `templates` and copy the file `Giochi_in_scatola_FINALE.xlsx` to a safe folder. This copy is **your catalog**.
2. Open it with Excel. If you do not have Excel, use [LibreOffice](https://www.libreoffice.org) or Google Sheets: both are free.
3. Open the sheet `Giochi`. The first row contains the column names: do not change it.
4. Find your game on https://boardgamegeek.com: its page has almost everything you need.
5. Write one game per row, starting from row 2. Fill in these columns:

   | Column | What to write | Example |
   |---|---|---|
   | ID | a different number for each game: 1, 2, 3… | `1` |
   | Titolo | the title | `Catan` |
   | DESCRIZIONE | a short description, at most 30 words | `Trade, build and settle the island.` |
   | Tipo | `Base` for a game, `Expansion` for an expansion | `Base` |
   | Players | how many people can play | `3-4` |
   | Best players | the best number of players | `4` |
   | Playing time (min) | minutes | `60-120` |
   | Age | minimum age, followed by + | `10+` |
   | Complexity (1-5) | "Weight" on BoardGameGeek | `2.29` |
   | Score (voto medio) | the average rating, from 0 to 10 | `7.09` |
   | Link traccia audio (Melodice) | the game's page on https://melodice.org, or any music link | `https://melodice.org` |
   | Macro categoria | one or more of: `Kids`, `Party`, `Skill & Reflexes`, `Bluff & Deduction`, `Strategy`, `Adventure & Fantasy`, separated by commas | `Strategy` |

6. **Careful with ranges:** Excel can turn `3-4` into a date. Type an apostrophe first, like this: `'3-4`. The apostrophe does not appear in the cell.
7. Leave the other columns empty if you like: they add details to the game card. `SKILL.md`, in the project folder under `skills`, explains each one. If you fill in **Mechanic** or **Category**, each term must also be in the sheet `Glossary`.
8. Save the file. Keep the format `.xlsx` and the name `Giochi_in_scatola_FINALE.xlsx`. From Google Sheets, use **File → Download → Microsoft Excel**.

*You should have:* an Excel file with one row for each game. You can start with two or three games and add the others later.

### Step 6. Prepare the covers (optional)

You can skip this step: a game without an image gets a simple cover with its title. To use your own photos:

1. Photograph the front of each box, one box per photo, standing straight in front of it.
2. Copy the photos to your computer. They must be JPG or PNG. If an iPhone photo ends in `.heic`, export it as JPG first.
3. Create a folder and name it `covers`, in lowercase letters.
4. Put the photos in it.
5. Rename each photo with the ID of its game in your Excel file, always with three digits: `001.jpg` for game 1, `012.jpg` for game 12.

Do not worry about the size: the site resizes the images.

*You should have:* a folder `covers` that contains files like `001.jpg` and `002.jpg`.

### Step 7. Upload your catalog

**Upload the Excel file:**

1. In your repository on GitHub, click the folder `data`.
2. Click **Add file**, then **Upload files**.
3. Drag **your catalog**, `Giochi_in_scatola_FINALE.xlsx`, onto the page.
4. Wait until the file name appears, then click **Commit changes**.

**Upload the covers, if you prepared them:**

1. Go back to the main page of your repository and click the folder `public`. Do not open other folders inside it.
2. Click **Add file**, then **Upload files**.
3. Drag the whole folder `covers` onto the page. GitHub accepts up to 100 files at a time: if you have more, repeat with the others, always in a folder named `covers`.
4. Wait until all the names appear, then click **Commit changes**.

**Check:** wait 2 minutes, open your site and refresh the page.

*You should see:* your games on the wall. Well done, your catalog is online! If they are not there, see [Troubleshooting](#troubleshooting).

## Keep your catalog up to date

- **Add a game:**
  - in a new chat, attach `SKILL.md` and your current Excel file and write: *Follow the instructions in SKILL.md and add this game:* followed by its name, its BoardGameGeek link or a photo of the box;
  - upload the Excel file, and the cover if you have one, as in [step 7](#step-7-upload-your-catalog).
- **Add or change a cover**: name the image with the game ID, like `007.jpg`, and upload it as in [step 7](#step-7-upload-your-catalog). If the game already has a `.webp` cover, delete that file from `public/covers` (and from `public/covers/thumbs`, if present).
- **Skip attaching `SKILL.md` every time** (optional, Claude only, free plan included): compress the folder `skills/board-game-catalog-from-photos` into a ZIP file, then in Claude open **Customize → Skills → + → Create skill → Upload a skill**. If you see **Plugins** instead of **Customize**, use **Plugins → Add → Upload plugin**.
- **Add a quick guide**: attach `SKILL.md`, your Excel file and the rulebook PDF, and ask for the setup checklist and rules recap in the `QuickGuide` sheet. Then upload the Excel file.
- **Fix a detail**: edit the Excel file and upload it again to `data`. The rules for each column are in `SKILL.md`.
- **Favorites and plays**: on your site, click a game. Tap the heart, or **Play it!** after a game night. The password is asked once per visit. **Undo** removes a play recorded by mistake within 10 seconds.
- **Install the app**:
  - Android (Chrome): open your site → menu **⋮ → Add to home screen → Install**;
  - Mac: in Chrome, click the install icon at the right of the address bar; in Safari, **File → Add to Dock**.
- **Change the password**:
  - in Cloudflare open **Workers & Pages**, click `board-game-catalog`, then **Settings → Variables and Secrets**;
  - edit `ADMIN_PASSWORD` and deploy.

## Troubleshooting

| What you see | What to do |
|---|---|
| The site does not change after an upload | In Cloudflare open **Workers & Pages**, click `board-game-catalog`, then **Deployments**, then the latest build and its log. Under **ERRORS**, each line names the Excel row, the game ID and what to fix. Fix the Excel file and upload it again, then refresh the page with Ctrl+F5. Lines under **WARNINGS** do not stop publishing. |
| You cannot fix an error yourself | Copy the lines under **ERRORS** into the AI chat with `SKILL.md` and your Excel file, and ask for a corrected file. |
| A game shows a cover with only its title | It has no cover yet, or the image name does not match its ID: use `007.jpg` for game 7. |
| Build error about the database (mode B) | `database_id` in `wrangler.jsonc` is still the original one: repeat B3. |
| Build error about the Worker name (mode B) | The project name in Cloudflare must be `board-game-catalog`, as in `wrangler.jsonc`. |
| "The password is not set up yet" | The `ADMIN_PASSWORD` secret is missing: follow B5 in [step 2](#step-2-put-the-demo-site-online). |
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
