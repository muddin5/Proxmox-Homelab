# How I used an AI agent for an SSH deployment

I used an AI coding agent (OpenCode) as an assistant for a real change in my homelab: deploying **Firefly III** for personal budgeting and **Mealie** for recipes on the Debian Docker VM, then adding reverse-proxy entries in Caddy so both are reachable through internal HTTPS names. This page describes how the work was split between me and the agent, the guardrails we used, what I verified, and what is still left to do.

## What the agent did — and what I did

The agent did not receive my passwords or run unattended with access to my machines. I stayed the operator throughout:

- I approved the goal and the change I wanted.
- The agent prepared the Compose files and the remote steps, including preflight checks, backups and rollback behavior.
- The agent opened a visible Terminal window and started the SSH sessions. I typed each SSH and `sudo` password myself at the prompts.
- The agent never guessed or tested passwords. No credentials were saved in the scripts, the prompt, the logs or this repository.
- I reviewed the results and decided how to continue when a step failed.

The first run completed the Debian Docker VM step but could not reach Caddy because SSH was not enabled on that container yet. I enabled SSH myself and asked for the Caddy-only step to be rerun. The agent did not repeat or disturb the Docker deployment that had already worked.

## The deployment, briefly

On the **Debian Docker VM**, the agent first checked Docker and Docker Compose, the running containers, and whether the target ports, directories and container names were already in use. It then created two stack directories:

- **Firefly III with MariaDB**, using persistent volumes for uploads and the database, and a private `.env` file for the application key, database password and cron token. The secrets were generated on the host with OpenSSL and not printed to the terminal.
- **Mealie** as a single container with a persistent data volume.

Both applications were started with `docker compose up -d`. The agent checked the loopback endpoints and container health: Firefly III returned a redirect, Mealie returned HTTP 200, and the database and Firefly containers reported healthy.

On the **Caddy LXC**, the agent backed up the existing Caddyfile, added two internal HTTPS site blocks that proxy to the new host ports, formatted and validated the configuration, and reloaded Caddy only after validation passed. Local diagnostic requests through Caddy returned the expected responses, and DNS lookups against AdGuard resolved both internal names to the Caddy container. If validation had failed, the script would have restored the backup instead of reloading.

## Guardrails that made the change safer

- **Visible, interactive terminal:** commands ran over SSH in a Terminal window I could watch; password prompts were answered by me.
- **No stored credentials:** SSH and `sudo` passwords never appeared in the script or the repository. Generated application secrets stayed in the host's permission-restricted `.env` file.
- **Read-only checks first:** the script stopped if a target port was busy or if the target directories or containers already existed.
- **Backup before editing:** the Caddyfile was copied before any changes were made.
- **Validate before reload:** `caddy validate` ran before `systemctl reload caddy`, with automatic restore of the backup on failure.
- **Separate stages:** when the Caddy step failed, only the Caddy step was rerun.
- **Local run log:** output was kept locally for review, not published with secrets or internal details.

## Where the setup stands

Both apps respond through Caddy in local diagnostic tests from the Caddy container, and AdGuard resolves their internal names. Still to verify or finish in a normal browser:

- certificate trust without skipping verification and normal login
- replacing Mealie's default admin credentials and creating the Firefly III admin account
- backup and restore testing for both apps, especially a database-consistent dump for Firefly III

The Compose files currently use rolling image tags, so pinning specific versions is a later hardening step.

## Using AI for the Git/GitHub side too

I also used the same kind of AI coding harness (OpenCode) to draft this documentation and prepare the repository changes. The working rule is the same: the agent can inspect the repository, propose and edit files, and run local Git commands when asked, but I review the diff and decide when to commit and push. GitHub authentication stays with me. The AI reduces typing and helps catch documentation mistakes; it does not replace my responsibility for what gets published. At the time of writing, these changes have been prepared locally and not pushed.

## What I learned

- **An AI agent is most useful as a careful assistant.** It can turn a request into repeatable scripts with preflight checks and rollback, while I keep control of credentials and approval.
- **Guardrails matter more than clever commands.** A visible terminal, manual password entry, stopping on unexpected state, and backing up and validating before reload all reduced the risk.
- **Staging the work helped.** One failure — SSH not enabled on Caddy — did not undo or repeat the part that already worked.
- **Test evidence should stay honest.** A diagnostic request through Caddy and a DNS lookup are not the same as a browser check of certificate trust, login and backups.
