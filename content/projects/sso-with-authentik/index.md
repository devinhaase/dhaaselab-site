---
title: "Self-Hosted SSO With Authentik, Active Directory and Forced MFA"
date: 2026-12-06
description: "One login for my homelab's web apps: Authentik backed by Samba AD over verified LDAPS, MFA forced on every account, per-app group access, break-glass accounts, encrypted backups and a failure test."
tags: ["homelab", "sso", "authentik", "active-directory", "ldap", "oidc", "mfa", "docker", "zero-trust", "backups"]
draft: false
---

I built single sign-on for my homelab. Authentik checks every login against my Samba Active Directory, forces MFA on every account at every login, and decides per app which AD groups get in. My wiki is the first app on it. Everything stays private: it's reachable only over my LAN or a zero-trust VPN, and my critical infrastructure is deliberately left off SSO, so an outage can't lock me out.

## Problem

Every self-hosted app had its own local account, its own password and its own MFA setup, or no MFA at all. I already had Samba AD for Wi-Fi and wired 802.1X logins, but my web apps didn't use it.

I wanted:

- **One identity** for every web app, managed in AD.
- **MFA forced everywhere**, not left up to each app.
- **Access per app by group**, so a guest account can't open admin tools.
- **No new attack surface**: nothing exposed to the internet.
- **No lockouts**: if SSO breaks, I still get into everything.

**Why not Cloudflare Access?** It only protects traffic that goes through a Cloudflare Tunnel. My homelab is built the other way around, with nothing public and private access over Twingate, so it would have meant publishing private services just to put a login in front of them.

## Design

| Piece | Role |
|---|---|
| Authentik 2026.11 + PostgreSQL 16 (Docker on mgmt01) | Identity provider: login flows, MFA, OIDC for apps |
| Samba AD (dc01) | Source of truth for users, groups and passwords, read over LDAPS |
| Nginx Proxy Manager + Unbound override | HTTPS at `auth.dhaaselab.com` with my wildcard cert |
| Twingate | Off-site access with no open ports |
| `DOCKER-USER` firewall rules | Only the reverse proxy can reach the app ports |
| NAS | Encrypted nightly backups |

**Deliberately off SSO:** the firewall, the hypervisor, the NAS admin page and the reverse proxy. Authentik runs *on* that infrastructure, so it can't be the only way in.

Each system that is on SSO keeps one local **break-glass** admin account with its own password and MFA, stored in my password manager and never used day to day.

## Build

### Reusing an existing VM

Instead of building a new VM, I put Authentik on **mgmt01**, the Debian 13 management VM that already runs Docker and my wiki. I took a disk-only snapshot, raised its RAM to 8 GB, and confirmed the wiki came back up.

![Snapshot before the build](01-snapshot-pre-authentik.png)
*Disk-only snapshot before installing. It was deleted once everything passed.*

![mgmt01 at 8 GB](02-mgmt01-ram-8gb.png)
*mgmt01 after the RAM increase.*

### A read-only directory account

Authentik reads users and groups through a dedicated AD service account. A plain domain user can already read the directory, so it got **no group memberships at all** and a long random password. I tested it over LDAPS before touching Authentik.

![Service account with no groups](03-svc-authentik-account.png)
*No group memberships, Domain Users only, password never expires.*

![LDAPS test](04-ldapsearch-ldaps-test.png)
*The service account reads AD over LDAPS and sees that my account is in `net-admins`.*

### A hardened install

The official compose file reads its secrets from a `.env` file and mounts the Docker socket. I rewrote it:

- **Secrets in root-only files**, read through `file://` references, so they never appear in the compose file or on screen.
- **Pinned image versions.**
- **Only one port published.** The reverse proxy handles HTTPS.
- **No Docker socket.** Mounting it would hand Authentik root on the host if it were ever compromised.
- **The worker no longer runs as root**, and error reporting to the vendor is off.

![Hardened compose file](05-compose-hardened.png)
*No secrets in the file, pinned images, one port, no Docker socket.*

### Claiming the admin account safely

Until initial setup runs, whoever reaches the setup page first creates the admin account. I opened it through an **SSH tunnel** to the VM's localhost, so it was never reachable by anyone else. The break-glass admin got its own email, a fresh random password and TOTP.

