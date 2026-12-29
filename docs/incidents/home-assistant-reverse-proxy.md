# Case study: the reverse proxy connected, but Home Assistant refused the request

## What I was trying to do
I wanted Home Assistant reachable through Caddy, the web front door for my lab services, so I could use one internal web address with HTTPS handled in one place. Home Assistant runs on the home-network side of OPNsense, while Caddy runs on the lab network. The request therefore crosses my lab firewall, and Caddy talks to Home Assistant over plain HTTP while the browser talks to Caddy over HTTPS.

## Where it went wrong
There were two separate failures that looked like one at first.

The first never reached Home Assistant. I put an HTTPS scheme on an upstream address that uses the plain HTTP port, and Caddy refused to load the configuration. That validation step was useful: it stopped a bad config from being reloaded, so the running service stayed intact.

After I corrected the upstream to plain HTTP on that port, the HTTPS connection to Caddy worked and the request reached Home Assistant, which answered with HTTP 400 and a log message saying a request from a reverse proxy had been received, but its HTTP integration was not set up for reverse proxies.

## How I tracked it down

1. **Checked the name first.** AdGuard Home already had a wildcard rewrite pointing the internal name at Caddy, so no DNS change was needed. Some early tests used the wrong internal domain suffix, which briefly sent me down the wrong path.
2. **Tested the backend directly.** A HEAD request to Home Assistant returned `405 Method Not Allowed` with `Allow: GET` — proof that an HTTP endpoint was listening, not proof that it was the right service. A GET told me more than HEAD did.
3. **Let Caddy's validation catch the bad upstream.** Correcting the scheme to plain HTTP on port 80 matched how Home Assistant was actually serving requests, with TLS terminated at Caddy.
4. **Separated DNS from TLS.** A direct lookup against AdGuard worked, but ordinary name resolution from inside the Caddy container failed because that container uses the household router as its DNS server, not AdGuard. Using an explicit resolve override preserved the hostname, Host header and TLS SNI, and showed a clean TLS 1.3 / HTTP 2 handshake with Caddy's local certificate authority. That ruled out the network path and the certificate, and pointed at Home Assistant's own response as the problem.
5. **Read Home Assistant's logs before changing more firewall rules.** The log named the source IP Home Assistant actually saw: the address on OPNsense's home-network (WAN) side, not Caddy's lab address. Because OPNsense translates outgoing lab traffic to that address, Home Assistant could not match Caddy as a trusted proxy.
6. **Checked the right place to configure trust.** An older guide suggested an `http:` block in `configuration.yaml`. Home Assistant showed a repair warning that HTTP YAML configuration had already been migrated and was ignored, and that the old configuration would stop working in a future release. The current setting lives in the GUI.

## What fixed it
I ran an update in Home Assistant, edited a URL field in its network/HTTP settings, and then configured reverse-proxy trust in **Settings > System > Network > HTTP configuration > Reverse proxy**: enabled **Trust X-Forwarded-For** and added the single address Home Assistant had logged — OPNsense's home-network-side address — as a trusted proxy. After that, a proxied GET returned HTTP 200.

I list the update and the URL edit because they happened, but I cannot say they resolved the 400: I did not record the exact update version or URL field, and a URL field inside Home Assistant does not create DNS records, certificates or a reverse proxy. The changes that directly addressed the observed failures were the corrected upstream scheme in Caddy and the trusted-proxy entry in Home Assistant's HTTP configuration.

## Where the setup stands now
A diagnostic test from the Caddy container returns HTTP 200 through the full HTTPS-to-Caddy / HTTP-to-Home-Assistant path. I still need to open the internal address in a normal browser to confirm client DNS, certificate trust without skipping verification, login and normal operation. I also need to confirm the obsolete YAML block is gone and that the GUI settings survive a restart.

## What to be careful about
- The trusted address is the firewall's translated address, not Caddy's own address. If other lab or VPN clients are also translated to that same address, they may be trusted as reverse proxies too — a wider boundary than it first appears.
- That address and Home Assistant's address were DHCP-assigned. Fixed leases would keep the proxy rules from quietly breaking later.
- Testing with certificate verification disabled proves the HTTP path works; it does not prove the padlock will be trusted on a real device.

## What I learned
- A validation error is a safety net, not a detour.
- Test one layer at a time: name resolution, backend reachability, TLS, then the application's own response.
- `curl -I` sends HEAD; a `405` with `Allow: GET` is not the same as a working service.
- Check the application log before changing more firewall rules. NAT can make the source IP the app sees different from the proxy's real IP.
- A trusted-proxy setting is an application security control, and trusting a shared NAT address has real boundaries.
- Current GUI settings beat remembered YAML examples; repair warnings tell you when a configuration path is going away.
- Write down what actually changed. A test that passes with verification turned off is not the same as a finished, trusted setup.
