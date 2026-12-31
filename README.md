# Proxmox Homelab
Transforming a used business-class mini PC into a Proxmox-powered homelab for self-hosting, networking, cybersecurity, and automation.

The mini PC currently runs OPNsense as the lab router and firewall, with AdGuard Home handling DNS filtering, while serving as a functional home server and an isolated network to experiment with, host useful applications, and develop hands-on IT and cybersecurity skills.

This repository documents my homelab setup, hardware choices, network architecture, design decisions, and overall progress. More detailed implementations and troubleshooting will be documented in separate folders as the homelab grows.

## Disclaimer
This project is intended for **learning, experimentation, and personal use**.

To minimize hardware costs and space requirements, multiple critical services are consolidated onto a single physical machine using Proxmox. While separating these services across dedicated devices can improve redundancy and fault isolation, this project prioritizes hands-on learning, experimentation, and efficient resource usage.

If the Proxmox host goes offline, all virtualized services will also become unavailable.

## Objectives
This project aims to gain hands-on experience with:
- Proxmox VE and Virtualization
- Linux administration
- Networking
- Routing, NAT, and Firewalls
- DNS and DNS filtering
- VPNs and secure remote access
- Docker and self-hosting
- Network and infrastructure monitoring
- Network security
- Identity and access management
- Infrastructure automation
- Technical documentation and troubleshooting

This repository showcases my approach to technical work, with an emphasis on service isolation, network security, controlled experimentation, and documenting troubleshooting processes and incident resolutions.

## What I've built
The [architecture page](docs/architecture.md) shows how these parts fit together and why I built them that way.

| Part of the lab | What it does | What it taught me |
|---|---|---|
| **Server platform — Proxmox** | Turns one mini PC into several separate virtual computers. | How virtualization works and why keeping systems separate matters. |
| **Lab network and firewall — OPNsense** | My own router and firewall. It separates lab traffic from the family network and decides what is allowed to connect. | Network security, traffic rules, and safe separation. |
| **DNS filtering — AdGuard Home** | Filters ads and unwanted domains for the lab network. | How DNS resolution and filtering work. |
| **App server — Debian, Docker, and Portainer** | A Debian Server VM that runs self-hosted apps in Docker containers, including Firefly III and Mealie, managed through a simple web dashboard. | Linux basics, containers, persistent app data, and running my own services. |
| **Web front door — Caddy** | Gives internal services easy web addresses with trusted HTTPS (the padlock in the browser). | How secure web access, certificates, and reverse proxies work. |
| **Remote access — WireGuard VPN** | Creates an encrypted tunnel so I can reach the lab when I am away from home. | Secure remote access, dynamic DNS, and why a firewall still decides what I can reach. |
| **Smart home — Home Assistant** | Runs home automation, including a smart thermostat. | Connecting systems together and running home automation. |

## Hardware
![HP ProDesk Mini](docs/images/hp-prodesk-mini.jpg)

| Component | Specification |
|-----------|---------------|
| Model | HP ProDesk 400 G4 Mini |
| CPU | Intel Core i5-8500T @ 2.1GHz |
| RAM | 16 GB DDR4 |
| Storage | 1 TB NVMe SSD |
| Ethernet Ports | 1 built in + USB to Ethernet Adaptor |

## Skills this project shows
- **Infrastructure and virtualization:** building a small server platform from scratch and running several systems on it.
- **Network security:** creating a separate lab network, controlling traffic with firewall rules, and using DNS filtering.
- **Linux and self-hosting:** working with a Linux server, containers, and web-based management tools.
- **Secure web access:** setting up a single front door for internal services and understanding how browser trust and certificates work.
- **Troubleshooting with evidence:** using logs and step-by-step tests to find the cause of a problem instead of guessing. See the [VPN case study](docs/incidents/vpn-proxmox-access.md) and the [Home Assistant reverse proxy case study](docs/incidents/home-assistant-reverse-proxy.md).
- **AI-assisted operations:** using an AI coding agent to prepare and run reviewed deployment steps while keeping password entry and approval with me. See [How I used an AI agent for an SSH deployment](docs/ai-assisted-deployment.md).

For a fuller breakdown, see [Skills this lab has taught me](docs/skills.md).

## What I'm working on next
1. Explore single sign-on (one login for multiple apps) using Authentik
2. Set up backups and test restoring them.
3. Make update checks a reliable routine.
4. Build a separate Windows Server lab to practice identity and access management.

## Explore the repo
| File | What it covers |
|---|---|
| [docs/architecture.md](docs/architecture.md) | A closer look at each part of the lab and why I built it that way. |
| [docs/operations.md](docs/operations.md) | How I check and look after the lab, and how I troubleshoot. |
| [docs/incidents/vpn-proxmox-access.md](docs/incidents/vpn-proxmox-access.md) | A real problem I solved: the VPN connected, but one admin page would not load. |
| [docs/incidents/home-assistant-reverse-proxy.md](docs/incidents/home-assistant-reverse-proxy.md) | A real problem I solved: the reverse proxy reached Home Assistant, but Home Assistant refused the request. |
| [docs/ai-assisted-deployment.md](docs/ai-assisted-deployment.md) | How I used an AI agent to help deploy Firefly III and Mealie over SSH, with manual password entry, preflight checks, backups and validation. |
| [docs/backup-and-recovery.md](docs/backup-and-recovery.md) | My plan for protecting the lab and testing restores. |
| [docs/skills.md](docs/skills.md) | The skills this project has taught me and where I use them. |

## Privacy
Passwords, keys, public addresses, and other sensitive details are left out of this repository. The lab is described in plain language, not as a copy-paste configuration guide.

## Career focus
I am building toward roles in **identity and access management (IAM), infrastructure engineering, systems administration, and automation**. 
I am currently studying for **CompTIA Security+**; CCNA is planned for later, not as an immediate step.
My other planned projects are a separate enterprise IAM lab and a self-hosted AI assistant.
