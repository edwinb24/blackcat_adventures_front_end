---
name: prepare-release
description: Prepares a Black Cat Adventures release from the latest main. Runs the checks, builds the committed standalone output once with yarn build:standalone, smoke-tests and screenshots the build locally, and commits only the build on a release/build-<date> branch for a pull request into main, before the release pull request from main into prod. Use when the user asks to prepare a release or a deploy, or to get the site ready to go live.
---

# Prepare a release

The server runs the committed `.next/standalone/`. On every push to `prod`, GitHub Actions (`.github/workflows/deploy.yml`) type checks and test-builds the code, then the server runs `git pull --ff-only origin prod`, clears its route cache and restarts the app with pm2. Pushing `main` never deploys. So a release builds **once**, from the latest `main`: the source changes are already in `main` through their task pull requests, and this skill adds one fresh `yarn build:standalone`, merged into `main` through its own pull request. Then a release pull request from `main` into `prod` deploys it. This is the workspace's standard release procedure, with this site's own checks. **You push the build branch and open the pull requests. The `merging-agent` merges the build pull request into `main`, and the user merges the release pull request into `prod`.**

The user's request to prepare a release is the approval for the `yarn build:standalone` in step 5. It doesn't approve anything else (packages, CMS changes, `next.config.ts` changes).

Run the steps in order. Stop and report to the user when a step fails; don't work around it.

## 1. Check the starting point

- Update `main` (`git checkout main && git pull --ff-only origin main`) and create the branch `release/build-<release_date>` from it.
- `git status --short` must be empty, apart from untracked files the build never reads (such as `project_documents/`). Source changes that aren't in `main` yet go through their own task pull request first; ask the user about any you find, because the build reads the whole working tree.
- `.next/standalone/` must be unchanged (`git status --short -- .next/standalone` is empty). If it already has changes, ask the user before going on.
- Every code change in the release has an **APPROVED** verdict from `code-reviewer`, or comes from a tiny task that the `merging-agent` or the user merged. If not, run the review first (`CLAUDE.md`, delegation workflow).

## 2. Run the checks

- `yarn codegen`, when any query file changed. Then check that no generated file changed unexpectedly.
- `yarn lint`
- `yarn typecheck`
- `yarn jest` and `yarn playwright test`, once they are installed.

## 3. Check the build environment

- `grep -c '^NEXT_PUBLIC_W3FORMS_ACCESS_KEY=.' .env` must print `1`. Never print the value. Without it, the contact form in the build can't send.

## 4. Take the "before" screenshots

Only when the release can change what a page looks like (CSS, markup, props, or CMS content shown differently):

1. Start the committed build: `PORT=3100 HOSTNAME=127.0.0.1 node .next/standalone/server.js`, as a background command.
2. With the Playwright browser tools, take a full-page screenshot of every affected page at 1280px and 390px wide. Pause the browser clock before loading the pages (`page.clock.install()`, then `page.clock.pauseAt(...)`), so the home carousel doesn't move between screenshots. After each page loads (`waitUntil: 'networkidle'`), wait for `document.fonts.ready` and call `decode()` on every loaded image before the screenshot; otherwise a half-decoded image shows up as a false difference.
3. Stop the server, then delete `.next/standalone/.next/server/route-cache/`. Running the server creates it, and it must never be committed (the server's deploy deletes its own copy).

## 5. Build

- `yarn build:standalone`. It runs `next build` and copies `public/` and `.next/static/` into `.next/standalone/`.
- A CMS error during the build stops it on purpose (general-rules section 10). Report the error; don't change code to hide it.
- **Never** run plain `yarn build` or `next build` instead.

## 6. Smoke-test the new build

1. Start it: `PORT=3100 HOSTNAME=127.0.0.1 node .next/standalone/server.js`, as a background command.
2. Get one real module slug from the public GraphQL endpoint (`modules(first: 1) {nodes {slug}}`).
3. Request each route and check the status code:

   | Route | Expected |
   |---|---|
   | `/` | 200 |
   | `/about-us` | 200 |
   | `/contact-us` | 200 |
   | `/dming-services` | 200 |
   | `/module` | 200 |
   | `/module/<real module slug>` | 200 |
   | `/module/this-module-does-not-exist` | 404 |
   | `/organized-events` | 200 |

4. Check that no 200 page contains the error page text ("could not load").
5. If you took "before" screenshots, take the same "after" screenshots and compare them pixel by pixel (`sharp` is in `node_modules` as a Next.js dependency and can read both images). Report every difference. Stop if a difference was not expected.
6. Stop the server, then delete `.next/standalone/.next/server/route-cache/`.

## 7. Check what will be committed

- `git status --short` and `git diff --stat`: only `.next/standalone/` changed.
- Nothing from `.env*` is staged or tracked (`git ls-files | grep -i '\.env'` prints nothing).

## 8. Commit

1. **Build commit:** `git add -A -- .next/standalone`, check that `git diff --cached --name-only` lists only `.next/standalone/` paths, then commit with the message `Standalone build for the <release_date> release`.
2. End the commit message with the attribution lines the session gives (for example a `Co-Authored-By:` trailer).
3. Push the branch by name (`git push -u origin release/build-<release_date>`) and open a pull request into `main` with `gh pr create --base main --title "Standalone build for the <release_date> release"`, with the checks and their results in the body.

CMS content changes don't need a release: pages refresh from the CMS every 60 seconds (`backend-rules.md` section 4).

## 9. Hand over

Tell the user:

1. The build pull request link, and whether the `merging-agent` merged it or the user still has to. Merging it into `main` doesn't deploy. If any other pull request merges into `main` before it, the build is out of date: start again at step 1.
2. After it is merged, how to release: open a pull request from `main` into `prod` (on GitHub, **Pull requests → New pull request**, base `prod`, compare `main`), and merge it with **Create a merge commit**, never squash or rebase. You may open it for them with `gh pr create --base prod --head main --title "Release <release_date>" --body "Release main to prod"`, replacing `<release_date>` with today's date. The user always merges it.
3. What happens next: the merge pushes to `prod`, and GitHub Actions checks the code, then deploys. Every push to `prod` deploys, even one that changes only documentation.
4. That you can check the live site when they say the deploy has finished.

## 10. After the deploy (when the user asks)

- Request each route from step 6 on `https://blackcat-adventures.com` and check the status codes.
- Check that the home page HTML contains the new build ID: `cat .next/standalone/.next/BUILD_ID`, then search the fetched HTML for it. If it isn't found, say the check was inconclusive rather than failed.
- Use SSH (`blackcat-claude`, one connection, read-only) only if the HTTPS checks can't answer the question.

## Testing a build without releasing it

To try a build without committing it, put the committed output back afterwards:

```bash
git restore -- .next/standalone
git clean -fd -- .next/standalone
```

The second command deletes only the new, untracked build files inside `.next/standalone/`.
