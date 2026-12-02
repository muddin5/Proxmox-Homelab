# Proxmox-Homelab

Transforming a used business-class mini PC into a Proxmox-powered homelab for self-hosting, networking, cybersecurity, and automation.

The goal is to virtualize core networking services (OpenWrt/OPNsense, AdGuard Home), while building a functional home server and an isolated network to experiment with, host useful applications, and develop hands-on IT and cybersecurity skills

This repository documents my homelab setup, hardware choices, network architecture, design decisions, and overall progress. More detailed implementations and troubleshooting will be documented in separate repositories as the homelab grows.

---

# Disclaimer

This project is intended for **learning, experimentation, and personal use**.

To minimize hardware costs and space requirements, multiple critical services are consolidated onto a single physical machine using Proxmox. While separating these services across dedicated devices can improve redundancy and fault isolation, this project prioritizes hands-on learning, experimentation, and efficient resource usage.

If the Proxmox host goes offline, all virtualized services will also become unavailable.

---

# Objectives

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

---

# Hardware

## Mini PC

*(Insert photo here)*

### Specifications

| Component | Specification |
|-----------|---------------|
| Model | HP ProDesk 400 G4 Mini |
| CPU | Intel Core i5-8500T @ 2.1GHz |
|Storage | 1TB SATA M.2 SSD |
| RAM | 16 GB DDR4 |
| Storage | 1 TB NVMe SSD |
| Ethernet Ports | 1 built in + USB to Ethernet Adaptor |
