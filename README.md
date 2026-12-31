# Board Game Wall from photos

Turn photos of your board games into your own online catalog. AI does most of the work, and everything runs on free plans.

**Live example:** https://board-game-catalog.fflaminio.workers.dev (site in English; the sample quick guides are in Italian)

![The wall of games with the analog filter panel](docs/images/wall-desktop.jpg)

## Which AI to use

There are two ways to build your catalog, both with AI:

- **Mode A. Automatic**: you install an app and the AI does the work on your computer. It stops only to ask for your approval, or to let you log in.
- **Mode B. Guided**: you install nothing. The AI writes the catalog in a chat and guides you, one click at a time.

| AI | Free plan | Mode A | Mode B |
|---|---|---|---|
| **Gemini** (Google) | yes, with a weekly limit in mode A | **best free choice**, with the Antigravity app | yes |
| **Claude** (Anthropic) | yes, with a limit every 5 hours and every week | only with a paid plan | **best free choice** |
| **ChatGPT** (OpenAI) | yes, but few files per day in chat | yes, with Codex in the desktop app | only for a few games: 3 files per day |

**Our advice**

- **Free**: Gemini in mode A. If you cannot or do not want to install apps, Claude in mode B.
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
- [Part 1. Prepare (everyone)](#part-1-prepare-everyone)
  - [Step 1. Photograph your games](#step-1-photograph-your-games)
  - [Step 2. Copy the photos to your computer](#step-2-copy-the-photos-to-your-computer)
  - [Step 3. Create your GitHub account](#step-3-create-your-github-account)
  - [Step 4. Make your own copy of the project (fork)](#step-4-make-your-own-copy-of-the-project-fork)
  - [Step 5. Create your Cloudflare account](#step-5-create-your-cloudflare-account)
- [Part 2, mode A: the AI does everything](#part-2-mode-a-the-ai-does-everything)
  - [A1. Install the app](#a1-install-the-app)
  - [A2. Show the app your photos](#a2-show-the-app-your-photos)
  - [A3. Give the AI its task](#a3-give-the-ai-its-task)
  - [A4. Answer the AI](#a4-answer-the-ai)
  - [A5. Open your site](#a5-open-your-site)
- [Part 2, mode B: the AI guides you](#part-2-mode-b-the-ai-guides-you)
  - [B1. Open the AI and ask it to be your guide](#b1-open-the-ai-and-ask-it-to-be-your-guide)
  - [B2. Create the database](#b2-create-the-database)
  - [B3. Connect your copy to the database](#b3-connect-your-copy-to-the-database)
  - [B4. Put the site online](#b4-put-the-site-online)
  - [B5. Set your site password](#b5-set-your-site-password)
  - [B6. Look at your site for the first time](#b6-look-at-your-site-for-the-first-time)
  - [B7. Download the files for the AI](#b7-download-the-files-for-the-ai)
  - [B8. Let the AI write your catalog](#b8-let-the-ai-write-your-catalog)
  - [B9. Prepare the covers](#b9-prepare-the-covers)
  - [B10. Put your games on the site](#b10-put-your-games-on-the-site)
- [After the first time](#after-the-first-time)
  - [Add new games](#add-new-games)
  - [Correct a mistake](#correct-a-mistake)
  - [Add a Quick Guide to a game](#add-a-quick-guide-to-a-game)
  - [Use your site](#use-your-site)
- [If something goes wrong](#if-something-goes-wrong)
- [For developers](#for-developers)
- [Data, images and credits](#data-images-and-credits)
- [License](#license)

## Before you start

This guide is for people who have never done anything like this. Follow the steps in order and do not skip any. After each step you find **You should see**: if you see something different, stop and look at [If something goes wrong](#if-something-goes-wrong).

**What you will do:** make your own copy of this project, let the AI fill it with your games, and put it online at your own address.

**What you need**

- a computer, Windows or Mac, connected to the internet;
- a phone or camera to photograph your games;
- an email address that you can open on the computer;
- about one or two hours for the first setup. The AI then needs more time to add many games.

**What it costs:** nothing, with the free plans. If a page offers you a paid plan or asks for a credit card, close that offer: you do not need it.

**Who can see your site:** everyone who has the address. Your copy of the project is public too. Your photos of the shelves stay on your computer and with the AI you give them to.

**Words you will meet**

| Word | What it means |
|---|---|
| **GitHub** | a website that keeps the files of your project |
| **Repository** | the online folder on GitHub that contains those files |
| **Fork** | your own copy of someone else's repository. You can change it freely: the original does not change |
| **Commit** | save a change on GitHub |
| **Cloudflare** | the service that puts your site online |
| **Worker** | the name Cloudflare uses for your site |
| **Deploy** | publish the site |
| **Browser** | the program you use to visit websites, like Chrome, Edge or Safari |

## Part 1. Prepare (everyone)

### Step 1. Photograph your games

1. Stand straight in front of the shelf, with good light and no reflections.
2. Take one photo for every 10 games or so. On the photo you must be able to read the titles.
3. Take a closer photo of small boxes, or boxes with small titles.
4. If you want the real covers on your site, also photograph the front of each box, one box per photo. You can skip this: a game without an image gets a simple cover with its title.

**You should have:** some photos on your phone in which you can read every title.

### Step 2. Copy the photos to your computer

1. On the computer, open the **Desktop**, the screen you see when all windows are closed.
2. Create a new folder:
   - Windows: right-click on an empty area, then **New**, then **Folder**;
   - Mac: hold the **Control** key and click on an empty area, then **New Folder**.
3. Type the name `my-games` and press **Enter**.
4. Move the photos from the phone to this folder. If you do not know how, send them to yourself by email, open the email on the computer, download the photos and drag them into the folder.

If the photos come from an iPhone and their name ends in `.heic`, change the format before you take them: on the iPhone open **Settings → Camera → Formats** and choose **Most Compatible**.

**You should see:** on the Desktop, a folder `my-games` with your photos inside.

### Step 3. Create your GitHub account

1. Open https://github.com/signup in your browser.
2. Type your email, a new password and a username. The username is public and becomes part of the address of your project.
3. GitHub sends you an email with a code. Type the code on the page.
4. If GitHub asks you to choose a plan, choose the free one.

**You should see:** the GitHub home page, with your round picture at the top right.

### Step 4. Make your own copy of the project (fork)

1. In the same browser, open https://github.com/fflaminio/board-game-catalog
2. At the top right, click **Fork**.
3. A page called **Create a new fork** opens. Do not change anything.
4. Click the green button **Create fork** and wait a few seconds.

**You should see:** a page that looks the same, but at the top left there is *your* username, followed by `board-game-catalog`. This is **your repository**. Save this page in your bookmarks: you will come back here.

### Step 5. Create your Cloudflare account

1. Open https://dash.cloudflare.com/sign-up
2. Type your email and a new password, then confirm.
3. Open the email that Cloudflare sends you and click the link in it to confirm your address.
4. If Cloudflare asks you to add a website or a domain, skip it: you do not need one.

**You should see:** the Cloudflare page with a menu on the left. Now choose your mode: go to [Part 2, mode A](#part-2-mode-a-the-ai-does-everything) or to [Part 2, mode B](#part-2-mode-b-the-ai-guides-you).

## Part 2, mode A: the AI does everything

You install an app on your computer. In the app you write to an AI, as in a chat. The difference is that this AI can also work on your computer: it opens your photos, writes the catalog and publishes the site. Before important actions it asks for your permission.

### A1. Install the app

These are the steps for **Gemini**, our free choice. Its app is called **Google Antigravity**.

1. Open https://antigravity.google/download/
2. Click the download button for your computer, Windows or Mac.
3. When the download ends, open the file from your **Downloads** folder:
   - Windows: double-click the file and follow the installation, always with the suggested choices;
   - Mac: double-click the file, then drag the **Antigravity** icon onto the **Applications** folder.
4. Open Antigravity: on Windows from the **Start** menu, on a Mac from **Applications**.
5. Click **Continue with Google**. Your browser opens: choose your personal Google account and confirm.
6. If the browser asks, click **Open Antigravity**.
7. If the app asks what describes your work, click **Skip**. Then read and accept the terms.

**You should see:** the Antigravity window, with a menu on the left and a box to write in.

<details>
<summary><b>I use ChatGPT instead</b></summary>

1. Open https://learn.chatgpt.com/codex/app and download the ChatGPT desktop app. On Windows it opens the Microsoft Store: click **Get** or **Install**.
2. Open the app and log in with your ChatGPT account. The free plan is enough to start.
3. In the menu with the name **ChatGPT**, choose **Codex**. Codex is the part of ChatGPT that can work on your computer.
4. Click **Add new project** and choose the folder `my-games` on your Desktop.
5. In the permissions menu near the message box, choose **Ask for approval**.
6. Go to [A3](#a3-give-the-ai-its-task).

</details>

<details>
<summary><b>I use Claude instead (paid plan)</b></summary>

1. Open https://claude.com/download and download the app for your computer.
2. Open the downloaded file and follow the installation. Then open **Claude** and log in.
3. At the top of the menu on the left, click **Code**. Code is the part of Claude that can work on your computer. If the app asks you to upgrade, your plan is free: use Gemini, or mode B.
4. Under the message box, click the first control and choose the first entry under **Local**. It means "on this computer".
5. Click the folder control next to it, then **Open folder…**, and choose the folder `my-games` on your Desktop.
6. In the same row, set the permissions to **Manual**: Claude asks you before each action.
7. Go to [A3](#a3-give-the-ai-its-task).

</details>

### A2. Show the app your photos

The AI can only work in the folder that you choose. You now choose `my-games`.

1. In the menu on the left, next to **Projects**, click the icon of a folder with a plus: **Create New Project**.
2. Click **Add Folder**. A window with the folders of your computer opens.
3. Click **Desktop**, then click the folder `my-games` once to select it, and confirm.
4. Click **Next**, if you see it, then **Create**.
5. Near the message box there is a menu for the permissions. Leave it on **Default**: do not choose **Auto**, so the AI asks before important actions.

**You should see:** `my-games` in the list of projects on the left.

### A3. Give the AI its task

1. Move the mouse over the grey box below and click the copy icon at its right:

   ```
   Read https://raw.githubusercontent.com/fflaminio/board-game-catalog/main/skills/board-game-catalog-setup/SKILL.md and follow it. Build and publish my board game catalog from the photos in this folder. I already have a GitHub account with my fork of board-game-catalog, and a Cloudflare account. I am a beginner: do everything yourself, explain each request in simple words, and ask me only for the approvals you need.
   ```

2. Go back to the app and click in the message box.
3. Paste the text: **Ctrl + V** on Windows, **Command + V** on a Mac.
4. If you want the AI to use another language, add for example: *Speak to me in Italian.*
5. Press **Enter**.

**You should see:** the AI starts to write what it is doing. Leave the computer on and the app open.

### A4. Answer the AI

The AI works alone and stops when it needs you. It may ask in a different order. These are the requests to expect:

| The AI asks | Why | What you do |
|---|---|---|
| to run a command, or read a page | it works through commands; you do not have to understand them | approve, if it is about your catalog. If you have a doubt, ask *What does this do?* before you approve |
| to install **Node.js**, **Git** and **GitHub CLI** | three free programs: the first builds the site, the others save your files on GitHub | approve. Windows or Mac may ask for confirmation, or for the password of your computer |
| to log in to **GitHub** | to save the catalog in your repository | a page opens in the browser. Type the short code that the AI shows you, then click the green button to authorize |
| if the **list of games** is correct | some titles are hard to read | read the list, write what is wrong or missing, then write *OK* |
| to look at the **preview** of the site | to check it before others can see it | open the address it gives you, look at some games, then write *OK* or what to change |
| to log in to **Cloudflare** | to publish the site | a page opens in the browser. Log in and click **Allow** |
| to choose a **`workers.dev` name** | it becomes part of the address of your site | choose a short name, without spaces |
| to type a **site password** | only you can mark favorites and record plays | invent a new one, at most 16 characters, and write it on paper. Type it in the window that the AI opens, not in the chat. While you type you may see nothing: it is normal. Press **Enter** |

The AI never needs your GitHub, Cloudflare or email passwords, or a credit card. Type passwords only on the pages of those services, never in the chat.

### A5. Open your site

1. At the end the AI gives you an address that ends in `.workers.dev`. Click it.
2. Save the page in your bookmarks.
3. Click a game, then click the heart and type your site password.

**You should see:** the wall with your games, and a heart on your favorite. Your catalog is online: you can send the address to your friends.

**If the AI stops because you reached the limit of your plan:** nothing is lost. Close the app and wait until the time it shows. Then open the app again, click `my-games` on the left, and send: *Continue my board game catalog from the file catalog-progress.md.*

**Do not delete the folder `my-games`:** the AI uses it when you add new games. A copy of your catalog is also in your repository on GitHub.

Now go to [After the first time](#after-the-first-time).

## Part 2, mode B: the AI guides you

You do not install anything: you work on websites. The AI writes the catalog and answers your questions; you do the clicks.

### B1. Open the AI and ask it to be your guide

These are the steps for **Claude**, our free choice for this mode. With **Gemini** open https://gemini.google.com, log in with your Google account and start from point 5.

1. Open https://claude.ai and create a free account with your email or your Google account.
2. Click your name at the bottom left, then **Settings**.
3. Click **Capabilities** and turn on **Code execution and file creation**. It may be called **Create and edit files**. Claude needs it to write the Excel file.
4. Go back and click **New chat**.
5. Copy this text, paste it in the chat and press **Enter**:

   ```
   Be my guide for mode B of this page: https://github.com/fflaminio/board-game-catalog. I am a beginner and I have finished Part 1. Read the page, then give me one small step at a time, starting from B2. Tell me what to click and what I should see, and wait until I write "done". If I send you a screenshot, tell me what to do on it.
   ```

**You should see:** the AI answers with the first thing to do. You can follow the AI, or read the steps below and ask the AI only when you have a doubt.

To make a screenshot: on Windows press **Windows + Shift + S**, on a Mac **Shift + Command + 4**, then draw a rectangle with the mouse. On Windows, paste it in the chat with **Ctrl + V**. On a Mac it appears on the Desktop: drag it into the chat. Never send screenshots that show passwords.

### B2. Create the database

The database is a small archive on Cloudflare. It remembers your favorites and the games you play.

1. Open https://dash.cloudflare.com and log in.
2. In the menu on the left, click **Storage & databases**, then **D1 SQL database**. It may be called **D1 SQLite Database**.
3. Click **Create Database**.
4. As name, type exactly `board-game-db`. Do not change anything else and click **Create**.
5. Click **Console**. You see an empty area where you can write.
6. Open a new browser tab with your repository on GitHub (your bookmark of step 4).
7. In the list of files, click the folder `migrations`, then the file `0001_init.sql`.
8. Above the text, at the right, click the icon with two small squares. It copies all the text.
9. Go back to the Cloudflare tab, click in the empty area and paste the text: **Ctrl + V** on Windows, **Command + V** on a Mac.
10. Click **Execute**.

**You should see:** under **Tables**, the names `favorites`, `plays` and `login_fail`.

### B3. Connect your copy to the database

Each database has a code, called **Database ID**. You write yours in your repository, so the site knows which database to use.

1. On the Cloudflare page of the database, find **Database ID**: a long code with letters, numbers and dashes. Click the copy icon next to it.
2. Go to the GitHub tab. Click `board-game-catalog` at the top of the page to return to the list of files.
3. Click the file `wrangler.jsonc`.
4. At the top right of the text, click the pencil icon. Now you can write in the file.
5. Find the line that begins with `"database_id":`. After it there is a code between quotes.
6. Delete only the code between the quotes, and paste yours. The quotes and the comma must stay. It must look like this, with your code:

   ```
   "database_id": "12345678-abcd-1234-abcd-1234567890ab",
   ```

7. Click the green button **Commit changes…** at the top right. A window opens: click **Commit changes** again.

**You should see:** the file with your code in it.

### B4. Put the site online

1. Go to the Cloudflare tab. In the menu on the left, click **Workers & Pages**.
2. Click **Create application**.
3. Click **GitHub**. If you do not see it, first click **Import a repository**.
4. A GitHub page opens and asks if Cloudflare can access your repositories. Choose **Only select repositories**, select `board-game-catalog`, and click the green button.
5. Back on Cloudflare, click your repository `board-game-catalog`.
6. A page with some boxes opens. Check these three, and correct them if they are different:

   | Box | What it must contain |
   |---|---|
   | **Project name** | `board-game-catalog` |
   | **Build command** | `npm run build` |
   | **Deploy command** | `npx wrangler deploy` |

7. Do not change the other boxes. Click **Save and Deploy**. It may be called only **Deploy**.
8. If Cloudflare asks for a `workers.dev` name, type a short name without spaces: it becomes part of the address of your site.
9. Wait 2 or 3 minutes, without closing the page.

**You should see:** a message that says that the deployment succeeded.

### B5. Set your site password

With this password only you can mark favorites and record plays.

1. In Cloudflare, click **Workers & Pages** in the menu on the left, then click `board-game-catalog`.
2. Click **Settings**.
3. Find **Variables and Secrets** and click **Add**.
4. In **Type**, choose **Secret**.
5. In the box for the name, type exactly `ADMIN_PASSWORD`, all in capital letters.
6. In the box for the value, invent a new password of at most 16 characters. Write it on paper: Cloudflare will not show it again.
7. Click **Deploy**.

**You should see:** `ADMIN_PASSWORD` in the list, with its value hidden.

### B6. Look at your site for the first time

1. On the same page, find the address that ends in `.workers.dev` and click it.
2. Save the page in your bookmarks.

**You should see:** a wall full of games. They are not yours: they are the example. In the next steps you replace them.

### B7. Download the files for the AI

1. Open your repository on GitHub.
2. Click the green button **Code**, then **Download ZIP**. A ZIP is a single file that contains many files.
3. Open the **Downloads** folder of your computer and find `board-game-catalog-main`.
4. Open it:
   - Windows: right-click it, then **Extract All**, then **Extract**;
   - Mac: double-click it.

**You should see:** a folder that contains, among others, the folders `data`, `public`, `skills` and `templates`.

### B8. Let the AI write your catalog

Your catalog is an Excel file with one row for each game. The AI writes it from your photos. You do not need Excel on your computer.

**The first photo**

1. In the AI, start a **new chat**.
2. Drag these three files from your computer into the chat:
   - the file `SKILL.md`: in the folder of B7 open `skills`, then `board-game-catalog-from-photos`. It explains the work to the AI;
   - the file `Giochi_in_scatola_FINALE.xlsx`: in the folder of B7 open `templates`. It is the empty catalog;
   - one of your photos, from the folder `my-games`.
3. Copy this text, paste it in the chat and press **Enter**:

   ```
   Follow the instructions in SKILL.md. Add the games in this photo to my catalog, then give me the updated Excel file to download.
   ```

4. The AI shows you the games it found. Read the list, write what is wrong, and answer its questions.
5. When the AI gives you the Excel file, click it and download it.
6. Move the file from **Downloads** to the folder `my-games`. Check its name: it must be `Giochi_in_scatola_FINALE.xlsx`. If it is different, right-click it and rename it.

**You should have:** in the folder `my-games`, the Excel file with the games of the first photo.

**The other photos**

1. Start a **new chat** for each photo: long chats use up the free plan faster.
2. Drag in the same `SKILL.md`, the next photo and **the Excel file that is in `my-games`**. Do not use the empty one again, or you start from zero.
3. Send the same text as before.
4. Download the new Excel file and put it in `my-games`, in place of the old one.

If the AI says that you reached the limit, wait until the time it shows and continue with the next photo. You can also go on now with a few games, and add the others another day.

### B9. Prepare the covers

Skip this step if you did not photograph the fronts of the boxes: your games get a simple cover with the title.

1. In the AI, start a new chat. Drag in the Excel file from `my-games` and up to 10 photos of box fronts.
2. Copy this text, paste it and press **Enter**:

   ```
   Match each box front to its game in my Excel file. Crop each photo to the box front. Give me a ZIP file that contains a folder named covers, with one image per game, named with the game ID in three digits, like 001.webp.
   ```

3. Download the ZIP file, open it as in B7, and move the folder `covers` into `my-games`.
4. If you have more photos, repeat, and put the new images in the same folder `covers`.

**If the AI cannot make the ZIP file**, do it yourself:

1. In `my-games`, create a folder named `covers` and put the photos of the box fronts in it.
2. Ask the AI: *Which ID does each game have in my Excel file?*
3. Rename each photo with the ID of its game, always with three digits: `001` for game 1, `012` for game 12. If you see `.jpg` at the end of the name, leave it there.

**You should see:** in `my-games`, a folder `covers` with images named `001`, `002`, and so on.

### B10. Put your games on the site

**First, delete the example covers.** You do this only once.

1. Open your repository on GitHub.
2. In the list of files, click the folder `public`, then the folder `covers`.
3. At the top right, click the button with three dots **…**, then **Delete directory**.
4. Click the green button **Commit changes…**, then **Commit changes** again.

**Then, upload your Excel file.**

1. Click `board-game-catalog` at the top of the page to return to the list of files.
2. Click the folder `data`.
3. At the top right, click **Add file**, then **Upload files**.
4. From your computer, drag the file `Giochi_in_scatola_FINALE.xlsx` from the folder `my-games` onto the page.
5. Wait until the name of the file appears on the page.
6. At the bottom, click the green button **Commit changes**. Your file replaces the example, because it has the same name.

**Then, upload your covers**, if you prepared them.

1. Click `board-game-catalog` at the top to return to the list of files.
2. Click the folder `public`. Do not open other folders in it.
3. Click **Add file**, then **Upload files**.
4. Drag the whole folder `covers` from `my-games` onto the page. GitHub accepts at most 100 files at a time: if you have more, upload them in two or more rounds, always inside a folder named `covers`.
5. Wait until all the names appear, then click **Commit changes** at the bottom.

**Finally, look at the result.**

1. Wait 2 or 3 minutes: Cloudflare notices the change and publishes the site again by itself.
2. Open your site from the bookmarks and refresh the page.

**You should see:** the wall with your games. Your catalog is online: you can send the address to your friends.

## After the first time

### Add new games

**Mode A**

1. Put the photos of the new games in the folder `my-games`.
2. Open the app and click `my-games` in the list on the left.
3. Copy, paste and send:

   ```
   Read board-game-catalog/skills/board-game-catalog-setup/SKILL.md and follow the section Update. Add the new games in the photos I just put in this folder. Show me the changes before you publish them.
   ```

You can also write the names of the games instead of taking photos.

**Mode B**

1. Repeat B8, with the Excel file in `my-games` and the photo or the names of the new games.
2. Repeat B9 if you want their covers. Put only the new images in the folder `covers`.
3. Repeat B10, but do **not** delete the covers this time.

### Correct a mistake

- **Mode A**: tell the AI in the app what is wrong, for example *Game 12 is for 2 to 4 players*.
- **Mode B**: start a new chat with `SKILL.md` and your Excel file, and write what is wrong. Download the new file and upload it as in B10.

### Add a Quick Guide to a game

A Quick Guide helps you prepare the game on the table and remember the rules.

1. Download the rulebook in PDF format from the publisher's website.
2. Give it to the AI and write: *Write the Quick Guide of this game from this rulebook, following SKILL.md.* In mode A put the PDF in `my-games`. In mode B attach it to a new chat, with `SKILL.md` and your Excel file, then upload the new Excel file as in B10.

### Use your site

- **Favorites**: click a game, then the heart. The first time, the site asks for your site password.
- **Record a game night**: click a game, then **Play it!** If you clicked by mistake, click **Undo** within 10 seconds.
- **Put the site on your phone like an app**: on Android open it with Chrome, then tap the three dots and **Add to home screen**.
- **Change the site password**: in Cloudflare open **Workers & Pages**, then your site, then **Settings**, then **Variables and Secrets**. Edit `ADMIN_PASSWORD` and click **Deploy**.

## If something goes wrong

**First, always ask the AI.** Send it a screenshot, or copy the message you see, and write: *I am at step B4 of the guide and I see this. What do I do?* Put the number of your step. In mode A the AI can also check and repair by itself.

| What you see | What to do |
|---|---|
| The page looks different from the guide | Websites change often. Look for a button with a similar name, or send a screenshot to the AI. |
| In B4 the site is not published | Open the log of the build and copy the red lines to the AI. Most often the code in B3 is not correct, or the project name is not `board-game-catalog`. |
| Your games do not appear | Wait 5 minutes and refresh the page. If nothing changes, in Cloudflare open **Workers & Pages**, your site, then **Deployments**, and open the log of the latest build. Copy the lines under **ERRORS** to the AI with `SKILL.md` and your Excel file, and ask for a corrected file. Until then, the previous version of the site stays online. |
| The site still shows the example games | The Excel file is not in the folder `data`, or its name is not exactly `Giochi_in_scatola_FINALE.xlsx`. Repeat B10. |
| A game has the cover of another game | The example covers are still there, or the image has the wrong number. Repeat the first part of B10, then upload your covers again. |
| A cover shows only the title | The image is missing or its name is not the ID in three digits, like `007`. |
| The AI does not give you an Excel file | In Claude, check point 3 of B1. In another AI write: *Give me the new rows as tables, with the columns of the sheets Giochi and Glossary.* Then open your Excel file with Google Sheets, paste the rows, and download it in Excel format. |
| "The password is not set up yet" | Repeat B5. |
| "Too many attempts" | You typed a wrong password 5 times. Wait 15 minutes. |
| There are no hearts and no **Play it!** | The database is not connected. Repeat B2 and B3. |

## For developers

The site is plain HTML, CSS and JavaScript, with no framework. In mode A the site is published with `npm run deploy`; in mode B Cloudflare rebuilds it at every commit. An error in the data stops the build and the previous version stays online. The build reads the Excel file with `exceljs`; the API is a Cloudflare Worker with a D1 database.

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
