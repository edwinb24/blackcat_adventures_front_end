This is the front-end design for blackcat-adventures.com. My personal project for my professional DM, blogs, and the books I’m writing! (Currently a WIP)

The main issue this project is trying to solve is to allow me to have the freedom of design that Next.js and React offer, while allowing the site to be easy to update for non-technical users (mainly my wife :) ), while trying to keep things as cheap as possible.

The project consists of two sections:

**The front-end (this)**

This is a Next.js application, with as much content as possible coming from Apollo GraphQL endpoints served from the back-end. The front-end code is in TypeScript and, as much as possible, manually desing (I don’t oppose the use of libraries, but I enjoy the problem solving of designing UI elements and small pieces of functionality myself). The front-end uses html-react-parser to display the HTML coming from the back-end. html-react-parser does not sanitize HTML, so all CMS HTML goes through `parseCmsHtml` (`src/app/utils/htmlHandler.ts`), which removes scripts, event handlers and unsafe URLs. Apart from that, the typing for the back-end is automatically inferred through Apollo and uses a cache-first policy.

**Note:** If you check below, you will notice this project is build through a standalone command; this is again to keep cost low as the build command for Next.js is infamously ram heavy. The build is done locally and committed. A GitHub Actions workflow (`.github/workflows/deploy.yml`) type checks and test-builds the code on each push to `prod` (a release pull request), then pulls the committed build on the server and restarts pm2.


**The back-end (a headless WordPress API)**

The WordPress design in the back-end utilize WPGraphQL to convert Wordpress into a GraphQL interface that is able to make graph API calls, instead of REST calls. It also utilise ACF (Advanced Custom Fields) expose through the graphical interface to provide more back-end customization. The database for the CMS is a traditional MySQL manage through PHPMyAdmin.

To help keep costs down, both the Headless WordPress and the Next.js application share the same server. An Ubuntu machine in New York using Apache and a reverse proxy to run the Next.js site. If you take a look, you might notice that blackcat-adventures.com is currently down. This is because I'm currently testing how many resources the application can get away with using, since Node (and especially Next.js) uses way higher on a site than a static website, and again one of the objectives is trying to keep costs as low as possible. The Node command keeps on running through the use of pm2.

