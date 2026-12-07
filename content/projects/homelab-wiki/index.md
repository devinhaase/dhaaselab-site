---
title: "A Self-Hosted Homelab Wiki That AI Agents Can Read and Write"
date: 2026-12-06
description: "Wiki.js 3 and PostgreSQL 18 on a private VM, mirrored to GitHub, backed up with encryption, and opened to AI agents through a least-privilege account."
tags: ["homelab", "wiki.js", "docker", "postgresql", "mcp", "ai", "backups", "zero-trust"]
draft: false
---

I built a private documentation wiki for my homelab: Wiki.js 3 on a Debian VM, reachable only over my LAN or zero-trust VPN, mirrored to a private GitHub repo, and backed up every night with encryption. AI agents can read it and write runbooks into it, but only through a locked-down account that can't delete anything, inject scripts, or publish without my review.

## Problem

My homelab documentation lived in a pile of chat artifacts and notes. Each build had a runbook somewhere, but there was no single place to search old fixes, and nothing an AI agent could safely read or update.

I wanted four things:

- **One searchable place** for how every system was built and what broke.
- **Access from anywhere** without exposing anything to the internet.
- **AI agents that can read and write it**, without the power to delete pages, run scripts, or publish on their own.
- **Real backups**, encrypted and actually restore-tested.

Obsidian was out because syncing it across devices costs money. A self-hosted wiki with Git sync fit all four.

## Design

| Piece | Role |
|---|---|
| Wiki.js 3.8 + PostgreSQL 18 (Docker, mgmt01) | The wiki and its database |
| Nginx Proxy Manager + Unbound override | HTTPS at `wiki.dhaaselab.com` with a wildcard cert |
| Twingate | Off-site access with no open ports |
| OPNsense | Blocks direct access to the container port |
| Private GitHub repo | Markdown mirror, version history, AI access path |
| Built-in MCP server | Live access for local AI agents through a limited account |
| NAS | Encrypted nightly backups |

## Build

The wiki runs on **mgmt01**, an existing Debian 13 management VM on my ESXi host. Its 2.5 GB of free RAM was plenty, and it kept the load off my NAS, which was already busy running Immich.

**Stack:** Wiki.js 3.8.0 and PostgreSQL 18 in Docker Compose. Wiki.js 3 needs PostgreSQL 17 or newer. The database password lives in a root-only secret file that both containers mount, so it never appears in the compose file or on screen.

![Both containers up on first start](01-containers-up.png)
*Both containers started. The first database retry is just Postgres still initializing.*

**Git sync.** Wiki.js commits every page to a private GitHub repo as Markdown. It authenticates with a repo-scoped SSH deploy key, and the sync runs both ways, so pages pushed to the repo show up in the wiki on the next sync.

![First sync on GitHub](02-first-sync-github.png)
*The first sync created the `main` branch. Pages land as Markdown files with front matter.*

**Private HTTPS access.** The wiki follows the same pattern as the rest of my lab:

1. An Unbound host override points `wiki.dhaaselab.com` at my reverse proxy.
2. Nginx Proxy Manager serves it with my Let's Encrypt wildcard certificate, with Force SSL, HTTP/2, HSTS and websockets on.
3. Off-site access goes through Twingate, a zero-trust VPN, so nothing is port-forwarded.
4. An OPNsense rule blocks and logs direct LAN connections to the container's port 3000, so nobody can skip the proxy. Docker-published ports bypass the host's own firewall, which is why that rule lives on OPNsense.

![Wiki served over HTTPS](03-wiki-https.png)
*The wiki at its own hostname, over HTTPS.*

![Firewall blocking direct access](04-firewall-block.png)
*OPNsense blocking direct connections to port 3000. The green row is the wiki pushing to GitHub over SSH.*

**Lockdown.** Wiki.js 3 starts locked down: guests have zero permissions, and the login page has no sign-up link. I changed the bootstrap admin password at first login.

## AI access

AI agents reach the wiki two ways, and neither one exposes the wiki to the internet.

| Path | Used by | How it works |
|---|---|---|
| GitHub repo | Cloud AI assistants | The agent clones the private repo, writes a runbook with screenshots, and pushes. The wiki imports it on the next sync. My PC doesn't need to be on. |
| MCP server at `/_mcp` | Local agents (Claude Code now; Gemini, Codex and my own HERMES agent later) | Wiki.js 3 has a built-in Model Context Protocol server. Each agent gets its own personal access token. |

