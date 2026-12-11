@AGENTS.md

# Team workflow

Two people work in this repo: Nick (owner, experienced) and Lawrence (new to coding).
Explain what you are doing in plain language, and avoid jargon without a one-line explanation.

## Rules for every change

- Never commit or push directly to `main`. Start each piece of work on a new branch
  from an up-to-date `main`: `git checkout main && git pull && git checkout -b <short-name>`.
- Before committing, run `npm run lint` and `npm run build`. Do not commit if either fails.
- Keep each branch to one small change. Push it and open a pull request with `gh pr create`.
- Nick reviews and merges pull requests. Do not merge your own.
- Never commit secrets. API keys go in `.env.local` (git-ignored) and in Vercel's
  environment variable settings, which Nick manages.

## Deployment

Vercel deploys `main` to the live site. The project is on Vercel's free plan with a private
repo, so only commits authored by Nick deploy. Lawrence's branches do not get preview links;
check work locally with `npm run dev` at http://localhost:3000.
