+++
date = '2026-12-03T13:15:19-06:00'
draft = false
title = 'Homelab'
ShowToc = false
hideMeta = true
+++

This is the homelab where I build and break real infrastructure to learn. I built it to practice the networking and security skills I'll use in my career, on real equipment instead of just in class.

## Hardware

- OPNsense firewall on a repurposed WatchGuard appliance
- Minisforum MS-A2 running VMware ESXi 8
- UGREEN DXP4800 NAS (RAID 1 HDD + RAID 1 SSD)
- Juniper EX2200-C and Cisco Catalyst 3750 switches
- Two Ruckus R600 access points, meshed together with Ruckus Unleashed
- Raspberry Pi running the Twingate connector

## Virtual Machines

These run on the ESXi host:

| VM | Role |
| --- | --- |
| dc01 | Samba Active Directory domain controller for `ad.dhaaselab.com`; holds user accounts and groups and serves DNS for the domain |
| mgmt01 | Management server running LDAP Account Manager (web UI for AD users) and Netdisco (switch port map) |
| radius01 | FreeRADIUS server joined to AD; checks 802.1X logins from the switches and Wi-Fi |
| proxy01 | Nginx Proxy Manager reverse proxy with a wildcard certificate; publishes the NAS, ESXi and Netdisco by name over Twingate |
| web01 | Builds and previews this website with Hugo |

## How It's Secured

- **Segmentation:** VLANs separate the network, and devices that fail login land in a quarantine VLAN with no access
- **Zero-trust remote access:** Twingate grants access to one service at a time; no ports are open to the internet
- **802.1X:** every wired and Wi-Fi device must log in with an AD account before it gets network access
- **Hardened servers:** every VM uses key-only SSH with root login disabled, and installs security updates automatically