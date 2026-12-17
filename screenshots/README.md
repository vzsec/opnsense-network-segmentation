# Project Screenshots

This directory contains sanitized screenshots documenting the OPNsense deployment, VLAN configuration, interface assignments, firewall rules, DNS enforcement, and Tailscale remote access.

| Screenshot | Description |
|---|---|
| [Dashboard](01-opnsense-dashboard.png) | System information, resource usage, services, and network activity |
| [VLAN Configuration](02-vlan-configuration.png) | VLAN tags, parent interface, and network descriptions |
| [Interface Assignments](03-interface-assignments.png) | Physical and virtual interface assignments |
| [Server Firewall Rules](04-server-firewall-rules.png) | Conventional and encrypted DNS restrictions, service exceptions, and network isolation |
| [Management Firewall Rules](05-management-firewall-rules.png) | Conventional and encrypted DNS restrictions and Management network access policies |
| [Pi-hole Upstream DNS](06-pihole-upstream-dns.png) | Cloudflare upstream DNS resolver configuration |
| [DNS Firewall Rules](07-dns-firewall-rules.png) | Approved DNS permissions and conventional and encrypted DNS restrictions across network interfaces |
| [Unbound Query Forwarding](08-unbound-query-forwarding.png) | DNS query forwarding to Pi-hole and the local Dnsmasq service |
| [Tailscale Advertised Routes](09-tailscale-advertised-routes.png) | Subnet advertisements providing remote access to the Server and Management VLANs |
| [Tailscale Firewall Rules](10-tailscale-firewall-rules.png) | Remote access permissions for OPNsense administration and the segmented networks |
| [Tailscale Split DNS](11-tailscale-split-dns.png) | MagicDNS and split DNS configuration for remote internal domain resolution through Pi-hole |
| [Server-to-Management Block](12-server-to-management-block.png) | Logged block from the Media LXC to the tested Proxmox node on TCP port `8006` |
| [External DNS Block](13-external-dns-block.png) | Logged block of a direct external DNS query from the Media LXC on UDP port `53` |

Sensitive information must be redacted before screenshots are committed, including credentials, secrets, internal and public IP addresses, private hostnames, personal domain names, tailnet identifiers, and authentication material.