![Setup form](07-initial-setup-form.png)
*Initial setup over the tunnel. The base URL is set to the final hostname.*

![Admin TOTP](09-akadmin-totp.png)
*TOTP on the break-glass admin right after setup.*

### Private publishing

Authentik follows the same pattern as everything else in my lab: an internal DNS override, then Nginx Proxy Manager with my wildcard certificate (Force SSL, HTTP/2, HSTS), then a Twingate resource limited to TCP 443.

![DNS overrides](10-unbound-override.png)
*Internal DNS only. These names don't exist in public DNS.*

![Proxy host SSL](11-npm-ssl.png)
*Wildcard cert, Force SSL, HTTP/2, HSTS.*

![Twingate resource](13-twingate-resource.png)
*Off-site access through Twingate, TCP 443 only.*

![Certificate valid](14-certificate-valid.png)
*A trusted certificate over Twingate.*

Once the real hostname worked, I added my **YubiKey** to the admin account. A passkey is bound to the site it was made on, so enrolling it on `localhost` during setup would have been useless.

![YubiKey and TOTP](16-akadmin-totp-and-yubikey.png)
*Break-glass admin: YubiKey as the main factor, TOTP as backup.*

### Closing the same-subnet gap

My firewall blocks other networks from reaching app ports directly. But VMs on the **same subnet** talk to each other without going through the firewall, and Docker-published ports skip the host's own firewall rules too. Docker does always check a chain called `DOCKER-USER` first, so I added rules there: only the reverse proxy may reach Authentik's port and the wiki's port. A systemd service re-applies them every time Docker starts.

![Blocked from another VM](17-bypass-blocked-web01.png)
*Another VM on the same subnet times out on both ports.*

![Allowed from the proxy](18-bypass-allowed-proxy01.png)
*The reverse proxy still gets through.*

### Syncing from Active Directory

The LDAP source reads AD over `ldaps://`, with **password writeback off**, so Authentik can never write passwords into AD. I scoped the sync tightly: only real user accounts (no computers, built-ins or service accounts) and only my three `net-*` groups.

![LDAP connection settings](19-ldap-source-connection.png)
*LDAPS, StartTLS off because the connection is already TLS.*

![Sync and connectivity](25-ldap-sync-connectivity.png)
*Sync successful, domain controller reachable. It re-syncs every 2 hours.*

![Synced groups](26-synced-groups-net.png)
*Only the three groups apps actually use.*

![Synced users](27-synced-users.png)
*Real people and a test guest. No built-in or service accounts.*

![First AD login](28-dhaase-login.png)
*Logging in to Authentik with my AD password.*

To finish the trust chain, I imported my **HomeLab CA's public certificate** into Authentik and set the LDAP source to verify the domain controller against it. Without that, the connection is encrypted but doesn't check who it's talking to, so a machine pretending to be the domain controller could collect the service account's password.

![CA imported](47-homelab-ca-imported.png)
*The internal CA imported for verification only, with no private key.*

### Forcing MFA on everyone

By default, Authentik lets accounts without an MFA device skip MFA. I changed the validation stage to **force enrollment**: anyone without a YubiKey or authenticator app has to set one up before they can finish logging in, and MFA is asked at every login. I also trimmed the allowed methods to TOTP, WebAuthn and recovery codes, dropping email and SMS.

![MFA configuration stages](30-mfa-configuration-stages.png)
*Users choose a security key or an authenticator app at enrollment.*

![Forced enrollment](32-forced-mfa-enrollment.png)
*An account with no MFA device is stopped here on its next login.*

### First app: the wiki over OIDC

The wiki gets its own OAuth2/OpenID provider in Authentik:

- **Confidential client** with a strict redirect URI.
- **Only the Authorization Code and Refresh Token grants.** Every grant type was enabled by default, including the Password grant, which lets an app send a username and password straight to the identity provider and skip MFA entirely.
- **A group binding**, so only `net-admins` can open the wiki through SSO.

![Every grant type on by default](35-problem-all-grant-types.png)
*The provider's defaults. Everything except Authorization Code and Refresh Token was turned off.*

![Group binding](37-binding-net-admins.png)
*Only members of net-admins can use this app.*

