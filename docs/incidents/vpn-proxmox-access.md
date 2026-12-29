# Case study: when the VPN connected but Proxmox did not

## VPN failure
I set up a WireGuard VPN so I could reach my lab from outside the home. My first test from outside failed because my internet provider changes my public IP address, and the VPN was still pointing at the old one. I added DuckDNS, a dynamic DNS service that keeps a hostname pointed at the current address, and the tunnel started connecting.

Some lab services loaded, but the Proxmox web dashboard did not. There were two reasons this.
The VPN ends inside the network managed by OPNsense, while the Proxmox dashboard sits on the home-network side. I used the firewall log and a few tests to confirm where the traffic was being stopped, then changed the firewall rule so VPN traffic could reach the dashboard across that boundary.

## Background: double NAT, static IPs, and port forwarding
My lab is intentionally behind two routers. The household router connects to the internet, and OPNsense runs as a virtual machine behind it, acting as a second router and firewall for the lab network. I set it up this way so I could practice routing, firewalls, and network security without changing the family's main router or risking disruption to the family network.

That design taught me a few networking basics quickly:
- **Port forwarding:** to reach the VPN from outside, the household router has to pass WireGuard traffic through to OPNsense. That means a port-forward rule on the outer router that points to OPNsense's address on the home network.
- **Static private addresses:** systems that other devices need to find reliably, such as OPNsense's address on the home network and Proxmox's management address, need fixed private IP addresses. If those addresses moved around, the port-forward and firewall rules would point at the wrong machine.
- **Changing public address:** the public IP address my internet provider gives me can change. A static private address does not solve that problem, because the outside world reaches the lab through the public address. DuckDNS keeps a hostname updated with my current public IP so the VPN can use a name instead of a number that keeps changing.

## What I was trying to do
My lab has its own firewall and router, OPNsense, running on Proxmox. Remote access comes in through a WireGuard VPN. The goal was simple: connect from outside the home, then open the lab services I normally use, including the Proxmox admin page.

The VPN was working, and some pages loaded. Proxmox was the one holdout.

## How I tracked it down

1. **The first test from outside failed.** The VPN would not connect. My public IP address had changed since I set up the tunnel, so the endpoint was out of date. I set up DuckDNS to track the changing address and updated the tunnel to use the DuckDNS name. Once that was done, the VPN connected and the lab services on the OPNsense side loaded normally.

2. **I tested Proxmox separately.** It still timed out. I made sure my device was sending traffic for the Proxmox host through the VPN, but it still failed. That told me the problem was not simply the device sending traffic to the wrong place.

3. **I added a rule allowing the admin page, and it still failed.** Instead of adding more rules blindly, I opened the live firewall log. It showed the connection being stopped by the default block rule. That was the first real clue.

4. **I checked basic connectivity.** A network test from the firewall to the Proxmox host succeeded. So the two could reach each other; the problem was in how the firewall rule was being matched, not in the network path itself.

5. **I rechecked which side the Proxmox dashboard was on.** The VPN gives devices an address on the network inside OPNsense. The Proxmox web dashboard is on the home-network side, so traffic from the VPN has to be allowed across that boundary. I had overlooked that the tunnel pointed at the OPNsense network, not directly at Proxmox.

6. **I checked the firewall's address labels.** OPNsense lets you group addresses under a name, like a contact in a phone book. The VPN network label was loading correctly. The label meant to represent the single Proxmox host showed zero loaded entries, and saving it again did not fix it.

7. **I tested a wider destination.** I changed the rule to send traffic to the whole home network instead of the single Proxmox label, keeping the restriction to the admin page. Access worked. That confirmed the rule was the problem, even though the exact reason the label stayed empty is still unknown.

## Where the setup stands now
I now have two WireGuard tunnels using the same private and public keys: one for when I am away from home, which connects through the DuckDNS name, and one for when I am at home.

## Why the fix is temporary
The working rule allowed VPN visitors to reach the Proxmox admin page on any device in the home network, not just the Proxmox host. That is wider than I want. The fact that my own laptop only sent traffic to the Proxmox host does not protect other VPN users or future devices.

No admin page was exposed directly to the public internet. Still, the right next step is to fix the address label properly, return the rule to a single-host destination, test it again, and remove the wider rule.

## What I learned
- **Public addresses can change.** A static private IP keeps rules stable inside the home, but the internet-facing address needs dynamic DNS like DuckDNS so the VPN can find its way home.
- **Double NAT adds a step.** With OPNsense behind the household router, port forwarding has to pass traffic from the outer router to OPNsense before the lab firewall can do its job.
- **A VPN connection is not permission to reach everything.** Being on the tunnel and being allowed through a firewall rule are two separate things.
- **Where a service lives matters.** The VPN network inside OPNsense and the home-network side where the Proxmox dashboard lives are separate, so traffic between them needs its own rule.
- **Read the log before adding more rules.** The live firewall log showed the block that led me to the real cause.
- **Test one layer at a time.** The tunnel, the device's route, the firewall rule, and the service itself can each fail on their own.
- **A reachability test is not a rule test.** The firewall could reach the Proxmox host even while the admin-page rule was failing.
- **A workaround is not a finished fix.** I restored access, but the honest result includes the extra access and the plan to remove it.
- **Test remote access from outside.** Using a mobile hotspot avoids mixing home Wi-Fi traffic with a real remote connection.
- **Write it down.** A short record of what I tested and what I found makes the next attempt much faster.

