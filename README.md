<p align="center">
  <img src="extension/icon128.png" width="96" height="96" alt="Commit at extension icon">
</p>

<h1 align="center">Commit at</h1>

<p align="center">
  A local browser extension that lets you schedule GitHub commits for a future date and time.
</p>

<p align="center">
  Select a repository, upload files, choose a branch, and schedule a commit. The local server automatically creates the commit through the GitHub API at the scheduled time.
</p>

## How It Works

```text
Browser Extension
       │
       ▼
Local Node.js Server
       │
       ▼
GitHub API
       │
       ▼
Scheduled Git Commit
```

The extension handles scheduling and file selection. The local Node.js server stores scheduled jobs, processes them when due, and updates the target branch on GitHub.

## Requirements

* Google Chrome or another Chromium based browser
* Node.js
* A GitHub account
* A GitHub Personal Access Token

## GitHub Permissions

For a fine-grained GitHub Personal Access Token, configure the following repository permissions:

| Permission | Access |
|---|---|
| Administration | Read and write |
| Contents | Read and write |
| Metadata | Read-only |

Repository creation may require additional GitHub account permissions.

## Server Setup

From the project root, run:

```bash
cd server
npm install
npm run build
```

When prompted, enter your GitHub Personal Access Token as `GITHUB_DEV_TOKEN`.

The `build` command automatically:

1. Generates a random `COMMIT_AT_API_TOKEN`.
2. Saves both tokens in `server/.env`.
3. Starts the local server at `http://localhost:8787`.

### Available Commands

Run these commands from the `server` directory.

| Command | Description |
|---|---|
| `npm install` | Install dependencies |
| `npm run build` | Configure credentials, generate an API token, and start the server |
| `npm start` | Start the server using existing credentials |
| `npm run dev` | Start the server in development watch mode |

> Running `npm run build` generates a new API token. Use `npm start` for subsequent starts to preserve existing credentials.

## Load the Extension

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Click **Load unpacked**.
4. Select the project's `extension` folder.
5. Pin the extension for quick access.

## Configure the Extension

1. Open `server/.env`.
2. Copy the value of `COMMIT_AT_API_TOKEN`.
3. Open the extension.
4. Paste the value into the **API token** field.
5. Click **Save API token**.
6. Click **Test GitHub Connection →**.

A successful connection displays your GitHub username.

The API token is stored in `chrome.storage.local`. If you rebuild the server, update the saved token in the extension.

## Schedule a Commit

1. Select an existing repository or create one using **Create repo**.
2. Drag and drop files or click the upload area to select files.
3. Enter a commit message.
4. Select or enter a branch.
5. Choose a future date and time.
6. Click **Schedule commit →**.

The timezone is detected automatically from your computer.

> Keep the local server running and your computer awake until the scheduled commit executes.

## Branches

The default branch is `main`.

If the specified branch does not exist, the server creates it from `main` before scheduling the commit.

## Recent Commits

The **Recent commits** section displays scheduled, running, completed, and failed jobs.

Click a commit to view its details, including:

* Repository and branch
* Commit message
* Scheduled date and time
* Status
* Files

Scheduled commits can be deleted before execution. The **Clear** button removes completed and failed jobs from the history.

## Verify the Server

Open the health endpoint:

```text
http://localhost:8787/api/health
```

Expected response:

```json
{"ok":true}
```

To verify the complete workflow, schedule a small test commit a few minutes in the future and confirm that it appears in the target GitHub repository.

## Security

* Both tokens are stored locally in `server/.env`.
* The generated API token is never printed to the terminal during setup.
* The server requires a valid API token for authenticated requests.
* The server does not expose credentials through an HTTP endpoint.
* Scheduled jobs are stored locally in `server/data/jobs.json`.
* Never commit `server/.env` or share its contents.
* Never paste your `GITHUB_DEV_TOKEN` into the extension.

This project is intended for local development. For production use, implement a GitHub App or OAuth-based authentication flow with secure server-side credential storage.
