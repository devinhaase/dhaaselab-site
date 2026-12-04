+++
date = '2026-12-03'
draft = false
title = 'Building dhaaselab.com: A Secure Static Portfolio'
summary = "Built and published this site from a hardened Debian VM in my homelab: Hugo, GitHub and Cloudflare Pages, with secret scanning on every commit, a repo-scoped deploy key, and security headers rated A. Nothing is hosted from my home network."
tags = ['Hugo', 'Cloudflare Pages', 'GitHub', 'gitleaks', 'Debian', 'Security Headers', 'CSP']
+++

## Overview

I wanted one public place for my homelab write-ups that an employer could find, without opening a single port into my home network. The result is this site: a static Hugo site built on a hardened Debian VM, stored in a public GitHub repo, and served by Cloudflare Pages.

**Goal:** a professional portfolio that is fast, cheap to run, and safe by design. That meant no server-side code, no secrets in the repo, and no path from the public site back into the lab.

**Outcome:** live on December 3, 2026 at `dhaaselab.com`. It has a security headers grade of A, a `security.txt`, a fully scanned Git history, and automatic deploys on every push.

![The finished home page](home-page.png)

## Architecture

| Piece | Choice | Why |
| --- | --- | --- |
| Build box | `web01`, a Debian 13 server VM on VMware ESXi | Always on and reachable from college over Twingate; my laptop isn't always on |
| Editing | VS Code Remote-SSH into web01 | The files live on the VM; any laptop is just a screen |
| Site generator | Hugo 0.170.1 with the PaperMod theme (git submodule) | Static HTML only, so there is no server code to attack |
| Source control | GitHub repo `devinhaase/dhaaselab-site` | Version history, and the trigger for deploys |
| Hosting | Cloudflare Pages with a custom domain | Free, automatic HTTPS, and no exposure of my home network |

The flow is: I edit on web01 over Twingate, then commit (gitleaks scans for secrets) and push to GitHub. Cloudflare Pages builds with Hugo and serves dhaaselab.com. Visitors only ever reach Cloudflare.

## Steps

### 1. Build and harden the build VM

I created `web01` on ESXi with 2 vCPU, 2 GB RAM and a 20 GB disk, on my server VM network. It runs Debian 13 with no desktop, only the SSH server and standard utilities.

![web01 created in ESXi](web01-vm.png)

![Debian software selection with only SSH server and standard utilities](web01-no-desktop.png)

After install I fixed the same DVD-install leftovers I'd hit on an earlier VM: a `cdrom` apt source and a stray `dhcpcd` client that can add a second address. Then I confirmed one static address and the right DNS.

![One static address, correct DNS and hostname](web01-network.png)

Then I hardened SSH and patching:

- Created a new ed25519 key and verified the server's host key fingerprint on the console before trusting it
- Turned off password and keyboard-interactive login and root login, set `AllowUsers` to my account only, and limited attempts with `MaxAuthTries 3`
- Turned on `unattended-upgrades` for automatic security updates
- Took ESXi snapshots before and after hardening

![Password login refused: publickey only](ssh-password-denied.png)

![Effective sshd settings](sshd-hardening.png)

![unattended-upgrades allowing the Debian-Security origin](unattended-upgrades.png)

### 2. Least-privilege remote access

My first Twingate resource for web01 opened TCP 80, 443 and 22 plus UDP 443, which was more than anything on the VM uses. I cut it down to exactly what runs there: **TCP 22** for SSH and **TCP 1313** for the Hugo preview.

![First draft: too many ports](twingate-before.png)

![Final: TCP 22 and 1313 only, UDP and ICMP blocked](twingate-after.png)

### 3. Install Hugo and verify it

Debian's packaged Hugo is too old for PaperMod, so I installed the official release from GitHub and **checked its SHA-256 against the published checksums** before installing.

![Checksum OK and Hugo 0.170.1](hugo-checksum.png)

