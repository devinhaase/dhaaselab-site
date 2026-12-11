---
title: "Homelab Monitoring & Alerting: Uptime Kuma, Signal and Defense in Depth"
date: 2026-12-11
description: "35 services monitored with alerts over Signal, Telegram and a Google Sheet log, an off-site dead man's switch, SSO in front of the dashboard, least-privilege firewalling, and encrypted, restore-tested backups."
tags: ["homelab", "monitoring", "uptime-kuma", "signal", "authentik", "twingate", "docker", "iptables", "backups", "zero-trust"]
draft: false
---

## Summary

I built a monitoring and alerting system for my homelab that watches **35 hosts and services**, sends alerts over **three independent channels** (Signal, Telegram and a Google Sheet log), and has an outside watcher that still alerts me if the whole house loses power or internet. All of it is locked down: the admin UI sits behind SSO with MFA, the APIs only accept connections from the hosts that need them, nothing is exposed to the internet, and every component has an encrypted, restore-tested backup.

Along the way I found and fixed a real access-control gap in my remote-access setup. Traffic through my zero-trust connector was quietly bypassing host firewall rules.

![All monitors up](01-kuma-monitors-all-up.png)

**Role:** Solo build (design, implementation, documentation) · **Date:** December 2026
**Stack:** Uptime Kuma 2.5 · signal-cli-rest-api · Docker · Nginx Proxy Manager · Authentik (forward auth) · Twingate · OPNsense / Unbound · iptables (DOCKER-USER) · age encryption · Google Apps Script · Telegram Bot API · VoIP.ms · Healthchecks.io · Python / Bash


---

## Goals

1. Know within about a minute when anything in the lab goes down, and be able to tell an ISP outage from a dead switch from a crashed VM.
2. Get alerts somewhere I'll actually see them: no email, no SMS paperwork.
3. Still get alerted when the lab itself, including the monitoring box, is offline.
4. Treat the monitoring stack like production: least-privilege access, SSO, encrypted backups, documented runbooks.

---

## Architecture

```
                 ┌──────────────────────── Home lab ────────────────────────┐
                 │                                                          │
 Hosts / VMs ◄───┤  Uptime Kuma (Raspberry Pi)  ── ping 30 s / HTTP 2 min   │
 switches, APs   │      │  DOWN after 2 consecutive failures                │
 web UIs         │      ├──► Telegram bot ───────────────────────► phone    │
                 │      ├──► Google Apps Script webhook ──► Sheet log       │
                 │      ├──► signal-cli REST API (mgmt01) ─────────► phone  │
                 │      └──► heartbeat every 60 s ──┐                       │
                 │                                  │                       │
                 │  NPM (proxy01) ── kuma.dhaaselab.com ── Authentik SSO    │
                 │                └─ status.dhaaselab.com (status page only)│
                 └──────────────────────────────────┼───────────────────────┘
                                                    ▼
                              Healthchecks.io (off-site) ── no heartbeat
                              for 6 min ──► Telegram + email
```

Remote access is LAN or Twingate only. Nothing is port-forwarded.

---

## What I built

### 1. Monitoring with tuned thresholds
- **35 monitors:** ping checks for switches, APs, the firewall, NAS and VMs (every 30 s); HTTP checks for every internal web UI and my public sites (every 2 min, with certificate checks on the public ones).
- **One retry before alerting**, so a monitor only goes DOWN after two consecutive failures. That cuts false alarms without slowing real detection.
- **Diagnostic checks:** pings to 1.1.1.1 and 8.8.8.8 and a DNS query against my Unbound resolver. When everything goes red, these show whether it's the ISP, DNS or the lab itself.
- I bulk-created the first 36 monitors by driving Kuma's own socket.io API from the browser console instead of clicking through 36 forms.

### 2. Three alert channels plus an outside watcher
- **Telegram** for reliable push that doesn't depend on my infrastructure.
- **Signal** through a self-hosted signal-cli REST API on its own VoIP number, end-to-end encrypted. Signal messages travel over the internet rather than SMS, so no carrier 10DLC registration was needed.
- **Google Sheets** as a permanent, readable log: an Apps Script webhook writes each event as a colour-coded row (newest first), with a summary tab ranking which monitors fail most.
- **Healthchecks.io dead man's switch:** Kuma checks in every minute. If check-ins stop because of power, ISP or a dead Pi, the off-site service alerts me.

![Telegram alerts](03-telegram-down-up.png)
![Sheet log: DOWN](04-sheet-down-row.png)
![Sheet log: UP](05-sheet-up-row.png)
![Signal alerts on the phone](06-signal-alerts-on-phone.png)

### 3. Daily summary and backup-failure alerts
- A Python script sends a **7:02 AM Signal summary**: monitors up/down (from the status page API), whether each of the five nightly backups landed on the NAS in the last 26 hours (checked over rsync), and disk usage.
- Every backup job's cron line ends with `|| notify-signal.sh "<job> FAILED"`, so **a failed backup messages me** from whichever host it ran on.

![Morning summary](07-morning-summary.png)

### 4. Status page for a wall display
- `status.dhaaselab.com` shows the lab status page with **no login**, but only on the LAN or Twingate.
- The reverse proxy passes only the status-page paths. Any request for Kuma's admin pages on that hostname is redirected to the SSO-protected hostname.

![Lab status page](02-lab-status-page.png)

