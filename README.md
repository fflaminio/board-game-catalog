# Board Game Wall from photos

Turn photos of your board games into your own online catalog. AI does most of the work, and everything runs on free plans.

**Live example:** https://board-game-catalog.fflaminio.workers.dev (site in English; the sample quick guides are in Italian)

![The wall of games with the analog filter panel](docs/images/wall-desktop.jpg)

## Which AI to use

There are two ways to build your catalog, both with AI:

- **Mode A. Automatic**: the AI does everything on your computer and asks only for your approval.
- **Mode B. Guided**: the AI writes the catalog in a chat and guides you; you do the clicks.

| AI | Free plan | Mode A | Mode B |
|---|---|---|---|
| **Gemini** (Google) | yes, with a weekly limit in mode A | **best free choice**, with the Antigravity app | yes |
| **Claude** (Anthropic) | yes, with a limit every 5 hours and every week | only with a paid plan | **best free choice** |
| **ChatGPT** (OpenAI) | yes, but few files per day in chat | yes, with Codex in the desktop app | only for a few games: 3 files per day |

**Our advice**

- **Free**: Gemini in mode A. If you cannot install apps on your computer, Claude in mode B.
- **Many games, and you want to finish sooner**: pay for one month, then cancel.
  - *Claude Pro* (about $20 a month) includes Claude Code for mode A. This project was built with Claude. It has no standard free trial.
  - *Google AI Pro* (about $20 a month) raises the limits of Gemini. Google offers some people a free trial, with lower limits than the paid plan: cancel before it ends if you do not want to pay.

You never need a paid plan: with a free one it only takes more sessions. Plans and prices checked in December 2026.

## What you get

- **A wall of your games**, on desktop and mobile: favorites first, then alphabetical order.
- **Vintage filters**: duration, players, effort, category, keyword search and a PANIC button that resets everything.
- **A card for every game**: description, stats, rulebook and music links, credits and a share button.
- **A Quick Guide** for the games you choose: setup checklist and short rules recap, written from the official rulebook.
- **Favorites and play log**: everyone sees them, only you can change them, with your password.
- **An installable app** that also works offline, with the last version seen.

![A game card](docs/images/game-card-desktop.jpg)

![The Quick Guide: setup checklist and rules recap](docs/images/quick-guide-desktop.jpg)

![On mobile: wall, filters, game card and Quick Guide](docs/images/mobile.jpg)

## Contents

