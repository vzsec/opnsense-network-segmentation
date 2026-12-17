
# Tailscale Remote Access

*Note: Internal network addresses, domain names, and tailnet identifiers are omitted or replaced with sanitized examples where appropriate.*

## Overview

After implementing network segmentation, firewall hardening, and DNS enforcement, the next stage of the project focused on providing secure remote access to the homelab.

Remote access was needed to access hosted applications, perform infrastructure maintenance, and troubleshoot issues without being physically connected to the household network.

The primary objectives were to:

- Access hosted applications and media services remotely
- Remotely administer servers and network infrastructure
- Maintain access to internal domain names
- Avoid publicly exposing internal services
- Centralize remote access through OPNsense
- Restrict remote access to trusted personal devices

Tailscale was selected to provide encrypted remote connectivity while preserving the existing network architecture.

---

## Why Tailscale

Several approaches to remote access were considered, including a traditional WireGuard deployment and direct port forwarding.

Tailscale was selected because it provides WireGuard-based encrypted connectivity while simplifying device authentication, peer discovery, and NAT traversal.

A traditional WireGuard deployment would have required additional configuration to establish inbound connectivity through the existing household gateway.

Direct port forwarding was avoided to reduce the public exposure of internal services and administrative interfaces.

The primary advantages of Tailscale included:

| Feature | Benefit |
|---|---|
| WireGuard Encryption | Protects traffic between connected devices |
| NAT Traversal | Reduces the need for manual port forwarding |
| Device Authentication | Restricts tailnet membership to authorized devices |
| Subnet Routing | Provides access to networks behind OPNsense |
| Split DNS | Supports remote resolution of internal domain names |
| Centralized Management | Simplifies device and access administration |

Remote access uses Tailscale without relying on public port forwarding.

---

## OPNsense Integration

Before the OPNsense deployment, Tailscale was installed directly on the primary Proxmox server.

As the homelab expanded, moving Tailscale to OPNsense provided a more centralized approach to remote connectivity.

Tailscale was installed through the OPNsense plugin system and authenticated with an existing Tailscale account.

Hosting Tailscale on OPNsense allows remote traffic to enter the homelab through the same device responsible for routing and firewall enforcement.

The primary configuration settings are summarized below.

| Setting | Configuration |
|---|---|
| Tailscale | Enabled |
| Listen Port | 41641 |
| Accept DNS | Disabled |
| Advertise Exit Node | Disabled |
| Use Exit Node | None |
| Accept Subnet Routes | Disabled |

Accept DNS was left disabled to prevent Tailscale from overriding the DNS configuration used by OPNsense.

Exit node functionality was not required because the objective was remote access to internal resources rather than routing general Internet traffic through the household network.

---

## Subnet Routing

OPNsense was configured as a Tailscale subnet router to provide access to the segmented networks.

Subnet routing allows authorized remote devices to communicate with systems that do not have Tailscale installed individually.

The following networks were advertised:

| Network | Purpose |
|---|---|
| Server VLAN | Remote access to hosted applications and services |
| Management VLAN | Remote access to infrastructure and administrative interfaces |

The following screenshot shows the subnet advertisements configured through OPNsense.

![Tailscale Advertised Routes](../screenshots/09-tailscale-advertised-routes.png)

Advertising both networks provides centralized remote connectivity without requiring separate Tailscale installations on each server, container, or infrastructure device.

The upstream household network was not included in the advertised routes.

---

## Authentication and Access Control

Access to the tailnet is limited to personal devices used to access and administer the homelab.

These devices include:

- Desktop computer
- Laptop
- Mobile phone

OPNsense acts as the subnet router within the tailnet.

The current deployment uses Tailscale's permissive access policy because the environment is operated by a single administrator and is not shared with other users.

Broad access was intentionally retained to support remote maintenance, troubleshooting, and application access.

If additional users are introduced in the future, more restrictive Tailscale access policies and OPNsense firewall rules would be required to limit their permissions to approved resources.

---

## Firewall Access Policy

Dedicated firewall rules were configured in OPNsense to control communication originating from the Tailscale network.

These rules permit remote access to the Server VLAN, Management VLAN, and OPNsense web management interface.

| Source | Destination | Protocol | Permission |
|---|---|---|---|
| Tailscale Network | OPNsense Management | TCP/HTTPS | Allow |
| Tailscale Network | Management VLAN | Any | Allow |
| Tailscale Network | Server VLAN | Any | Allow |

The following screenshot shows the three dedicated Tailscale firewall rules.

![Tailscale Firewall Rules](../screenshots/10-tailscale-firewall-rules.png)

These permissions provide authorized remote devices with broad access to the homelab while explicitly defining the networks and firewall services they may access through these rules.

The existing firewall restrictions between the Server, Management, and household networks remain separate from the remote access policy.

The overall firewall implementation is documented in [Firewall Hardening](03-firewall-hardening.md).

---

## Remote DNS Integration

Remote access also required internal application domain names to resolve consistently when connected through Tailscale.

Without an appropriate DNS configuration, remote devices could access internal resources by IP address but might be unable to resolve the domain names used by the existing reverse proxy infrastructure.

Tailscale was configured with MagicDNS and split DNS.

| DNS Feature | Purpose |
|---|---|
| MagicDNS | Resolves device names within the tailnet |
| Split DNS | Directs queries for the configured application domain to Pi-hole |
| Pi-hole | Resolves internal application hostnames |

The following screenshot shows the MagicDNS and split DNS configuration within the Tailscale administration console.

![Tailscale Split DNS](../screenshots/11-tailscale-split-dns.png)

When a remote device requests a configured internal application domain, the DNS query is directed to Pi-hole through the advertised subnet route.

Pi-hole returns the address of Nginx Proxy Manager, allowing the client to connect to the appropriate hosted application using its existing domain name.

This preserves a consistent application access experience both locally and remotely.

The underlying DNS and reverse proxy architecture is documented in [DNS Enforcement](04-dns-enforcement.md).

---

## Security Considerations

Tailscale provides an encrypted and authenticated remote access path without requiring internal applications to be directly exposed to the public Internet.

However, several security and availability considerations remain.

| Consideration | Limitation |
|---|---|
| Administrative Privileges | Authorized remote devices have broad access to the homelab |
| Device Security | Compromise of an authorized device could expose internal resources |
| Access Policies | Granular user permissions have not been implemented |
| External Dependency | Authentication and network coordination rely on Tailscale |
| Availability | Remote subnet access depends on the OPNsense router remaining operational |

The current access policy is appropriate for the intended single-administrator environment but would require further restrictions before introducing additional users.

Maintaining device security, account security, and software updates remains important to protecting remote access.

---

## Final Outcome

The remote access implementation established centralized, encrypted connectivity to the segmented homelab through OPNsense.

The cellular hotspot tests verified Proxmox reachability with Tailscale connected, a direct Pi-hole query, and resolution of one internal hostname.

Detailed remote connectivity testing is covered in [Testing and Validation](06-testing-and-validation.md).

---

## Next Step

With network segmentation, firewall hardening, DNS enforcement, and remote access established, the next stage focused on validating the implemented network architecture and security policies.

[Continue to Testing and Validation](06-testing-and-validation.md)
