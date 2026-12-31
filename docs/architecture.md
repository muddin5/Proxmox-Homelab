# Homelab Architecture
The homelab is a small, private server environment built on a repurposed mini PC running Proxmox VE.

The physical host runs several virtualized systems, each serving a specific purpose. A dedicated OPNsense VM acts as the homelab’s router and firewall, creating a double NAT configuration behind the household router.
This setup is intentional, allowing me to experiment with networking, self-hosting, and infrastructure management in a controlled environment while minimizing the risk of disrupting the family’s network.

## Layout

```text
ISP Modem / Router
        │
        ▼
HP ProDesk Mini running Proxmox
        ├── OPNsense VM
        │   ├── Firewall and router
        │   ├── VLAN and DHCP management
        │   └── WireGuard VPN (remote access)
        │
        ├── Debian Server VM
        │   ├── Docker applications
        │   ├── Portainer
        │   ├── Mealie
        │   └── Firefly III
        │
        ├── Caddy LXC
        │   ├── Reverse proxy
        │   └── Internal HTTPS certificates
        │
        └── Home Assistant VM
```

### The mini PC and Proxmox
Proxmox is the platform that lets one physical computer act like several separate machines. Some are full virtual computers; others are lightweight containers for a single service. Hardware details and a photo are in the [main README](../README.md#hardware).

### OPNsense: router, firewall, and VPN
OPNsense is the lab's own router and firewall, running as a virtual machine. It is the gate between the family network and the lab network.

Role of the OPNsense VM includes:
- **Route traffic** between the lab network and the home network.
- **Enforce firewall rules** that decide what is allowed to connect.
- **Share the home internet connection** safely with lab devices.
- **Run the WireGuard VPN** for remote access.
- **Filter DNS requests** with AdGuard Home, which can block unwanted domains.

I built it this way so I could practice real network security without changing the family's main router. The tradeoff is that the firewall is another virtual machine on the same host, so an outage takes the whole lab network down with it. Same-host fallback is not real high availability.

### Debian, Docker, and Portainer: the app server
A Debian Linux virtual machine runs Docker. Docker packages each service into its own container so apps stay separated and are easier to rebuild. Portainer gives me a web dashboard for viewing and managing those containers. Firefly III (personal budgeting, backed by a database) and Mealie (recipes) run there in their own containers with persistent storage, and Caddy provides each with an internal HTTPS address.

Keeping apps on their own virtual machine separates them from the firewall and the web front door. The tradeoff is that everything still shares the same 16 GB of memory, so I have to be mindful of what runs at once.

### Caddy: one secure web front door
Caddy runs in its own lightweight container and acts as a reverse proxy. That means it gives internal web services one consistent address and forwards each request to the right place. It also handles HTTPS, which is why browsers show a padlock.

A local certificate lets my MacBook trust the internal HTTPS pages. That trust has to be set up on each device, and the private key behind it must stay private.

### WireGuard: secure remote access
WireGuard creates an encrypted tunnel from a device outside the home back to the OPNsense firewall. Connecting to the VPN makes that device a trusted visitor, but it still does not mean it can reach every service. Firewall rules decide what the visitor is allowed to open.

I chose a VPN instead of exposing admin pages to the public internet. That is safer, but it adds key management and firewall rules to look after. 

### Home Assistant: smart home
Home Assistant runs as a virtual machine on Proxmox, connected to the home-network side. It manages smart-home automation, including a smart thermostat that uses Matter.
Keeping it on the home side makes it easier for it to talk to home devices.

## Technical follow-ups
The broader roadmap is in the [main README](../README.md#what-im-working-on-next) in the "What I'm working on next" section. 
