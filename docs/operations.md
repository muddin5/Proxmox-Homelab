# How I look after the lab

Good infrastructure work is mostly steady habits. This page describes how I keep the lab organized, make changes carefully, and troubleshoot when something goes wrong.

## My rules for making changes

1. **Look first.** Check what is running and what changed before touching anything.
2. **Change one thing at a time.** If several things change at once, it becomes hard to tell what fixed or broke the problem.
3. **Know the why.** Before a change, I want to know what it should do, how I will test it, and how I will undo it.
4. **Protect the family network.** The family router and everyday devices come first. Shared network changes need approval and a way back.
5. **Keep secrets out of notes.** Passwords, keys, real addresses, and private configuration stay out of public documentation.
6. **Write it down.** A short note about what happened is worth more than trying to remember it later.

## What I check regularly

| Area | What I look for |
|---|---|
| **Server host** | Which virtual systems are running, how much memory and storage are in use, and whether anything looks unhealthy. |
| **Firewall and router** | Whether the lab and family networks are still separated, whether the expected rules are active, and whether family internet access is unaffected. |
| **Remote access** | Whether the VPN connects from outside the home, and whether each service I expect to use is actually reachable. |
| **Web front door** | Whether internal web addresses resolve, whether the padlock is trusted, and whether the right service responds. |
| **Apps** | Whether containers are running and whether their logs show errors. |
| **Updates** | What updates on its own, what needs a manual check, and whether a change should wait for a maintenance window. |
| **Backups** | Whether backups exist somewhere separate and whether a restore has actually been tested. This is my next big project. |

## A simple troubleshooting order

When something breaks, I work from the bottom up:

1. **Is the physical host on and connected?**
2. **Is Proxmox running, and are the expected systems up?**
3. **Is the firewall and router healthy?** Is the family network still fine?
4. **Is it a name or connection problem?** Can the service be reached directly?
5. **Is the app or container running?** What do its logs say?
6. **Is the web front door working?** Is the certificate trusted on this device?
7. **Record the result.** One change, one test, one note at a time.

## Using an AI agent safely

I have started using an AI coding agent for some changes, mainly to help prepare repeatable deployment steps and documentation. During a real deployment of Firefly III and Mealie, the agent opened a visible Terminal and ran SSH commands, while I typed the SSH and `sudo` passwords myself. It checked current state first, stopped on unexpected files or busy ports, backed up the Caddyfile, validated the configuration, and restored the backup if validation failed. I decide what gets changed and what gets pushed. [Read how that deployment was handled](ai-assisted-deployment.md).

## Testing in layers

Each layer can fail on its own: the tunnel, the device's route, the firewall rule, and the service itself. Fixing one does not prove the others are fine. [Read how that worked in the VPN case study](incidents/vpn-proxmox-access.md), and how name resolution, TLS, NAT and application trust each played a part in the [Home Assistant reverse proxy case study](incidents/home-assistant-reverse-proxy.md).