---

## Security decisions

| Control | What it does |
|---|---|
| **SSO in front of an app with no SSO** | Kuma has no OIDC support, so Authentik forward auth at the reverse proxy gates `kuma.dhaaselab.com`. Only the `net-admins` AD group gets through, with password + MFA, and Kuma's own login + TOTP is a second layer. A non-admin account is denied before Kuma ever loads. |
| **Least-privilege network access** | iptables rules in Docker's `DOCKER-USER` chain: Kuma's port only accepts the reverse proxy; the Signal API only accepts the Kuma Pi and the proxy host. Containers publish on IPv4 only, because the rules are IPv4. |
| **Zero-trust port limits** | Twingate resources restricted to the ports actually needed (see the finding below). |
| **Encrypted, tested backups** | Kuma and Signal data are backed up nightly with age public-key encryption to the NAS, 7 copies kept. Both restores were tested by decrypting with the private key in RAM only, then shredding it. |
| **Secrets hygiene** | Bot tokens, webhook URLs, PINs and keys live in Bitwarden; screenshots are redacted; nothing sensitive is in the documentation. |
| **Pinned versions** | Container images pinned to exact versions (no `latest`), with monthly update reminders. |

![Authentik denying a non-admin](08-authentik-denied-non-admin.png)
![Unauthenticated paths limited to the status page](09-authentik-unauthenticated-paths.png)

---

## Finding: zero-trust traffic bypassing host firewall rules

After locking the Signal API to the Kuma host's IP, I tested from my laptop expecting a block, and got **HTTP 200**. A packet capture showed why: my laptop's connection reached the server **from the Twingate connector's IP**, which runs on the same Raspberry Pi as Kuma. Any host rule that trusted that IP also trusted every remote user, and the server's Twingate resource allowed every port.

**Fix:** restricted the server's Twingate resource to TCP 22 only. Retest: connection blocked (`000`). I then logged the same exposure for every other whole-server resource as follow-up work.

**Lesson:** with zero-trust connectors, "only allow host X" rules have to account for the connector's address, and the resource definitions need explicit port limits.

![tcpdump showing the connector as source](10-tcpdump-twingate-finding.png)
![Twingate resource limited to SSH](11-twingate-port-restriction.png)
![DOCKER-USER rules](12-docker-user-rules-mgmt01.png)
![Direct access blocked from another server](13-direct-access-blocked.png)

---

## Problems I solved

- **Signal wouldn't register from the server.** signal-cli kept getting `403` and then `429 Rate Limited`. I found from the project docs that the captcha token must be sent without its `signalcaptcha://` prefix, but even correctly formatted, Signal's anti-abuse checks rejected the VoIP number from a third-party client. **Solution:** registered the number in the official Signal app on an Android emulator, then linked the server as a secondary device by feeding the QR code to the emulator's virtual camera. Getting the emulator online meant overriding its DNS, because it had inherited a campus resolver that didn't answer.
- **A container swap took monitoring down for two minutes.** I chained a `docker rm` after a compose command that failed because the plugin wasn't installed. **Lesson:** verify before anything destructive, and never chain a removal after an untested step. Recovered with `docker run` against the existing volume, with no data lost.
- **"Connection refused" on a new hostname.** I traced it with `Resolve-DnsName` (which, unlike `nslookup`, goes through Twingate) and by testing from the connector host. Root cause: the Twingate resource port was typed `433` instead of `443`.
- **The Apps Script webhook returned 401.** The HTML response was a Google sign-in page, meaning the deployment wasn't set to "Anyone". Fixed the deployment access and redeployed a new version.

---

## Backups and recovery

![Kuma backup run](14-kuma-backup-run.png)
![Kuma restore test](15-kuma-restore-test.png)

Each run stops the container for a few seconds so the SQLite database isn't copied mid-write, then encrypts with age, rsyncs to the NAS and prunes to 7 copies. The restore test confirmed the decrypted database is a valid SQLite file.

---

## Results

- 35 services monitored, with alerts typically within about a minute on three channels.
- Live outage test: VM shut down → alerts on Signal, Telegram and the Sheet in about a minute; recovery alerts when it came back.
- Off-site detection of a total lab outage within about 6 minutes.
- Zero internet exposure; admin access needs SSO + MFA; APIs reachable only by the hosts that need them.
- All five nightly backups encrypted, monitored, and alerting on failure; restores tested.
- Every component documented in runbooks (build steps, problems and fixes, operations, security notes).

![Alert log](17-alert-log-sheet.png)
![Signal linked device](16-signal-linked-device.png)

---

## Skills demonstrated

Network monitoring design · alert tuning · Linux and Docker administration · iptables / host firewalling · reverse proxy configuration (Nginx) · SSO / forward authentication (Authentik, AD groups, MFA) · zero-trust remote access (Twingate) · DNS troubleshooting (Unbound, split DNS) · packet capture analysis (tcpdump) · encrypted backup and restore testing (age, rsync) · API integration (REST, webhooks, Apps Script) · Python and Bash scripting · incident write-ups and technical documentation.

## What's next

- A two-way Signal bot for my AI network assistant (read-only status commands first, fixes only after an explicit "approve").
- SSH login and Authentik security alerts to Signal.
- FreePBX with voice-call alerts for critical outages.
- Port limits on the remaining whole-server Twingate resources.
