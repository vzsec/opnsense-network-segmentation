# Troubleshooting and Lessons Learned

## Keeping the Household Network Online

I originally planned to make OPNsense the primary router for the household. During testing, the existing Wi-Fi access points stopped working correctly because they depended on the original gateway. I restored that gateway and moved OPNsense behind it so I could segment the homelab while keeping the household network operational.

An early version of that layout still allowed DHCP traffic from OPNsense to reach household devices through the shared switching environment. I disconnected OPNsense to restore the household network, then redesigned the physical layout with a clearer boundary between the household network and the homelab. This taught me to check which DHCP server and default gateway a client is using when I change how networks are connected.

The deployment changes are documented in [OPNsense Deployment](02-opnsense-deployment.md).

## Keeping a Recovery Path

While configuring the management VLAN, I lost access to the managed switch from my workstation. I factory reset the switch and reconfigured it. I now keep an unused switch port available for direct recovery access.

The lesson was to verify that I can still reach the management interface before closing out a VLAN change. A separate recovery path gives me a way back in if I lose normal access.

## Checking the Actual Firewall Policy

I expected the Infra LXC to be blocked from Proxmox on TCP `8006`, but the connection succeeded. Reviewing the rules showed that the exceptions matched the Infra LXC's source IP. I repeated the same test from the Media LXC, and OPNsense logged the block.

That changed how I test firewall policy. I check the source, destination, protocol, and port against the configured rules before choosing a test device. When a connection times out, I look for a matching firewall log entry so I can explain what caused it.

The test results and remaining rule overlap are documented in [Testing and Validation](06-testing-and-validation.md).

## Troubleshooting DNS One Step at a Time

The Pi-hole upstream exception had to be placed before the general external DNS block so Pi-hole could still reach its approved resolvers. During validation, I checked normal resolution through Pi-hole, queried the same public resolver directly from both Pi-hole and Media, and verified the expected blocks in Live View.

I used the same approach with Tailscale. I checked access to Proxmox by IP from a cellular hotspot, then checked whether Windows resolved the internal application hostname to the expected private address. Breaking the checks into steps made it easier to tell whether I was looking at a routing problem, a firewall decision, or a DNS issue.

See [DNS Enforcement](04-dns-enforcement.md) and [Tailscale Remote Access](05-tailscale-remote-access.md) for the configurations behind those tests.

## Key Lessons Learned

- Keep a recovery path available when changing management VLANs or switch ports.
- Check the source IP and all applicable exceptions before predicting what a firewall will do.
- Verify connectivity by IP, then check DNS and the application separately when troubleshooting.
- After a change, retest both the traffic that should work and the traffic that should be blocked.
