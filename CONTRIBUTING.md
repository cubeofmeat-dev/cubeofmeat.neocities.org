# New Eleventy Site: Setup and Contributor Handoff

This guide is kept in a **reference project**. It describes how to prepare a
separate Eleventy site repository for automatic Neocities deployment and hand
it to a contributor. Replace the example repository name, build command, output
folder, content paths, and site URL with the values for the target project.

The contributor will edit source content and images. GitHub Actions will build
the site and deploy it to Neocities whenever a commit reaches `main`. No pull
requests are part of this workflow.

## Owner: prepare the target project

Complete these steps before the contributor starts:

1. **Confirm the GitHub repository and default branch.** Use `main` as the
   default branch. If you created the GitHub repository with a README or other
   starter commit, clone that repository first and add the site files to it;
   this avoids starting with two unrelated Git histories.
2. **Make sure the site builds.** Commit the Eleventy source files,
   `package.json`, and `package-lock.json` (if using npm). Do not commit the
   generated site output unless the project specifically requires it.
3. **Create the Neocities site** under the account that will own and maintain
   it. Find its API key in Neocities **Settings**, select the site, then find
   **API key**. Keep this key private: it grants access to the site's files.
4. **Add a GitHub Actions workflow** at
   `.github/workflows/deploy.yml`. The example below follows the structure of
   this reference project, but uses the current `deploy-to-neocities` action
   inputs. Change the build command and `dist_dir` to match the target site.
5. **Add the API key as a repository secret** before the first push:
   - Open the target repository on GitHub and select **Settings**.
   - In the sidebar, select **Secrets and variables** > **Actions**.
   - Select **New repository secret**.
   - Set the name to `NEOCITIES_API_TOKEN` and paste the Neocities key as its
     value. Do not put the key in the workflow, source files, or this guide.
6. **Check the deployment behavior.** The example starts with `cleanup: false`
   so files already on Neocities are not deleted. The action's
   `cleanup: true` option deletes remote files that are not present in the
   build output. Enable it only if the generated output is the complete source
   of truth for the site. Keep `preview_before_deploy: true` to review the
   deployment plan.
7. **Make the initial commit and push it to `main`.** The workflow runs on
   this first push. Open the repository's **Actions** tab, confirm the run
   succeeds, and check the live Neocities URL. Fix any build/deploy failure
   before inviting the contributor to start editing.
