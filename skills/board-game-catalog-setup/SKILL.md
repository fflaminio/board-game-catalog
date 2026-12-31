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

The user should already have a GitHub account with a fork of `fflaminio/board-game-catalog`, and a Cloudflare account. If something is missing, guide them through Part 1 of https://github.com/fflaminio/board-game-catalog.

1. Find the photos in the folder the user opened. Never move or change them, and never put them in the repository, which is public.
2. If the folder already holds a `board-game-catalog` with a catalog in progress, continue from `catalog-progress.md`, or go to **Update**.
3. Check Node.js (22 or later), Git and GitHub CLI (`gh`). For each missing one, say in one sentence what it is for, ask for approval and install it with the system package manager or from its official site (https://nodejs.org, https://git-scm.com, https://cli.github.com).
4. Log in to GitHub with `gh auth login --hostname github.com --git-protocol https --web`: show the user the one-time code and wait while they approve in the browser. Then run `gh auth setup-git`.
5. Check the fork with `gh repo view <username>/board-game-catalog --json isFork,parent`. If it does not exist, ask for approval and run `gh repo fork fflaminio/board-game-catalog --clone=false`. Clone the fork into `board-game-catalog`, inside the folder the user opened. Never push to `fflaminio/board-game-catalog`, unless that is the user's own account.
6. In the clone set `user.name` to the GitHub username and `user.email` to `<id>+<username>@users.noreply.github.com` (the ID comes from `gh api user`), so the user's email stays private.
7. Run `npm ci`. If `data/` still holds the sample, remove it: copy `templates/Giochi_in_scatola_FINALE.xlsx` over `data/Giochi_in_scatola_FINALE.xlsx` and empty `public/covers/`. Run `npm run build`: it must end with `OK: 0 games`.
8. Create `catalog-progress.md` in the folder the user opened, outside the clone: phases done, photos done, open questions. Keep it updated.

## 2. Build the catalog

Follow `skills/board-game-catalog-from-photos/SKILL.md`, steps 1–6, on `data/` and `public/covers/`. **Approval 1**: the user confirms the list of games before you look up the data.

If a cover cannot be found or downloaded, crop it from a photo of the box front; otherwise leave it out: the site makes one with the title.

Then run `npm run build`, fix every error, start `npx wrangler dev` and open the local address. **Approval 2**: the user looks at the site and confirms it can be public. Stop the local server.

## 3. Publish

1. Commit the catalog and push it to `main` of the fork.
2. Run `npx wrangler login`: the user approves in the browser. Check with `npx wrangler whoami`.
3. Check that the names are free: `npx wrangler d1 list` must not show `board-game-db`, and `npx wrangler deployments list --name board-game-catalog` must find no Worker. If a name is taken, ask the user, then use a new one in `wrangler.jsonc` (`name`, `database_name`).
4. Run `npx wrangler d1 create board-game-db` and put the new ID in `database_id` in `wrangler.jsonc`, replacing the original one. Do not add a second database entry.
5. Run `npm run deploy`. If Cloudflare needs a `workers.dev` subdomain, the user chooses it in the dashboard, under **Workers & Pages**; then run it again.
6. Password for favorites and plays: open a terminal window for the user with `npx wrangler secret put ADMIN_PASSWORD`. They type it there (max 16 characters, not used elsewhere).
7. Commit and push the change to `wrangler.jsonc`.
8. Open the `.workers.dev` address: the number of games must match the Excel. Ask the user to try the heart on one game.

## 4. Hand over

Tell the user, in a few lines: the site address, how many games, which values are estimated or missing, and that their catalog is saved in their GitHub repository and in the folder `board-game-catalog`. To add games, they ask you again.

## Update

1. Run `git pull` in the clone. Copy the Excel to a backup outside the clone. Read `catalog-progress.md`.
2. Add or fix the games with `skills/board-game-catalog-from-photos/SKILL.md`.
3. Run `npm run build`, show the changes, and after the user's approval commit, push to `main` of the fork and run `npm run deploy`. Check the site.
