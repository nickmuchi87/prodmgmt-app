# Product Management course project

A Next.js + Tailwind web app, deployed on Vercel.

## One-time setup

1. Install [Node.js 22 LTS](https://nodejs.org), [Git](https://git-scm.com/downloads),
   the [GitHub CLI](https://cli.github.com) and [Claude Code](https://claude.com/claude-code).
2. Accept the GitHub invitation to this repo (check your email).
3. In a terminal:

   ```bash
   gh auth login
   gh repo clone nickmuchi87/prodmgmt-app
   cd prodmgmt-app
   npm install
   ```

## Every time you work

1. Open a terminal in the project folder and run `claude`.
2. Tell Claude what you want to change, in plain English. It follows the rules in
   `CLAUDE.md`: it makes a new branch, makes the change and checks that the app still builds.
3. See the result on your machine: run `npm run dev` and open http://localhost:3000.
4. When you are happy, ask Claude to "push this and open a pull request".
5. Nick reviews and merges it. The live site updates after the merge.

## Good to know

- You cannot break the live site: only merged pull requests reach it.
- If something looks wrong, paste the error to Claude and ask what it means.
- Never paste passwords or API keys into a file in this folder. Ask Nick where they go.
