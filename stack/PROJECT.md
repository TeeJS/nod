# Nod on AI-SERVER — project charter

Status: **APPROVED by T.J., 2026-12-13.** Every proposed line was accepted or changed by him in chat that day; each is marked DECIDED below.

## 1. What is the one thing this must do?

Run Nod (n8n's personal assistant) on AI-SERVER (192.168.1.95) as one Docker Compose stack, created and run only from the Unraid Compose UI (Docker → Compose), from images built in GitHub, so that a new Nod release is an update of the stack from that UI.

## 2. What would be wrong if we shipped "working" software without it?

- **Updates that need hand work.** No downloading tarballs, no building on the server, no 14-day artifact windows.
- **Images built on AI-SERVER.** Every image is built in GitHub and pulled by the server.
- **Mail or calendar content passing through Composio.** No built-in app connection (Apps → Connect → Gmail and so on) is ever set up.
- **Anything other than the Unraid Compose UI.** The stack is created, started, updated and stopped from Docker → Compose in the Unraid web UI. No templates and no command-line compose. (T.J., 2026-12-13: "We are not going to do it any other way.")

## 3. What is explicitly off-limits as a workaround?

- Building images on AI-SERVER.
- Installing or updating with `docker compose` from a terminal or over SSH.
- Any setup step on AI-SERVER that needs a terminal.
- Pinning any image we control to a version tag or digest. (n8n's own base-image pins inside their Dockerfiles are theirs and stay.)
- Connecting a built-in Composio app "just to test".
- Leaving analytics, feedback or onboarding email on.
- Changing any of n8n's own files in the fork. Our files are additions only, so syncing the fork from n8n never conflicts.

## 4. Deployment target and backup location

- **Target:** AI-SERVER, Unraid 7.4.1, a stack named `nod` in the Unraid Compose UI (Docker → Compose, from the Compose plugin already installed there).
- **Port:** 4310 on AI-SERVER. **DECIDED — T.J., 2026-12-13.** (He checked it is free.)
- **Public address:** `https://nod.schmitzplex.com`, set as `NOD_PUBLIC_URL`. **DECIDED — T.J., 2026-12-13.** T.J. sets up the NPM Plus proxy host himself once the rest is done; it is not Claude's step.
- **Repo:** `TeeJS/nod`, T.J.'s existing public fork of n8n-io/nod (made 2026-12-13, identical to n8n's `main` when checked). Local clone at `D:\Github\nod`. Public GHCR packages so Unraid pulls without a login. **DECIDED — T.J., 2026-12-13.**
- **Data:** bind mounts under `/mnt/user/appdata/nod/` (postgres, server, server-home, workspaces, workspace-tools, browser). A one-shot `permissions` service in the stack sets folder ownership to uid 1000 on each start, so no terminal step is needed. **DECIDED — T.J., 2026-12-13.**
- **Backups:** repo files are covered by git. T.J. handles appdata backups himself; they are not part of this charter. **DECIDED — T.J., 2026-12-13.**

## 5. How will we verify it is done?

1. The workflow run is green and `ghcr.io/teejs/nod-server`, `nod-browser`, `nod-workspace` and `nod-runtime` each have a public `:latest` whose version label matches n8n's latest release.
2. Compose Up in the Unraid Compose UI finishes without error, and the Docker tab shows every Nod container running and healthy.
3. `https://nod.schmitzplex.com` loads, and signing in with `NOD_AUTH_TOKEN` works.
4. A chat reply comes back from the local model through LiteLLM, and a tool call (a shell command in the workspace) succeeds.
5. Nod builds a draft workflow in T.J.'s n8n through Instance-level MCP.
6. Apps shows no built-in app connected, and the server's environment shows analytics and feedback off.
7. Update drill: re-run the workflow, update the stack from the Compose UI, and the data is still there.

## What gets built

**Claude does** the research, writes the files, opens the repo, runs the checks and walks the first sign-in. **Code does** only the unattended part: a GitHub Actions workflow that builds and pushes images. No judgment moves into code.

### What we add to the fork (`TeeJS/nod`)

Four new files and no changes to n8n's files:

- `.github/workflows/stack-images.yml`: checks out n8n-io/nod at its latest release tag (so a build never depends on the fork being synced), builds n8n's three Dockerfiles unchanged, builds a fourth small image that carries n8n's `docker-proxy.mjs`, and pushes all four to GHCR as `:latest`. Runs daily (skips if that release is already published), weekly (rebuild for base-image patches) and on demand.
- `stack/compose.yaml`: a copy of n8n's `deployment/self-host/compose.yaml` with these changes only: `build:` lines replaced by the GHCR images; the digest removed from `postgres:17-alpine`; the Caddy service removed; named volumes replaced by the bind mounts above; analytics, feedback and onboarding email set off.
- `stack/.env.example`: every value named as Nod names it, with where each comes from.
- `stack/.env` (kept out of git by `stack/.gitignore`): the real file, complete, with the three secrets generated on T.J.'s PC. He pastes it into the stack's env editor.
- `stack/README.md`: install and update from the Compose UI.

n8n's own twelve workflows (CI, desktop releases and so on) stay switched off in the fork; only ours runs. **DECIDED — T.J., 2026-12-13.** They are dormant today (GitHub has not registered them on the fork), so they are disabled one by one straight after workflows are first allowed, before anything is pushed.

### The stack on AI-SERVER

Six services, as n8n defines them: `server`, `postgres`, `runtime`, `browser`, `workspace`, `workspace-network`, on n8n's five networks (database and Docker gateway internal-only).

### Settings that are choices

| Choice | Proposal | Status |
|---|---|---|
| Image source | Our own GitHub Actions build of n8n's source, pushed to T.J.'s GHCR. A preference, not a requirement: T.J. said on 2026-12-13 that either is fine, so the `ghcr.io/repires/nod-*` images are an acceptable fallback. | Claude's default |
| Postgres tag | `postgres:17-alpine`, no digest. A jump to 18 needs a dump and restore, so it stays a deliberate step. | **DECIDED — T.J., 2026-12-13** |
| Model | LiteLLM at `http://192.168.1.95:4000/v1`. Nod needs a model with tool calling and at least 64,000 tokens of context; T.J. picks and loads the model. | **DECIDED — T.J., 2026-12-13** |
| Sign-in | Nod's own `NOD_AUTH_TOKEN` only to start. Authelia in front can be added later if it feels needed; the desktop app would then need a route that skips it. | **DECIDED — T.J., 2026-12-13** |
| Updates | Manual update of the stack from the Compose UI. No auto-update, because each new image can migrate the database and Nod is an early preview. | **DECIDED — T.J., 2026-12-13** |
| Mail and calendar | Out of scope here. Later, a separate small project: `google_workspace_mcp` with T.J.'s own Google OAuth client, added through Apps → Connect MCP. | **DECIDED — T.J., 2026-12-13** |

## Steps

1. Allow workflows on the fork, then at once disable n8n's twelve.
1. Clone the fork to `D:\Github\nod`; add the four files on a branch; merge to `main`.
2. Run the workflow; confirm the four images are public and current.
3. I hand T.J. two complete files, `compose.yaml` and `.env`, with nothing left to fill in.
4. **T.J., in the Unraid Compose UI:** add a stack named `nod`, paste the two files into its compose and env editors, and start it. I give the exact clicks using the labels his Compose plugin shows.
5. **T.J. sets up the NPM Plus proxy host** to `192.168.1.95:4310`. Nod needs WebSockets on and the Host header kept.
6. First sign-in, connect the model, connect n8n.
7. Run the seven checks in section 5 and report gaps against this charter.
8. Save the outcome to the shared vault.

## What needs T.J.

- **Sign-off on this charter:** given 2026-12-13.
- **His hands in the Unraid Compose UI** (step 4, and the update drill). I do not connect to AI-SERVER at all in this plan.
- **The NPM Plus proxy host** (step 5): he does this himself.
- **GitHub Actions on the fork:** if GitHub asks for a one-time click to allow workflows on a fork (Actions tab), that click is his.
- **n8n:** turn on Settings → Instance-level MCP, and approve Nod on n8n's consent page.
- **`NOD_AUTH_TOKEN`:** generated on his PC into the `.env` file. He reads it there to sign in; it is not put in chat or the repo.

## Known risks

- **Early preview.** n8n says to expect breaking changes; a release can change the Compose layout, and our `compose.yaml` then needs the same change. The workflow can't catch that; the update drill does.
- **Docker socket.** The `runtime` service holds `/var/run/docker.sock`. n8n's proxy limits it to exec in the two Nod containers; that filter is n8n's code, which I have not audited.
- **Docker version.** Nod asks for Docker Engine 25 or newer. I have not confirmed what Unraid 7.4.1 ships; if Compose Up fails on this, it shows in the UI's output.
- **Bind mounts on Unraid.** n8n tests with named volumes. Ownership (uid 1000) is the known issue; others may appear.
- **Composio stays in the code.** Not connecting an app avoids it; removing it would mean changing Nod's code in the fork, which this charter does not include.

## Not in this charter

- Any change to Nod's own code in the fork.
- Appdata backups (T.J. handles these).
- Telegram or WhatsApp channels.
- Mail, calendar or other app connections.
- Any change to existing services on AI-SERVER (LiteLLM, llama-cpp, ComfyUI).
