# Team workflow

Two people work in this repo: Nick (owner, experienced) and Lawrence (new to coding).
Explain what you are doing in plain language, and avoid jargon without a one-line explanation.

## How the app is built

- Plain HTML, CSS and JavaScript. The entry page is `index.html` at the top of the repo.
- No build step, no frameworks, no `npm install`. Anything added must run by opening
  the file in a browser.
- If a feature seems to need a framework, a database or a server, stop and tell the
  person to check with Nick first.

## Rules for every change

- Before starting work, get the latest version: `git pull`. Both people push to `main`,
  so stale copies cause conflicts.
- Keep each change small. Open `index.html` in a browser and check it works before committing.
- Commit with a short message that says what changed, then push to `main`.
- If `git pull` or `git push` reports a conflict, do not force anything. Explain the
  conflict in plain language and resolve it with the person. Never use `git push --force`.
- This repo is public. Never commit passwords, API keys, personal details or
  confidential course material.

## Deployment

Vercel deploys every push to `main` to the live site within about a minute.
