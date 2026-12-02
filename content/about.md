+++
date = '2026-12-02T13:51:37-06:00'
draft = false
title = 'About'
ShowToc = false
hideMeta = true
+++

I'm a first-year Cyber Operations student at Dakota State University. I run a homelab where I build and secure real infrastructure: firewalls, 802.1X, Active Directory, reverse proxies, and ESXi. I'm working toward a career in cybersecurity.

## Homelab

## Homelab

Everything below runs in my own lab on a VMware ESXi host, built and maintained on my own time.

- **Network access control:** 802.1X on Juniper and Cisco switches, authenticating users against Active Directory through FreeRADIUS. Failed or unauthenticated devices land in a quarantine VLAN.
- **Identity:** a Samba Active Directory domain with trust-level groups and a web interface for managing user accounts.
- **Secure remote access:** internal services sit behind an Nginx reverse proxy with a wildcard Let's Encrypt certificate and are reachable only through Twingate zero-trust access. Nothing is exposed to the internet.
- **Network visibility:** Netdisco polls my switches and firewall over SNMPv3, so I can trace any device to the exact switch port it's plugged into.
- **Self-hosting:** I replaced Google Photos with Immich on my NAS, kept private behind the same proxy and firewall rules.

## Education
**Dakota State University** 

- B.S. Cyber Operations
- Minors: Network Security and Administration, and AI Cyber
- Expected Graduation: December 2029

## Activities

## Work

## Contact