**Least privilege for the agent account.** Every MCP call acts as one dedicated `AI Agents` user, so I scoped that account tightly:

- Its group holds only the `use:mcp` permission, with no admin rights, and requires 2FA.
- Page rules allow reading and writing pages and uploading screenshots.
- **Deleting and moving pages, and changing navigation, are turned off** server-wide.
- **No Use JavaScript or Use CSS.** A prompt-injected agent could otherwise plant script in a page that runs in my browser as an admin.
- **No Review Pages.** Pages an agent creates land as drafts, so nothing goes live without my review. Every assistant edit needs a stated reason and gets an AI badge in the page history.
- Each token is scoped to pages, assets and comments only, and expires after 90 days.

![MCP tool groups](05-mcp-tools.png)
*Server-wide MCP tools: no glossary, navigation, suggest-edits, or move and delete.*

![Agent group page rules](06-agent-page-rules.png)
*The agent group can write pages and upload images, with no CSS, JavaScript, or review rights.*

![Token scopes](07-token-scopes.png)
*Each agent token reaches only pages, assets, and comments.*

![Claude Code reading the wiki over MCP](08-claude-code-test.png)
*Claude Code reading the wiki through MCP, as the limited AI Agents account.*

A guidelines page in the wiki is handed to every agent that connects. It sets the folder layout and the runbook template, and it bans secrets: agents write the name of the password-manager entry, never the value.

## Backups

A nightly script runs at 03:45 and writes two encrypted files.

- **The database.** `pg_dump` runs inside the live container and streams straight into `age` encryption. The wiki stays up, and no unencrypted copy ever touches disk.
- **The config.** A tar of the compose file and the secret file, encrypted the same way.

It writes `.part` files first and renames them only on success, so a failed run can never pass for a real backup. It keeps seven nights locally and copies everything to my NAS over rsync with a dedicated service account. It reuses the same encryption key and pattern as my reverse proxy's backup, so every machine restores the same way.

![Encrypted backup files](09-backup-files.png)
*One encrypted database dump and one encrypted config archive per night.*

**Restore test.** A backup doesn't count until it restores. I loaded the decryption key into RAM only (`/dev/shm`), decrypted the dump into a throwaway PostgreSQL 18 container, and queried the pages table: the Home page came back. Then I deleted the container and shredded the key. The next morning I confirmed the first unattended 03:45 run in the system journal.

![First unattended backup](10-nightly-backup.png)
*The first scheduled run, logged OK at 03:45.*

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| Force Sync failed: `Permission denied (publickey)` | The deploy key wasn't on the GitHub repo yet. The public key had also been pasted into the private-key field. | Added the deploy key with write access, then tested it from the shell with `ssh -T git@github.com` before retrying. That test separates a GitHub-side problem from an app-side one. |
| `age` refused the backup key: `invalid checksum` | The key was saved in my password manager without its `AGE-SECRET-KEY-1` prefix. | Rebuilt the full key line and verified it with `age-keygen -y`, which printed the matching public key. The vault now stores the complete line. |
| WSL couldn't resolve `wiki.dhaaselab.com` | WSL's DNS was hardcoded to public resolvers, so it skipped Twingate. WSL's own DNS tunnel answered only one query in three. | Pointed WSL at Twingate's resolvers first, with 1.1.1.1 as a fallback. |
| MCP connection returned HTTP 401 | The token was sent empty or pasted twice. | Read the token with `read -rsp`, checked its length, and re-added the server in the same shell. |

The lesson that applies to all four: **test each layer on its own** (the SSH key from the shell, the age key with `age-keygen -y`, DNS with `dig @server`) before blaming the application.

## Results and next steps

- One private, searchable wiki at `wiki.dhaaselab.com`, reachable from anywhere through Twingate and from nowhere else.
- Every page mirrored to GitHub, so an AI assistant can write a full runbook with screenshots and publish it to the wiki without my PC being on.
- Local agents connected over MCP through an account that can't delete, inject scripts, or publish on its own.
- Encrypted nightly backups, restore-tested, with the first unattended run verified.

**Next:** move my older runbooks (reverse proxy, 802.1X/RADIUS, Immich) into the wiki, and add a host-level rule so only the reverse proxy can reach the container port from inside the server subnet.
