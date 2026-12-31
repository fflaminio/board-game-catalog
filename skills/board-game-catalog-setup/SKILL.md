---
name: board-game-catalog-setup
description: Set up, publish and update a Board Game Wall site for a beginner, from photos of their games. For AI agents that can run commands on the user's computer. The agent does the work and asks only for the approvals it needs.
---

# Board Game Wall: do it for the user

The user is a beginner. You do the work; they only choose, approve and log in. Write in their language, in short plain sentences, one question at a time. Never show commands unless they ask.

## Rules

- **Ask before**: installing software, publishing for the first time, replacing or deleting anything the user already has, spending anything. This project needs only free plans: never enter payment details or start a trial.
- **Passwords**: the user types them, never in the chat. Do not read, store or repeat them.
- **Logins**: open the page, let the user log in and approve, then continue.
- **Existing Cloudflare resources**: never overwrite or delete a Worker or database this setup did not create.
- **Check each phase** before the next. If something fails, find the cause and fix it; ask the user only if you cannot.
- **Usage limits**: work in batches of about 10 games and save the Excel after each one, so the work can restart from `catalog-progress.md`.

## 1. Prepare

1. Ask where the photos are, if you were not told. Work in a folder `board-game-catalog` inside the folder the user opened. Never move or change the photos.
2. If the folder already holds a catalog, go to **Update**.
3. Check Node.js (22 or later). If missing, ask for approval and install the LTS version from https://nodejs.org or the system package manager.
4. Download https://github.com/fflaminio/board-game-catalog/archive/refs/heads/main.zip and extract its content in the folder. Git is not needed. Run `npm ci`.
5. Remove the sample: copy `templates/Giochi_in_scatola_FINALE.xlsx` over `data/Giochi_in_scatola_FINALE.xlsx` and empty `public/covers/`. Run `npm run build`: it must end with `OK: 0 games`.
6. Create `catalog-progress.md`: phases done, photos done, open questions. Keep it updated.

## 2. Build the catalog

Follow `skills/board-game-catalog-from-photos/SKILL.md`, steps 1–6, on `data/` and `public/covers/`. **Approval 1**: the user confirms the list of games before you look up the data.

If a cover cannot be found or downloaded, crop it from a photo of the box front; otherwise leave it out: the site makes one with the title.

Then run `npm run build`, fix every error, start `npx wrangler dev` and open the local address. **Approval 2**: the user looks at the site and confirms it can be public. Stop the local server.

## 3. Publish

1. Ask the user to create a free account at https://dash.cloudflare.com/sign-up, or log in, and to confirm the email.
2. Run `npx wrangler login`: the user approves in the browser. Check with `npx wrangler whoami`.
3. Check that the names are free: `npx wrangler d1 list` must not show `board-game-db`, and `npx wrangler deployments list --name board-game-catalog` must find no Worker. If a name is taken, ask the user, then use a new one in `wrangler.jsonc` (`name`, `database_name`).
4. Run `npx wrangler d1 create board-game-db` and put the new ID in `database_id` in `wrangler.jsonc`, replacing the original one. Do not add a second database entry.
5. Run `npm run deploy`. If Cloudflare needs a `workers.dev` subdomain, the user chooses it in the dashboard, under **Workers & Pages**; then run it again.
6. Password for favorites and plays: open a terminal window for the user with `npx wrangler secret put ADMIN_PASSWORD`. They type it there (max 16 characters, not used elsewhere).
7. Open the `.workers.dev` address: the number of games must match the Excel. Ask the user to try the heart on one game.

## 4. Hand over

Tell the user, in a few lines: the site address, how many games, which values are estimated or missing, and that the folder `board-game-catalog` is their catalog. They must keep it and copy it to a safe place. To add games, they ask you again.

## Update

1. Copy the Excel to a backup outside `data/`. Read `catalog-progress.md`.
2. Add or fix the games with `skills/board-game-catalog-from-photos/SKILL.md`.
3. Run `npm run build`, show the changes, and after the user's approval run `npm run deploy`. Check the site.
