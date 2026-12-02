+++
date = '2026-12-02T13:51:37-06:00'
draft = false
title = 'About'
ShowToc = false
hideMeta = true
+++

I'm a first-year Cyber Operations student at Dakota State University. Outside class I build and secure a homelab that runs like a small company network, and I'm working toward a career in cybersecurity.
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

- **UND CyberHawks CTF 2026:** my team qualified online and placed top 20 at the in-person finals at the University of North Dakota.
- **Cyber Conquest build team:** I help build the physical cable-patch board challenge for DakotaCon, DSU's cyber competition.
- **IEEE CARS conference:** attended at UND alongside the CTF finals.
- **DSU clubs:** Computer Club and CTF Club.

## Work

- **IronGrid Technologies (independent IT contractor):** contracted by the City of Blue Earth to support the municipal pool and Faribault County Fitness Center: workstation setup and Windows updates, printers, Wi-Fi and network testing, the existing security-camera system, ProCare facility software, and seasonal readiness checks before opening.
- **Blue Earth Swimming Pool (2023–present):** shift manager since 2025, plus lifeguard, swim lesson instructor and substitute water aerobics instructor. Red Cross Lifeguard, First Aid/CPR and Water Safety Instructor certified.

## Contact

The best way to reach me is email: [devin@dhaaselab.com](mailto:devin@dhaaselab.com)

You can also find me on [GitHub](https://github.com/devinhaase) and [LinkedIn](https://www.linkedin.com/in/devin-haase-3a0303187/).