Then I connected VS Code to web01 over Remote-SSH, so editing happens on the VM, not my laptop.

![VS Code connected to web01](vscode-remote-ssh.png)

### 4. Build the site by hand

I created the site with PaperMod as a git submodule and wrote `hugo.toml` myself: profile home page, menu, social links and outputs. Every page is my own Markdown: About, Projects (each project is a page bundle with its screenshots), Homelab and Résumé.

![Site skeleton with PaperMod as a submodule](site-skeleton.png)

![First successful build](first-build.png)

![First commit, with the theme stored as a submodule (mode 160000)](first-commit.png)

### 5. Make secrets hard to leak

Before anything went to GitHub, I installed **gitleaks** (also checksum-verified), scanned the entire Git history, and added a `pre-commit` hook that blocks any commit containing a secret.

![gitleaks checksum OK](gitleaks-checksum.png)

![Full history scan: no leaks](gitleaks-history-clean.png)

![The hook blocking a fake GitHub token, with the value redacted](gitleaks-blocked.png)

### 6. Push with a repo-scoped key

I created the GitHub repo as **private** first. Instead of giving web01 my whole GitHub account, I gave it a **deploy key** that can push to this one repo only, and a dedicated SSH alias with `IdentitiesOnly yes` so it never offers the wrong key. I verified GitHub's host key fingerprint against their published value before connecting.

![Private repo](github-private.png)

![Deploy key with read/write on this repo only](deploy-key.png)

### 7. Deploy on Cloudflare Pages

I connected the repo to Cloudflare Pages, but limited Cloudflare's GitHub app to **selected repositories only**. The build runs `hugo --gc --minify` with `HUGO_VERSION` pinned to match web01, so the live site builds exactly like my preview. Every push now deploys on its own.

![Cloudflare Pages deployments, one per push](cloudflare-deployments.png)

Then I pointed `dhaaselab.com` at the project. My DNS still had an old `www` record from a retired load balancer that pointed at my home IP, so I **deleted it**, attached `www` to Pages, and added a 301 redirect from `www` to the main domain.

![Old www record gone; the apex points to Pages](dns-www-removed.png)

![Redirect rule: www to the apex, 301](redirect-rule.png)

### 8. Security headers and polish

Cloudflare Pages reads a `_headers` file, which I used to set a Content Security Policy, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy and Permissions-Policy. I also added an RFC 9116 `security.txt` with my PGP key, a favicon, and a profile photo with its metadata stripped.

![securityheaders.com: grade A](securityheaders-a.png)

![security.txt](security-txt.png)

![Favicon in the browser tab](favicon.png)

### 9. Audit, then go public

Before making the repo public, I searched the built site and **every commit** for my phone number, personal email, student ID, public IPs and family account names. I also checked that the public résumé has no phone number, that no image carries GPS data, and ran gitleaks one last time. Everything came back clean, so I made the repo public and turned on GitHub's **Secret Protection and push protection** as a second layer.

![OPSEC audit: built site and full Git history clean](opsec-audit.png)

![Push protection on](push-protection.png)

![Repo public](github-public.png)

### 10. Embed the résumé

The Résumé page shows the PDF right on the page, through a small Hugo shortcode I wrote, and keeps a download link. The embed is hidden on phones, where mobile browsers can't display PDFs in a frame, so phones get just the link.

![Résumé embedded on the page](resume-embedded.png)

## Problems and fixes