8. **Invite the contributor.** They can [create a GitHub account](https://github.com/signup)
   and verify their email, then send you their username. Use repository **Settings** >
   **Collaborators** (or **Collaborators & teams**) > **Add people** and grant
   **Write** access. They must accept the invitation.

### Example deployment workflow

This example assumes the target has a committed `package-lock.json`, builds
with `npm run build`, and outputs the finished site to `_site`. Change those
values to match the target's `package.json` and Eleventy configuration.

```yaml
name: Deploy to Neocities

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build site
        run: npm run build

      - name: Deploy to Neocities
        uses: bcomnes/deploy-to-neocities@v3
        with:
          api_key: ${{ secrets.NEOCITIES_API_TOKEN }}
          dist_dir: _site
          cleanup: false
          preview_before_deploy: true
```

`npm ci` expects a committed `package-lock.json`. If the target does not have
one, create and commit it first, or adjust the install command to match that
project. Use an Active or Maintenance LTS Node.js release; the reference
project's workflow currently names Node 18, which is EOL. Node 24 is LTS as of
this guide's date; check the Node.js release schedule when updating the
workflow.

The reference project's
[`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) is useful for
seeing the overall build-then-deploy flow, but it uses the older `v1` action
and `api_token` input. Do not copy it unchanged: the current action README uses
`bcomnes/deploy-to-neocities@v3` with the `api_key` input shown above.

### Access and safety checks

- The contributor needs **Write** access to push directly to `main`. Check
  branch rules and repository rulesets: required pull requests or other
  restrictions can block direct pushes.
- Every push to `main` publishes to the live site. A bad content change or
  build can therefore affect the site without a review step.
- Only give write access to someone you trust with the repository and its
  deployment. A contributor who can change workflow files can change how a
  workflow uses the deployment secret.
- Keep the Neocities key in the repository secret. Never ask the contributor
  to paste it into a file, chat, or commit.

## Contributor: choose how to edit

Before starting, accept the GitHub repository invitation from the owner.

### Easiest for occasional text-only changes: GitHub in a browser

After accepting the repository invitation, sign in to GitHub, open the file,
select **Edit**, make the change, and commit it to `main`. For an image, use
**Add file** > **Upload files**, then commit the upload. A browser edit or
upload committed to `main` starts the same build and deployment as a VS Code
push. This option does not provide a local site preview.

### Recommended for regular edits: VS Code and Git

1. Install **Git for Windows** and **Visual Studio Code**. VS Code uses the
   Git installation for source control.
2. Open VS Code and press **Ctrl+Shift+P** to open the Command Palette.
   Choose **Git: Clone**, paste the target repository's URL, and choose where
   to save it. Sign in or authorize GitHub if prompted, then open the cloned
   folder.
3. If prompted, set your Git commit name and email. Use a name and an email
   address associated with your GitHub account (or your GitHub-provided
   `noreply` address).
4. Open **Source Control** from the left sidebar (or press **Ctrl+Shift+G**).
   Confirm the branch is `main`.

For each edit:

1. **Pull first** so you start with the latest files. In Source Control, use
   the **…** menu and choose **Pull** (or use **Sync Changes**).
2. Edit the site's source Markdown and add or replace image files in the
   project's image/source folder. Do not edit generated files such as `_site`.
3. Review the changed files in Source Control. Select a changed file to see
   what changed.
4. Select **+** beside each file to stage it (or **+** beside **Changes** to
   stage all the changes). Staging selects what will go into this commit.
5. Enter a short message such as `Add October review`, then select **Commit**.
   A commit saves a snapshot locally; it does not upload it yet.
6. Select **Sync Changes** or **Push** to send the commit to GitHub. This direct
   push to `main` starts the deployment. No pull request is needed.
7. In GitHub, open **Actions** and check the latest deployment run. After it
   succeeds, check the live site.

If GitHub says the remote has changes, pull/sync before trying to push again.
If you see a merge conflict or are unsure what to choose, stop and ask the
repository owner rather than discarding changes.

## Editing Markdown and images

Follow the target project's existing content structure and copy its template
instead of changing site layouts or build files. In this reference project,
game content is under [`src/games/`](./src/games/) and images are under
[`src/images/`](./src/images/). Its
[`writing-template.md`](./src/games/writing-template.md) shows the content
format. When copying that template into a real game entry, remove the
`eleventyExcludeFromCollections: true` line so the new entry can appear in the
site's collections.

In this reference project, an image stored at `src/images/example.png` is
published at `/images/example.png`. Image markup uses the site's existing CSS
classes, for example:

```html
<p>
  <img class="img-logo snes-container no-padding" src="/images/example.png">
</p>
```

Those paths and classes are specific to the reference site. Check the target
project's Eleventy passthrough-copy settings, templates, and existing image
examples before using them there. Keep image filenames simple and make sure
the spelling and capitalization in the Markdown match the actual filename.

### Optional local preview

You do not need Node.js to edit content if GitHub Actions is building the site.
To preview changes before pushing, install the Node.js LTS version used by the
target workflow, open a terminal in the cloned project, and follow that
project's README. In this reference project, `npm install` installs
dependencies, `npm start` serves Eleventy locally, and `npm run build` builds
the site.

## If something goes wrong

- **No Actions run:** confirm the workflow is in `.github/workflows/`, the
  push went to `main`, and Actions are enabled for the repository.
- **Secret is missing:** check the exact secret name `NEOCITIES_API_TOKEN` in
  repository **Settings** > **Secrets and variables** > **Actions**.
- **Build fails:** open the failed Actions run and read the first error. Check
  that the lockfile, build command, and output directory match the project.
- **Deploy fails:** confirm the Neocities key is current and the action uses
  `api_key` with `bcomnes/deploy-to-neocities@v3`.
- **Files disappear from Neocities:** check whether `cleanup` is enabled. It
  removes remote files absent from the build directory.

## Sources

- [Neocities API documentation](https://neocities.org/api) — API key location
  and warning to keep the key private.
- [deploy-to-neocities action README](https://github.com/bcomnes/deploy-to-neocities) —
  action inputs, deployment directory, and cleanup behavior. This is a
  third-party action, not a GitHub- or Neocities-maintained integration.
- [GitHub: managing repository access](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/managing-teams-and-people-with-access-to-your-repository)
  and [GitHub Actions secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
  — collaborator permissions and adding repository secrets.
- [VS Code source control overview](https://code.visualstudio.com/docs/sourcecontrol/overview)
  — Git installation requirement, staging, commits, pull, push, and sync.
- [GitHub: editing files](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)
  and [adding files](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
  — browser editing and uploading.
- [Node.js release schedule](https://nodejs.org/en/about/previous-releases)
  — current support status for Node.js versions.