- [Which AI to use](#which-ai-to-use)
- [Before you start](#before-you-start)
- [Take the photos](#take-the-photos)
- [Mode A. Automatic](#mode-a-automatic)
- [Mode B. Guided](#mode-b-guided)
- [After the first time](#after-the-first-time)
- [Troubleshooting](#troubleshooting)
- [For developers](#for-developers)
- [Data, images and credits](#data-images-and-credits)
- [License](#license)

## Before you start

- You need a computer. You do not need to know how to program.
- GitHub and Cloudflare, which keep and publish the site, are free and need no credit card.
- Free AI plans have limits. If you reach one, wait until the time shown and continue: you lose nothing.
- Your site is public: anyone with the address can see it.

## Take the photos

1. Photograph your shelves straight on, in good light, without reflections.
2. Put about 10 games in each photo, with readable titles. Take a closer photo of small boxes.
3. Copy the photos to your computer, in one folder named `my-games`.

## Mode A. Automatic

1. **Install one AI app**, log in and open your folder `my-games` in it:
   - **Gemini**: install [Google Antigravity](https://antigravity.google/download/) and log in with a personal Google account. Click **New Project → Add Folder**, choose `my-games` and click **Create**;
   - **ChatGPT**: install the [ChatGPT desktop app](https://learn.chatgpt.com/codex/app), choose **Codex** from the ChatGPT menu and open the folder;
   - **Claude** (paid plan): install the [Claude desktop app](https://claude.com/download), open **Code** and choose the folder.
2. If the app asks how much the AI can do alone, choose the option that **asks for your approval**.
3. **Copy this message**, paste it in the app and send it:

   ```
   Read https://raw.githubusercontent.com/fflaminio/board-game-catalog/main/skills/board-game-catalog-setup/SKILL.md and follow it. Build and publish my board game catalog from the photos in this folder. I am a beginner: do everything yourself, and ask me only for the approvals you need.
   ```

4. **Answer and approve.** The AI asks you to:
   - allow it to install Node.js, the free program that builds the site;
   - confirm the list of games it read in the photos;
   - look at your site before it goes online;
   - create a free [Cloudflare account](https://dash.cloudflare.com/sign-up), log in and approve the access. Cloudflare publishes the site;
   - type a password (max 16 characters). You will use it on the site for favorites and plays.

*Result:* the AI gives you the address of your site, ending in `.workers.dev`, with your games on it.

**Keep the folder `board-game-catalog`** that the AI creates: it is your catalog. Copy it to a safe place too.

If the app reaches its limit, wait until the time it shows, open the same folder and write: *Continue my board game catalog from catalog-progress.md.*

## Mode B. Guided

The AI helps you at every step. If you get lost, send it a screenshot and ask *What do I click now?*

### 1. Create three free accounts

1. **GitHub**, which keeps your files: https://github.com/signup
2. **Cloudflare**, which publishes your site: https://dash.cloudflare.com/sign-up. Confirm the email you receive.
3. **One AI**: Claude, https://claude.ai, or Gemini, https://gemini.google.com. In Claude, also click your name, then **Settings → Capabilities**, and turn on **Code execution and file creation** (or **Create and edit files**).

### 2. Put the demo site online

1. Click this button and log in to Cloudflare:

   [![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/fflaminio/board-game-catalog)

2. In **Git account**, choose GitHub and approve the access.
3. In **ADMIN_PASSWORD**, type a new password (max 16 characters) and write it down. You will use it on the site for favorites and plays.
4. Leave everything else as it is and click **Deploy**.
5. After 2–3 minutes, open the address that ends in `.workers.dev` and save it in your bookmarks.

*Result:* a site with a sample collection. Cloudflare has also created `board-game-catalog` in your GitHub account: it is the online folder with your files, called *repository*.

### 3. Let the AI write your catalog

1. Open https://github.com/fflaminio/board-game-catalog, click **Code → Download ZIP** and open the ZIP file. On Windows: right-click, **Extract All**.
2. In Claude or Gemini start a new chat and drag in three files:
   - `SKILL.md`, from `skills/board-game-catalog-from-photos`: the instructions;
   - `Giochi_in_scatola_FINALE.xlsx`, from `templates`: the empty catalog;
   - your first photo.
3. Copy, paste and send:

   ```
   Follow the instructions in SKILL.md. Add the games in this photo to my catalog, then give me the updated Excel file to download.
   ```

4. Check the list of games, answer the questions and download the Excel file.
5. For each other photo, start a **new** chat with the same message, `SKILL.md`, the next photo and **the last Excel file you downloaded**.

*Result:* one Excel file with all your games. If the AI reaches its limit, continue later from your last Excel file. You can also publish now and add the other games later.

### 4. Prepare the covers (optional)

Without an image, a game gets a simple cover with its title. To use real covers:

1. Photograph the front of each box, one per photo.
2. **With Claude**, attach the photos and your Excel file and send:

   ```
   Crop these box fronts, match them to the IDs in my Excel file and give me a ZIP with a folder named covers, with files like 001.webp.
   ```

   Then download the ZIP file and open it.
3. **With another AI**, do it yourself: put the photos in a folder named `covers` and rename each one with the ID of its game in the Excel file, in three digits: `001.jpg` for game 1. Use JPG or PNG photos.

*Result:* a folder `covers`, with files like `001.webp` or `001.jpg`.

### 5. Publish your games

1. Open https://github.com, click your picture, then your repositories, then `board-game-catalog`.
2. **Delete the sample covers** (only the first time): open `public`, then `covers`. Click **…** at the top right, **Delete directory**, **Commit changes**. *Commit* means save.
3. **Upload the Excel file**: from the main page open `data`, click **Add file → Upload files**, drag in your Excel file and click **Commit changes**. The name must be exactly `Giochi_in_scatola_FINALE.xlsx`.
4. **Upload the covers**, if you have them: from the main page open `public`, click **Add file → Upload files**, drag in the whole folder `covers` (max 100 files at a time) and click **Commit changes**.
5. Wait 2 minutes, then open your site and refresh the page.

*Result:* your games are online.

## After the first time

| To do | Mode A | Mode B |
|---|---|---|
| **Add games** | open the folder in the AI app and write *Follow skills/board-game-catalog-setup/SKILL.md in the folder board-game-catalog. Add these games and publish:* with names or photos | repeat steps 3, 4 and 5 with your last Excel file |
| **Fix a detail** | ask the AI | ask the AI, or edit the Excel file, then repeat step 5 |
| **Add a Quick Guide** | ask the AI, with the rulebook PDF | give the AI `SKILL.md`, your Excel file and the rulebook PDF, then repeat step 5 |

- **Favorites and plays**: on your site open a game, then click the heart or **Play it!** and type your password.
- **Install the app**: on Android, in Chrome, **⋮ → Add to home screen**. On Mac, in Safari, **File → Add to Dock**.
- **Change the password**: in Cloudflare open **Workers & Pages → board-game-catalog → Settings → Variables and Secrets** and edit `ADMIN_PASSWORD`.

## Troubleshooting

In mode A, tell the AI what you see: it checks and fixes it. In mode B:

| What you see | What to do |
|---|---|
| The site does not change | In Cloudflare open **Workers & Pages → board-game-catalog → Deployments** and the log of the latest build. Copy the lines under **ERRORS** to the AI, with `SKILL.md` and your Excel file, and ask for a corrected file. Your old site stays online meanwhile. |
| A cover shows only the title | The image is missing or its name is wrong: game 7 needs `007.webp`, `007.jpg` or `007.png`. |
| The AI cannot give you an Excel file | In Claude, check **Code execution and file creation** (step 1). In another AI, ask for the new rows as tables with the columns of the sheets `Giochi` and `Glossary`, then paste them into your Excel file. |
| "The password is not set up yet" | Add a secret named `ADMIN_PASSWORD`: see **Change the password** above. |
| "Too many attempts" | Wait 15 minutes, then type the password again. |
| No hearts and no "Play it!" | The database is not ready: send the AI the log of the latest build. |

## For developers

The site is plain HTML, CSS and JavaScript, with no framework. With mode B the site is rebuilt at every commit; an error in the data stops the build and the previous version stays online. The build reads the Excel file with `exceljs`; the API is a Cloudflare Worker with a D1 database.

| Path | Content |
|---|---|
| `data/` | catalog Excel: sheet `Giochi` (one row per game), sheet `Glossary` (definitions) and sheet `QuickGuide` (optional quick guides) |
| `templates/` | the same Excel file, empty, to start a catalog from scratch |
| `public/` | website: `index.html`, `css/`, `js/`, `fonts/`, `covers/` and `covers/thumbs/` (thumbnails are optional); app install: `manifest.webmanifest`, `sw.js`, `icons/` |
| `scripts/build-catalog.mjs` | Excel → `public/catalog.json` and `public/guides/<id>.json` (generated, not versioned), with validation. Prepares missing covers and thumbnails in `public/covers-auto/` |
| `src/worker.js` | API: `/api/state`, `/api/login`, `/api/favorite`, `/api/play`, `/api/play/undo` |
| `migrations/` | D1 tables |
| `skills/board-game-catalog-setup/` | instructions for AI agents: full setup, publishing and updates (mode A) |
| `skills/board-game-catalog-from-photos/` | AI instructions (also a Claude skill): photos → Excel and covers |
| `wrangler.jsonc`, `.dev.vars.example` | Cloudflare configuration; the password secret |

Run it locally with Node.js 22 or later:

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
