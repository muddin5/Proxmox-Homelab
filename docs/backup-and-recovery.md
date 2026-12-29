# Backup plan
Backups are the next big improvement I want to make to the lab. The whole lab runs on one mini PC with one drive, so a copy saved on the same drive is not enough. A backup only really counts once it is stored somewhere separate and I have tested restoring it.

## What I plan to protect
| Priority | What | Why |
|---|---|---|
| 1 | Firewall and router settings | Rebuilding the network from memory would be slow and easy to get wrong. |
| 2 | The virtual machines and containers | Restoring a whole system is much faster than reinstalling everything. |
| 3 | The web front door settings and certificates | Restores internal HTTPS without starting over. The private key must stay protected. |
| 4 | DNS settings | Brings back internal names and web addresses. |
| 5 | App data and database backups | Restores the self-hosted apps with their information intact. Database-backed apps need a proper database dump, not just a copied file. |
| 6 | Home Assistant settings | Restores smart-home setup and automations. |

## How I plan to store them
- Keep backups encrypted and store them on a separate device, ideally with one copy off-site.
- Keep the backup password separate from the backup itself and out of this repository.
- Treat configuration backups as private because they can reveal how the network is built.

## How I would restore
Restore in the order things depend on each other:
1. Network access — the firewall and router settings.
2. DNS — so names resolve.
3. Storage — if a storage service is needed.
4. Databases — before starting the apps that use them.
5. Apps — start and check each service.
6. Web front door — confirm internal HTTPS works.
7. Monitoring — bring it back last so it does not raise false alarms during recovery.

I also want to keep local console access available for the firewall. If the firewall fails, remote access may be the first thing to disappear.

## How I will know it works
- Restore a virtual machine or container on an isolated network so it cannot clash with the live copy.
- Restore the firewall settings and confirm the network comes back.
- Restore the web front door and confirm the padlock is trusted.
- Restore an app with its data and confirm it starts normally.
- Write down what happened and any gaps.

## Next step
Choose a backup destination and tool, set a schedule, and test the first restore. I will update this page with the results once it is done.
