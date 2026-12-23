# Nod stack for AI-SERVER

TeeJS addition to this fork. Nothing in this folder comes from n8n, and none of n8n's files are changed.

Nod runs on AI-SERVER (192.168.1.95) as one stack in the Unraid Compose UI (**Docker → Compose**). The images come from `ghcr.io/teejs/nod-*:latest`, built in GitHub by [`stack-images.yml`](../.github/workflows/stack-images.yml) from n8n's latest release plus our patches. Nothing is built on the server and nothing is run from a terminal.

The charter is [PROJECT.md](PROJECT.md).

## Files

| File                  | What it is                                                                                                                              |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `compose.yaml`        | The stack. Goes into the stack's compose editor.                                                                                        |
| `.env`                | The real settings and secrets. Not in git; it exists only on T.J.'s PC at `D:\Github\nod\stack\.env`. Goes into the stack's env editor. |
| `.env.example`        | The same settings with the secrets blank, saying where each value comes from.                                                           |
| `claude-code.patch`   | Claude Code sign-in on the server.                                                                                                      |
| `reads-images.patch`  | **Reads images** choice for OpenAI-compatible models. Applied after `claude-code.patch`.                                                |
| `second-claude.patch` | A second Claude account, and one-year tokens for either account. Applied last.                                                          |

## Install (once)

Button names below are from Compose Manager Plus. The older Compose Manager plugin words some of them differently.

1. In Unraid on AI-SERVER, open **Docker → Compose** and click **Add Stack**.
2. Name the stack `nod`. The stack editor opens.
3. On the compose tab (**Compose File**), paste all of `compose.yaml`.
4. On the env tab (**Env**), paste all of `.env`.
5. Save (**Ctrl+S**), close the editor, and click **Compose Up** on the `nod` stack.
6. Wait for it to finish. The first start pulls about 3 GB of images.

What to expect on the Docker tab afterwards:

- Running: `nod-server-1`, `nod-postgres-1`, `nod-runtime-1`, `nod-browser-main`, `nod-workspace-main`, `nod-workspace-network-1`.
- Stopped, exit code 0: `nod-permissions-1`. That is normal. It runs for a second on each start to give the appdata folders to uid 1000, then exits.

Data lives under `/mnt/user/appdata/nod/` (`postgres`, `server`, `workspaces`, `workspace-tools`, `browser`).

## Reverse proxy

Nod only answers on the exact address in `NOD_PUBLIC_URL` (`https://nod.schmitzplex.com`). Opening `http://192.168.1.95:4310` directly returns 403; that is expected.

The NPM Plus proxy host forwards `nod.schmitzplex.com` to `http://192.168.1.95:4310` with **Websockets Support** on. Nod also needs streaming responses and the original `Host` header, both of which NPM Plus passes by default.

## First sign-in

1. Open `https://nod.schmitzplex.com`.
2. Paste the value of `NOD_AUTH_TOKEN` from `.env` into the access form.
3. In onboarding, choose **More providers → Your own server**. Enter the **Server address** `http://192.168.1.95:4000/v1` (LiteLLM) and its **API key** if LiteLLM asks for one, then **Connect**. The model needs tool calling and at least 64,000 tokens of context.
4. To connect n8n: in n8n turn on **Settings → Instance-level MCP**. In Nod open **Apps**, click **Connect** on n8n, enter the n8n address, and approve Nod on n8n's consent page.

Do not connect the built-in apps (Gmail, Calendar, Slack and the rest). They send content through n8n's connection service and Composio. Use **Apps → Connect MCP** with your own servers instead.

The desktop app connects the same way: **Connect to a server**, then the address and the token.

## Update

1. On GitHub, the **Stack images** workflow builds a new image within a day of each n8n release. To build now: **Actions → Stack images → Run workflow**.
2. In **Docker → Compose**, on the `nod` stack, click **Check for Updates**, then **Update**.

Each new version can change the database when it starts, and n8n calls Nod an early preview. Going back means restoring the appdata folders from a backup taken before the update.

If an update fails because the stack's layout changed upstream, compare n8n's `deployment/self-host/compose.yaml` with `compose.yaml` here; the header of `compose.yaml` lists every intended difference.

## Images on LiteLLM models

Nod can't tell from LiteLLM whether a model reads images. In Nod open **Settings → Models**, open the **…** menu beside **OpenAI-compatible**, select **Reads images**, choose the model, set **Yes** and **Save**.

## Claude accounts

Each Claude account has its own folder in `/mnt/user/appdata/nod/server-home`: `.claude` for the first and `.claude-2` for the second. A folder is signed in either by a login or by a one-year token. A token wins when a folder has both.

Run these in the Unraid terminal on AI-SERVER, with the stack running.

**Sign in with a login** (ends after a while, then run it again). It prints a link; open it in a browser signed in to that Claude account and paste the code back.

First account:

```sh
docker exec -it nod-server-1 claude auth login
```

Second account:

```sh
docker exec -it -e CLAUDE_CONFIG_DIR=/home/node/.claude-2 nod-server-1 claude auth login
```

**Sign in with a one-year token.** First make the token on a PC: run `claude setup-token`, approve it in a browser signed in to that Claude account, and copy the token it prints. Then run the command for that account here. It asks for the token without showing it and keeps any other settings in the file.

First account:

```sh
read -rsp 'Paste the token, then press Enter: ' T; echo; printf '%s\n' "$T" | docker exec -i nod-server-1 node -e 'const fs=require("fs"),d=process.argv[1],f=d+"/settings.json";let s={};try{s=JSON.parse(fs.readFileSync(f,"utf8"))}catch{}s.env={...s.env,CLAUDE_CODE_OAUTH_TOKEN:fs.readFileSync(0,"utf8").trim()};fs.mkdirSync(d,{recursive:true,mode:0o700});fs.writeFileSync(f,JSON.stringify(s,null,2)+"\n",{mode:0o600});console.log("Saved "+f)' /home/node/.claude; unset T
```

Second account:

```sh
read -rsp 'Paste the token, then press Enter: ' T; echo; printf '%s\n' "$T" | docker exec -i nod-server-1 node -e 'const fs=require("fs"),d=process.argv[1],f=d+"/settings.json";let s={};try{s=JSON.parse(fs.readFileSync(f,"utf8"))}catch{}s.env={...s.env,CLAUDE_CODE_OAUTH_TOKEN:fs.readFileSync(0,"utf8").trim()};fs.mkdirSync(d,{recursive:true,mode:0o700});fs.writeFileSync(f,JSON.stringify(s,null,2)+"\n",{mode:0o600});console.log("Saved "+f)' /home/node/.claude-2; unset T
```

**Connect it in Nod.** Open **Settings → Models**, click **Add**, choose **Anthropic**, then **Sign in with Claude** for the first account or **Sign in with another Claude account** for the second. To carry on when one plan runs out, pick a model from the other account beside **Backup**.

A first account that was connected with a login shows "signed in to a different account" after it gets a token. Remove that connection in Nod and add it again.

With a token, Claude Code reports no email address, so the second account is listed as **Second Claude account**.

## Change the access token

Put a new value (at least 43 letters, digits, `-` or `_`) in `NOD_AUTH_TOKEN` on the stack's env tab, save, and run **Compose Up** again. The old token stops working and every browser and desktop app signs in again.

Never change `NOD_VAULT_KEY`.

## n8n's own workflows

n8n's twelve workflows in `.github/workflows/` are disabled in this fork's settings (the files are untouched). Only **Stack images** runs. If a sync from n8n brings a new workflow, disable it under **Actions**.