| Problem | Fix |
| --- | --- |
| `hugo.toml` errors: an unquoted string, a missing `[params]` header, and a second `[[buttons]]` item without its own header ("key name is already defined") | Learned TOML's rules: strings need quotes, a key belongs to the last table header above it, and each list item needs its own `[[...]]` header. The missing `[params]` produced **no error at all**; settings were silently ignored |
| A typo (`paperSize` instead of `pagerSize`) and a number written as a string (`'2'`) | Hugo ignores unknown keys without warning, so I review config by reading it, not just by checking for errors |
| Fixed a file but the error stayed | The file wasn't saved. Hugo reads the file on disk, not the editor |
| The write-up lost all its formatting when pasted | I'd copied from a rendered preview, which strips the Markdown. Copying the raw file fixed it |
| My first gitleaks test commit wasn't blocked | I'd used AWS's official documentation example key, which gitleaks deliberately ignores. A realistic random token was blocked and redacted, so the hook works |
| On the `pages.dev` test address, the photo and most links were broken | `baseURL` points at `dhaaselab.com`, which wasn't connected yet. Adding the custom domain fixed it without changing any code |
| `www.dhaaselab.com` was "already associated with an existing project" | A half-finished attachment was left over from earlier. Removing and re-adding it let Cloudflare create the DNS record |
| `security.txt` returned 404 in the preview | Hugo's live server missed the new dot-folder. Restarting it fixed the preview, and a full build confirmed the file was included |
| Adding a header rule for `/resume/*` broke the whole Résumé page (no styling) | The pattern also matched the page at `/resume/`, so the page got a policy that blocked its own CSS. I narrowed the rule to the PDF file only |
| The embedded PDF said "refused to connect" | The PDF's `default-src 'none'` also blocked the browser's built-in PDF viewer. The PDF now gets only `frame-ancestors 'self'` and `X-Frame-Options: SAMEORIGIN`, so only my own site can frame it |
| The fix was deployed but dhaaselab.com still sent the old header | Cloudflare's edge cache was serving the cached PDF with its old headers. Comparing `pages.dev` with `dhaaselab.com` proved it, and purging that one URL fixed it |

![TOML error: unquoted value](problem-toml-quotes.png)

![TOML error: duplicate key from a missing list header](problem-toml-duplicate-key.png)

![Markdown lost after pasting from a preview](problem-markdown-lost.png)

![First gitleaks test passed because the example key is allowlisted](problem-gitleaks-example-key.png)

![Broken photo on pages.dev before the domain was connected](problem-baseurl.png)

![www already associated with a project](problem-www-already-associated.png)

![The over-broad header rule broke the page's CSS](problem-unstyled.png)

![PDF frame refused](problem-pdf-refused.png)

![Console: frame-ancestors 'none' from the cached response](problem-frame-ancestors.png)

![Headers scoped: the PDF allows same-origin framing, the rest of the site denies it](pdf-headers-scoped.png)

![After the purge: the live PDF sends frame-ancestors 'self'](pdf-headers-fixed.png)

## Security decisions

- **Static site, no backend:** nothing runs on the server, so there's no application code to exploit.
- **Nothing hosted at home:** the site lives on Cloudflare. I also removed an old DNS record that pointed at my home IP.
- **Least privilege everywhere:** a deploy key for one repo, Cloudflare's GitHub app limited to selected repos, and Twingate open only to the ports web01 actually uses.
- **Secrets can't slip in quietly:** a gitleaks pre-commit hook, a full history scan before going public, and GitHub push protection behind it.
- **Verify before trusting:** checksums on Hugo and gitleaks, plus the host key fingerprints of web01 and GitHub.
- **Strict headers, loosened only where needed:** the whole site denies framing; only the résumé PDF allows it, and only from my own domain.
- **Known trade-off:** the CSP allows `'unsafe-inline'` scripts because PaperMod's light/dark toggle uses inline scripts. Replacing them with hashes is on my list.

## Results

- `dhaaselab.com` is live with automatic HTTPS, and `www` redirects to it
- Security headers grade **A**
- Lighthouse scores around 90 or higher on every page
- Every `git push` deploys in about a minute, and a failed build leaves the last good version online
- About 30 commits of history, every one scanned for secrets

## What I'd do next

- Remove `'unsafe-inline'` from the CSP by hashing PaperMod's inline scripts
- Add a share-preview image so links look good on LinkedIn
- Publish write-ups for Netdisco, 802.1X with RADIUS, the reverse proxy and Immich
- Run a link checker as part of the build
