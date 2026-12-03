This is the front-end design for blackcat-adventures.com. My personal project for my professional DM, blogs, and the books I’m writing! (Currently a WIP)

The main issue this project is trying to solve is to allow me to have the freedom of design that Next.js and React offer, while allowing the site to be easy to update for non-technical users (mainly my wife :) ), while trying to keep things as cheap as possible.

The project consists of two sections:

**The front-end (this)**

This is a Next.js application, with as much content as possible coming from Apollo GraphQL endpoints served from the back-end. The front-end code is in TypeScript and, as much as possible, manually desing (I don’t oppose the use of libraries, but I enjoy the problem solving of designing UI elements and small pieces of functionality myself). The front-end uses html-react-parser to display the HTML coming from the back-end. html-react-parser does not sanitize HTML, so all CMS HTML goes through `parseCmsHtml` (`src/app/utils/htmlHandler.ts`), which removes scripts, event handlers and unsafe URLs. Apart from that, the typing for the back-end is automatically inferred through Apollo and uses a cache-first policy.

**Note:** If you check below, you will notice this project is build through a standalone command; this is again to keep cost low as the build command for Next.js is infamously ram heavy. The build is done locally and committed. A GitHub Actions workflow (`.github/workflows/deploy.yml`) type checks and test-builds the code on each push to `prod` (a release pull request from `main`), then pulls the committed build on the server and restarts pm2.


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

**Who merges:** tiny and small task pull requests, and a release's build pull request, go to a merging agent (Claude Opus), which is never the agent that worked on the change or verified it. It merges them into `main` with the `model-edwinb24` account, or leaves them to the developer to review and merge. The required check passes first. The developer merges medium and large tasks, any change to `.github/` or `.claude/settings*`, and every release pull request into `prod`.

1. Start a build branch from the latest `main` and build the standalone app:
   ```
   git checkout main && git pull --ff-only origin main && git checkout -b release/build-<release_date>
   yarn build:standalone
   ```
   Make sure to replace `<release_date>` with today's date, for example `2026-11-28`. The standalone build is saved to `.next/standalone/`, which is committed: the server runs it.

2. Commit only `.next/standalone/` (`git add -A -- .next/standalone`), push the branch, open a pull request into `main` and merge it. This doesn't deploy. If another pull request was merged into `main` after step 1, the build is out of date: start again at step 1. To release, open a pull request from `main` into `prod` on GitHub (**Pull requests → New pull request**, base `prod`, compare `main`) and merge it with **Create a merge commit**, never squash or rebase. The merge pushes to `prod`, and the GitHub Actions workflow checks the code, then deploys automatically. To deploy manually, merge the release pull request first, then run these commands on the server as the `deployer` user:

   ```
   cd /var/www/blackcat_adventures_front_end/
   git pull --ff-only origin prod
   rm -rf .next/standalone/.next/server/route-cache/
   ```
   
3. Run the application in port 3000 with pm2 so it remains alive even after the terminal is close
   ```
   pm2 restart blackcat-adventures
   ```

4. Verify the application is running successfully by checking the website.