On the Wiki.js side, I chose the OIDC strategy, not LDAP. With LDAP, the wiki would take my AD password itself and skip Authentik's MFA. I also turned on "Trust X-Forwarded Proxy Headers", which is safe here because only the reverse proxy can reach the wiki's port. Both login methods stay visible for now, with the local one kept as break-glass.

![Wiki login providers](41-wiki-login-providers.png)
*Local login stays available as break-glass alongside Authentik.*

![MFA during wiki login](45-sso-totp-prompt.png)
*Signing in to the wiki goes through Authentik and asks for my TOTP code.*

![Logged in through SSO](46-wiki-logged-in-sso.png)
*Back in the wiki, logged in through SSO.*

## Backups and the failure test

**Backups.** A nightly script dumps the database from the running container and tars the config folder, streaming both straight into `age` encryption, so nothing unencrypted touches disk. It writes `.part` files and renames them only on success, keeps seven nights locally and copies them to my NAS. It's separate from the wiki's backup script, so one failing can't stop the other.

**Restore test.** I loaded the decryption key into RAM only, restored the dump into a throwaway PostgreSQL container and queried the users table. All six accounts came back. Then I deleted the container and shredded the key.

![Restored users](49-restore-users.png)
*Every account restored from the encrypted backup.*

![Config archive and cleanup](50-restore-config-cleanup.png)
*The config archive holds the compose file and both secrets. Afterward the test container was removed and the key shredded.*

**Failure test.** I stopped Authentik to prove an outage can't lock me out. The SSO hostname returned a 502, the wiki's local break-glass login still worked, and the infrastructure that's off SSO was untouched.

![502 with Authentik stopped](51-failure-test-502.png)
*With Authentik stopped, the proxy returns 502 and SSO logins fail as expected.*

The test also caught a real gap: **the wiki's break-glass admin had no 2FA.** I fixed it on the spot and verified it on the next login. That's the value of testing failure on purpose.

![Break-glass admin with 2FA](52-wiki-admin-2fa.png)
*The wiki's local admin after the fix.*

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| Server and worker crash-looped: `Permission denied: /run/secrets/pg_pass` | I mounted the root-only secrets folder into containers that run as a non-root user. | Opened the folder itself (755) and kept its parent root-only, so the host stays protected. |
| The setup page said "Request has been denied" | The new version moved initial setup from its old URL to the root URL. | Used the root URL, as the message on screen said. |
| Windows tried to save the passkey to Windows Hello | Windows defaults to a passkey stored on the PC, which only works from that PC. | Chose **Change → Security key** so it went on the YubiKey. |
| "PINs don't match" when creating the YubiKey PIN | Touching the YubiKey while a text box has focus types a one-time code into it, like a keyboard. | Typed the PIN by hand and touched the key only when asked. |
| The first sync pulled 41 groups, including Domain Admins, plus the service accounts | The filters were too broad, and service accounts could have logged in to Authentik. | Tightened both filters, ran one sync with "delete not found" on, then turned it back off so a directory outage can never wipe users. |
| Every OIDC grant type was on, including Password | That's the provider's default. | Left only Authorization Code and Refresh Token. |
| The wiki couldn't create my SSO account | Wiki.js matches SSO logins by email, and my AD account had no `mail` attribute. | Added the email in AD (the source of truth) and re-synced, instead of editing it in Authentik, where the next sync would overwrite it. |
| The wiki's break-glass admin had no 2FA | It was missed during the original wiki build. | Caught by the failure test; added and verified. |

The lesson running through all of them: **fix things at their source and test each layer on its own.** The data belongs in AD, the trust comes from my own CA, and the only way to know a break-glass account works is to break the primary path.

## Results and next steps

- One login for my web apps: my AD account plus MFA, forced on every account at every login.
- Access per app by AD group, with guest accounts unable to reach admin tools.
- Nothing new exposed: internal DNS, Twingate only, and only the reverse proxy can reach the app ports.
- Verified LDAPS against my own CA, password writeback off, no Docker socket, Password grant off.
- Break-glass accounts with MFA on every system that's on SSO, proven by a failure test.
- Encrypted nightly backups with a passing restore test.

**Next:** move more apps onto SSO (my photo library, and a login page in front of tools that have no login of their own), send Authentik's logs to my SIEM, and harden the systems that stay off SSO, starting with an MFA re-check on my VPN's admin resources.
