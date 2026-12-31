# Skills this lab has taught me
This project is where I turn textbook ideas into hands-on practice. Here is what I have learned and why it matters in a real role.

| Skill | What I have done | Why it matters |
|---|---|---|
| **Virtualization and infrastructure** | Built a small server platform on one mini PC and gave each service its own space. | Infrastructure teams rely on virtualization to run services efficiently and keep them separate. |
| **Network security** | Set up my own firewall and router, separated the lab from the family network, and practiced controlling traffic with firewall rules, static private IPs, port forwarding, and a double NAT layout. | Shows I understand security boundaries, least privilege, and how network rules actually work. |
| **Secure remote access** | Built WireGuard VPNs with DuckDNS so I can reach the lab even when my home IP changes, and worked through a problem where the tunnel worked but a service on the other side of the network did not. | Remote access is a core systems administration skill, and it taught me to test each layer separately. |
| **Linux and containers** | Worked with a Linux server, Docker containers, and Portainer to run and manage self-hosted apps. | Practical Linux and container skills are useful in almost every infrastructure role. |
| **Web services and HTTPS** | Set up a reverse proxy that gives internal services one clean web address with trusted HTTPS. | Understanding web entry points, certificates, and browser trust is valuable for self-hosting and security work. |
| **DNS filtering** | Used AdGuard Home as part of the lab network to filter domain lookups. | DNS is a core network service, and filtering it is a practical security control. |
| **Troubleshooting** | Used logs, simple network tests, and careful elimination to find the cause of a real problem. | Employers need people who can find the cause of a failure instead of making random changes. |
| **AI-assisted operations** | Used an AI coding agent to prepare and run an SSH deployment with preflight checks, backups, validation and manual password entry. | Shows how to use automation and AI tools with clear guardrails and human approval. |
| **Documentation and communication** | Wrote the architecture, operating habits, and incident story in plain language. | Clear writing makes work easy to review, hand over, and improve. |
| **Planning for failure** | Identified backups and restore testing as the lab's biggest missing piece and planned how to fix it. | Shows I think beyond getting a service running and care about reliability. |

## A real problem I worked through
The VPN connected and some lab services loaded, but the Proxmox admin page would not. My first outside test also failed until I added DuckDNS to handle my changing public IP. The bigger clue was that the VPN network inside OPNsense is separate from the home-network side where the Proxmox dashboard lives. I restored access with a wider firewall rule, then wrote down how to tighten it later. [Read the full case study](incidents/vpn-proxmox-access.md).

I also worked through a reverse-proxy case where Caddy reached Home Assistant but the application rejected the request until its trusted-proxy setting matched the address it actually saw. [Read the Home Assistant case study](incidents/home-assistant-reverse-proxy.md).

My current roadmap and career focus are in the [main README](../README.md#what-im-working-on-next).