If you are curious about my other projects, you can take a look at my personal website: [edwinbroce.com](https://edwinbroce.com) (GitHub: [github.com/edwinb24/edb24-pwa-theme](https://github.com/edwinb24/edb24-pwa-theme)).

## Getting Started

First, install dependencies by running `yarn`
**Note: this application runs Yarn commands, running npm commands can result on build errors or two lock files**

Run the dev environment:

```
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `src/app/page.tsx`. The page auto-updates as you edit the file.

### Environment variables

Put these values in a `.env` file in the root directory (the file is ignored by git):

| Variable | Required | Use |
| --- | --- | --- |
| `NEXT_PUBLIC_W3FORMS_ACCESS_KEY` | Yes | Web3Forms key for the Contact Us form. It is a public key, inlined into the browser bundle at build time. |
| `GRAPHQL_URL` | No | GraphQL endpoint of the CMS. The default is `https://cms.blackcat-adventures.com/graphql`. |

In production, the values that the server reads are in `/var/www/.env` on the server, outside the repository. Each deploy copies that file to `.next/standalone/.env`, because Next.js reads `.env` from the folder of `server.js` when the app starts. So:

- A change to `/var/www/.env` has no effect until the next deploy, or until you copy the file and restart pm2 by hand (steps 6 and 7 of the deploy section).
- `NEXT_PUBLIC_` values don't come from that file. The build copies them into the browser code, so they must be in the `.env` of the computer that runs `yarn build:standalone`.
- A new server-only variable must be in `/var/www/.env` before the release that needs it.
- A variable that pm2 already has for the app wins over the same variable in the file, because Next.js never overrides an existing one.

### Useful commands

| Command | Use |
| --- | --- |
| `yarn typecheck` | Type check the code (`tsc --noEmit`). |
| `yarn codegen` | Generate the GraphQL types after you change a query. |
| `yarn lint` | Run ESLint. |

See `CHANGES_LOG.md` for the list of changes from the code audit.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Digital Ocean with Apache

Task pull requests into `main` carry source changes only. A release builds the app **once**, from the latest `main`, so the build always matches the code being released.

**Who merges:** tiny and small task pull requests go to a merging agent (Claude Opus), which is never the agent that worked on the change or verified it. It merges them into `main` with the `model-edwinb24` account, or makes the task medium, so that the developer reviews and merges it. The required check passes first. The developer merges medium and large tasks, any change to `.github/`, a `CLAUDE.md`, an `AGENTS.md`, `.claude/`, `.codex/` or `.agents/`, and every release pull request into `prod`.

1. Start a release branch from the latest `main`, and merge `prod` into it so that the release pull request has no conflict:
   ```
   git fetch origin && git checkout -b release/<release_date> --no-track origin/main && git merge --no-edit origin/prod
   git diff --quiet origin/main HEAD -- ':/' ':(top,exclude).next/standalone' && echo CLEAN
   ```
   Make sure to replace `<release_date>` with today's date, for example `2026-12-03`. The last command must print `CLEAN`. If it doesn't, or the merge has a conflict, `prod` has a change that `main` doesn't have: put that change into `main` with a task pull request first, then start again.
2. Check that the contact form key is in `.env`. This command must print `1`; otherwise stop, because the contact form in the build can't send:
   ```
   grep -c '^NEXT_PUBLIC_W3FORMS_ACCESS_KEY=.' .env
   ```
   Then build the standalone app:
   ```
   yarn build:standalone
   ```
3. Test the build: start `node server.js` from `.next/standalone` and check the main pages on http://localhost:3000. Stop the server.
4. Commit **only the `.next/standalone` folder** and push the branch:
   ```
   git add -A .next/standalone
   git commit -m "Standalone build for the <release_date> release"
   git push -u origin release/<release_date>
   ```
   Make sure to replace `<release_date>` with the same date as in step 1. `-A` also stages the build files that the new build deleted. The build goes into `prod` only, so `main` keeps an older `.next/standalone`.

   > **CAUTION:** The deploy uses the committed `.next/standalone` folder as it is. Without a new build, the old build goes to production again.

5. Open the release pull request from the release branch into `prod`:
   ```
   gh pr create --base prod --head release/<release_date> --title "Release <release_date>" --body "Release main to prod"
   ```
   Make sure to replace `<release_date>` with the same date as in step 1. On GitHub, the comparison `main...release/<release_date>` must show only `.next/standalone`.
6. Merge it with **Create a merge commit**, never squash or rebase. GitHub shows it as blocked by "Prod Owner Only", so tick the bypass option. The merge pushes to `prod`, and the GitHub Actions workflow checks the code, then deploys automatically: it pulls the build, copies `/var/www/.env` into it, clears the route cache and restarts pm2. It stops before the pull when `/var/www/.env` is missing, empty or not readable. To deploy manually, merge the release pull request first, then run these commands on the server as the `deployer` user:

   ```
   cd /var/www/blackcat_adventures_front_end/ \
     && test -f /var/www/.env && test -r /var/www/.env \
     && test -s /var/www/.env \
     && git pull --ff-only origin prod \
     && install -m 600 /var/www/.env .next/standalone/.env \
     && rm -rf .next/standalone/.next/server/route-cache/
   ```
   
7. Run the application in port 3000 with pm2 so it remains alive even after the terminal is close
   ```
   pm2 restart blackcat-adventures
   ```

8. Verify the application on https://blackcat-adventures.com: `/`, `/about-us`, `/contact-us`, `/dming-services`, `/module`, one module page and `/organized-events` open without an error message, and a module page that doesn't exist returns 404.
