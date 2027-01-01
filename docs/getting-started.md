# Get started with Github Manager

This guide takes you from a fresh install of Github Manager to your first change pushed to GitHub from Acode on your phone. It covers installing the plugin, signing in with a GitHub token, cloning a repository, editing a file, reviewing the diff, and pushing. It also introduces Quick Commit and gists, and lists fixes for common problems.

It doesn't explain how to use Acode itself or Git concepts beyond what the plugin needs. You should already be able to open a folder and save a file in Acode.

## What Github Manager does

Github Manager is a plugin for [Acode](https://acode.app), a code editor for Android. It adds a **Github Manager** panel to Acode's sidebar. From that panel you can:

- List, search, pin, create, and delete your GitHub repositories.
- Browse a repository's files on any branch, open files in Acode, and create or delete branches.
- Clone a repository to a folder on your device, pull remote changes into it, and push local changes back.
- Create, edit, and delete gists and the files in them.

The plugin talks to the GitHub REST API over HTTPS. It doesn't run Git on your device. A "clone" is a download of the repository's files, and a "push" creates one commit through the API.

## Before you start

You need:

- An Android device with Acode installed. The plugin's manifest requires Acode version code 290 or later (`minVersionCode` in `plugin.json`).
- A GitHub account.
- An internet connection. The plugin can show cached lists and files while offline, but signing in, cloning, pulling, and pushing need a connection.

## Install the plugin

The readme describes this installation path:

1. Download `plugin.zip` from the project's GitHub releases or from the Acode plugin store.
2. In Acode, go to **Settings > Plugins**.
3. Select the **+** icon, and then select the zip file.

> **Note:** This repository doesn't publish releases, and its `plugin.json` still points to the upstream project, `rugved-danej/github-manager`. If you can't find a `plugin.zip` to download, build one from source.

### Build `plugin.zip` from source

Use a computer with [Node.js](https://nodejs.org) and Git installed. The project declares pnpm 10.32.1 as its package manager, which Corepack can provide.

1. Clone this repository and open its folder:

   ```bash
   git clone https://github.com/mohamedsophify-tech/github-manager.git
   cd github-manager
   ```

2. Install the dependencies:

   ```bash
   corepack pnpm install
   ```

3. Build the plugin:

   ```bash
   corepack pnpm build
   ```

   The build writes `dist/main.js` and `dist/main.css`, and then packs them with `plugin.json`, `icon.png`, `readme.md`, and `changelog.md` into `plugin.zip` at the repository root.

4. Copy `plugin.zip` to your phone and install it as the readme describes.

After installation, the **Github Manager** panel appears in Acode's sidebar with a GitHub icon.

## Sign in to GitHub

Open the **Github Manager** panel in the sidebar. Until you sign in, it shows two ways to authenticate. Use one of them.

### Choose the token scopes

GitHub scopes limit what a token can do. The plugin uses these classic scopes:

| Scope | What the plugin uses it for | Needed? |
| --- | --- | --- |
| `repo` | Listing and browsing your repositories, including private ones, and cloning, pulling, pushing, Quick Commit, creating repositories, and managing branches | Yes |
| `gist` | Listing, creating, editing, and deleting gists | Only for the gist features |
| `delete_repo` | The **Delete** button on a repository | Optional. Without it, deleting a repository fails and nothing else is affected |

### Option 1: Sign in with a personal access token

Use this option to choose the scopes yourself, which is the only way to leave out `delete_repo`.

1. In the **Github Manager** panel, select **Generate Token Manually**. GitHub's page for creating a classic personal access token opens in your browser with `repo`, `gist`, and `delete_repo` already selected.
2. On that page, clear `delete_repo` if you don't plan to delete repositories from your phone.
3. Recommended. Set an expiration date.
4. Generate the token and copy it. GitHub shows it only once.
5. In the **Github Manager** panel, paste the token into the **Paste Personal Access Token** field.
6. Select **Login with Token**.

When the token works, the plugin shows "Logged in as `<your-github-username>`" and loads your repositories.

### Option 2: Sign in with GitHub in the browser

**Login with GitHub** uses GitHub's device flow, so you don't copy a token by hand.

1. In the **Github Manager** panel, select **Login with GitHub**. The panel shows a short code.
2. Select **Open Browser**. The plugin copies the code to your clipboard and opens GitHub's device activation page.
3. On GitHub, paste the code and authorize the app.
4. Return to Acode. After GitHub confirms, the plugin shows "Authorization successful!" and signs you in.

This option always requests `repo`, `gist`, and `delete_repo`. Both the code request and the token exchange go through a proxy at `githubmanager.rugveddanej007.workers.dev` rather than directly to GitHub. The proxy's code isn't part of this repository. If you don't want a token with `delete_repo`, or don't want sign-in to pass through that proxy, use Option 1.

### Keep your token safe

A token with the `repo` scope can read and change every repository your account can reach. Treat it like a password.

- Don't paste your token into files, commit messages, gists, or screenshots.
- The plugin saves the token in two places on your device. One is Acode's keychain, when Acode provides one. The other is the app's local storage, as plain text under the `github_manager_token` key. Anyone with access to Acode's app data may be able to read it.
- Select **Logout** at the top of the panel to remove the token from both places. Uninstalling the plugin also removes it.
- Logging out doesn't revoke the token on GitHub. To revoke a personal access token, delete it in your [GitHub token settings](https://github.com/settings/tokens). If you used **Login with GitHub**, revoke the app under **Authorized OAuth Apps** in your GitHub settings.

## Tour the panel

After you sign in, the panel shows:

- **Clear Cache** and **Logout** buttons at the top.
- A **Repositories** section that lists your repositories, most recently updated first. It has a search field and a **New Repository** button. When a page returns 100 repositories, **Load More** appears.
- A **Gists** section that lists your gists, with a **New Gist** button. It starts collapsed. Select **Gists** to open it.
- An **API Limit** counter at the bottom that shows how many GitHub API requests you have left. It turns yellow below 500 and red below 100.

Each repository card has **Pin**, **Clone**, **Pull**, **Push**, and **Copy** buttons. A **Delete** button appears only on repositories where you have admin permission, and asks you to type the repository's name to confirm. Select a repository's name to browse its files. While you browse, the top of the panel shows a branch list and **← Back**. Next to the list, **+** creates a branch from the current one, and the trash button deletes the current branch.

The plugin caches API responses and downloaded files on your device so that lists load faster and stay readable offline. When a list looks out of date, select **Clear Cache** and reopen it.

## Make your first change

This workflow clones a repository to your phone, edits a file, reviews the change, and pushes it back as one commit.

> **Warning:** Pull and Push always work on the repository's default branch, such as `main`. The branch you choose while browsing files doesn't change this.

### Clone a repository

1. In **Repositories**, find the repository and select **Clone**.
2. Choose the folder to clone into. The plugin creates a subfolder named after the repository. If that folder already exists, enter another name.

A progress bar shows each file as it downloads, and **Clone Complete** appears when it finishes. Besides the repository's files, the plugin writes a `.git/config` file that records the repository's GitHub URL. Pull and Push read this file to check that you chose the right folder. The folder is not a full Git repository, so Git tools such as Termux `git` may not work in it.

To skip the folder picker, set **Default Clone Directory** in the plugin's settings.

### Edit a file

Open a file from the cloned folder in Acode, make your change, and save it. Push reads files from your device's storage, so unsaved changes aren't pushed.

### Review and push your change

1. In **Repositories**, select **Push** on the same repository.
2. Choose the cloned folder. The plugin stops with **Push Blocked** if the folder has no `.git/config` or belongs to another repository.
3. Enter a commit message.
4. When the plugin asks whether to review the diffs, confirm.
5. For each changed file, read the diff. **Remote (GitHub)** is on the left and **Local (Device)** is on the right.
6. Select **Accept Local** to include the file in the push. Select **Accept Remote** to leave the GitHub version unchanged and skip the file.

The plugin commits the accepted files to the default branch and shows "Pushed successfully!". Check the repository on GitHub to see the new commit.

In the diff viewer, **← Back** and **Manual Merge** both cancel the whole push. The plugin doesn't merge files.

### Know what Push and Pull overwrite

Push and Pull compare whole files, not lines. They don't merge changes.

**Push** sends every local file whose content differs from the default branch on GitHub.

- Push compares with GitHub as it is now, not as it was when you cloned. If a file changed on GitHub after you cloned, your local copy replaces it, even if you never edited that file. Pull before you push, or review the diffs and select **Accept Remote** to keep the GitHub version.
- If you skip the review, every changed file is pushed without a diff.
- Files you delete locally stay on GitHub.
- Push skips the `.git` folder, files that match the folder's root `.gitignore`, and files with these extensions: `.png`, `.jpg`, `.jpeg`, `.gif`, `.ico`, `.zip`, `.pdf`, `.exe`, `.bin`, `.apk`, `.mp3`, `.mp4`, `.ttf`, `.woff`, `.woff2`, and `.eot`. Those files aren't uploaded.
- Push reads every other file as text. Don't push other binary file types, such as `.webp` or `.jar`, because their content may be corrupted.
- The plugin supports only simple `.gitignore` patterns. Negation patterns that start with `!` don't work.

**Pull** downloads the default branch into a cloned folder.

- Files that exist only on GitHub are downloaded.
- For each local text file that differs from GitHub, the diff viewer opens. **Accept Remote** overwrites your local file. **Accept Local** keeps it. Any local edit counts as a difference, so pull before you start editing.
- Files with the binary extensions listed for Push are always downloaded and overwrite the local copy without a diff.
- Files deleted on GitHub stay in your local folder.
- Files that match the folder's root `.gitignore` are skipped.

## Commit the open file with Quick Commit

Quick Commit commits the content of the active editor tab to one file in a repository, without cloning. Use it for a one-file fix.

Before you start, open the **Github Manager** panel once after launching Acode so your repository list is loaded.

1. In the editor, press `Ctrl-Shift-G` on a connected keyboard. The command is named **Github Manager: Quick Commit**. This repository doesn't document a way to run it without a keyboard.
2. Select the repository.
3. Enter the file's path in the repository, such as `src/main.js`. The field starts with the tab's file name, which is correct only for files at the repository root.
4. Enter a commit message.

The plugin shows "Committed successfully!" when the commit lands.

Quick Commit commits to the default branch and doesn't show a diff. It replaces the file at that path, or creates it. It uses the tab's current content, including unsaved edits. The repository list comes from the panel, so repositories beyond the first 100 appear only after you select **Load More**.

## Work with gists

Open **Gists** in the panel and select **New Gist** to create one. The plugin asks for a file name, a description, and a visibility of **Private (Secret Gist)** or **Public (Visible to everyone)**. It then asks whether the content comes from an open tab or a file on your device.

Each gist card lists its files. For each file:

- **Open** opens the file in a new Acode tab.
- **Push** replaces that file on GitHub with the content of the active tab, after you confirm. Check which tab is active before you confirm.
- **Del** deletes the file from the gist.

Each gist also has **Add File**, **Edit Desc**, **Copy** (copies the gist's URL), and **Delete**, which deletes the whole gist.

## Change plugin settings

The plugin adds these settings to its entry in Acode's plugin settings:

- **Show Private Repositories** shows or hides private repositories in the list. It's on by default.
- **Default Clone Directory** sets a folder URL that **Clone** uses instead of asking each time.
- **Clear API Cache** does the same as **Clear Cache** in the panel.

## Troubleshoot common problems

### "Login Failed: Invalid token or network error."

GitHub rejected the token, or the plugin couldn't reach GitHub. Check that you copied the whole token and that it hasn't expired or been revoked. Then check your connection and try again.

### "Device Flow Error: Failed to request device code"

The plugin couldn't get a sign-in code from the device flow proxy. Check your connection and try again. If it keeps failing, sign in with a personal access token instead.

### "The device code expired. Please try again."

The code from **Login with GitHub** expired before you authorized it. Select **Login with GitHub** again and enter the new code promptly.

### An invalid token seems to sign in, or another account's repositories appear

The cache isn't tied to a token, and **Logout** doesn't clear it. When a request fails, the plugin can fall back to data cached from an earlier session. Before you sign in with a different token or account, select **Clear Cache**.

### "Failed to load gists."

The token may lack the `gist` scope, or the request failed. Create a token with `gist` selected, select **Logout**, and sign in with the new token.

### "Forbidden. Missing "delete_repo" token scope."

GitHub refused to delete the repository. The token needs `delete_repo`, and your account needs admin permission on the repository. Create a token with `delete_repo`, or delete the repository on GitHub instead.

### The Delete button doesn't appear on a repository

The button appears only on repositories where your account has admin permission.

### "Push Blocked" or "Pull Blocked": "This folder is not a valid repository. Missing .git/config file."

Push and Pull need a `.git/config` file in the folder that names the repository. **Clone** writes one. A folder you used as the starting code for **New Repository** doesn't get one. Clone the repository with **Clone**, copy your changes into the clone, and push from there.

### "Push Blocked" or "Pull Blocked": "Folder Mismatch!"

The folder's `.git/config` belongs to a different repository. Choose the folder you cloned from this repository.

### "Everything is up-to-date. No changed files found to push."

No pushable file differs from GitHub. Check that you saved your edits. Binary files and files matched by `.gitignore` are never pushed.

### My push landed on the wrong branch

Push, Pull, Clone, and Quick Commit always use the repository's default branch. To commit to another branch, change the repository's default branch on GitHub, or make the change on GitHub. After you change the default branch, select **Clear Cache** and reopen the repository list so the plugin picks it up.

### "Action Blocked: Cannot delete the default/base branch"

The plugin doesn't delete the repository's default branch, or branches named `main` or `master`. Delete them on GitHub if you need to.

### "Cannot open binary files in the editor."

The plugin doesn't open files with the binary extensions listed under Push, such as images, archives, and fonts.

### "No repositories loaded. Please open the Github Manager sidebar first."

Quick Commit uses the repository list from the panel. Open the **Github Manager** panel, wait for your repositories to load, and run Quick Commit again.

### Lists show old data, or "Working Offline" or "Fetch failed. Loading cached version." appears

The plugin is showing cached data. "Working Offline" and the **Offline** badge mean your device has no connection. "Fetch failed" means a request to GitHub failed. When you're back online, select **Clear Cache** and reopen the list.
