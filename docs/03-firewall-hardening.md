
# Firewall Hardening

*Note: Network addresses and hostnames are omitted or replaced with sanitized examples where appropriate.*

## Overview

After completing the OPNsense deployment and verifying basic network connectivity, the next stage of the project focused on implementing a more restrictive firewall policy.

During the initial deployment, temporary permissive rules allowed communication between network segments. These rules simplified initial configuration and troubleshooting but did not provide the level of isolation intended in the network design.

This stage focused on:

- Restricting unnecessary communication between VLANs
- Protecting infrastructure management interfaces
- Allowing trusted devices to administer the homelab
- Creating exceptions for required services and monitoring
- Preserving Internet connectivity
- Organizing firewall rules using aliases and categories
- Supporting DNS enforcement and remote access

The goal was to replace broad network access with more controlled communication while keeping the existing services operational.

Detailed DNS enforcement, Tailscale configuration, and validation procedures are documented separately.

---

## Initial Firewall State

Before firewall hardening began, the network was operating with temporary permissive rules.

These rules allowed broad communication between the Server and Management VLANs while the underlying routing, switching, and service connectivity were being configured.

Although useful during deployment, these rules did not enforce the intended separation between hosted services and administrative infrastructure.

Once the network topology was finalized and connectivity was confirmed, the next step was identifying which communication paths were necessary and which should be restricted.

---

## Hardening Approach

Rather than replacing all firewall rules at once, the implementation was divided into six stages:

1. The process began by identifying trusted administrative devices, network segments, hosted services, and required communication paths.

2. Reusable aliases were then created, followed by rules for administrative access, network isolation, service exceptions, Internet connectivity, DNS, and remote access.

3. The temporary permissive rules were retained during implementation as a fallback.

4. During testing, these temporary rules were disabled to verify that the new restrictive policies worked independently.

5. Connectivity was tested from administrative devices and systems within the homelab to confirm that required services remained accessible and unauthorized communication was restricted. Detailed testing procedures and results are covered in [Testing and Validation](06-testing-and-validation.md).

6. After the new rules were verified, the temporary permissive rules were permanently removed.

This approach reduced the risk of losing access to infrastructure while introducing more restrictive security controls.

---

## Firewall Aliases

Aliases were created to simplify firewall management and reduce the need to reference individual IP addresses and ports throughout the ruleset.

Instead of manually entering the same addresses or ports into multiple rules, aliases allowed related devices, networks, and services to be grouped under descriptive names.

The primary alias groups included:

| Alias Group | Purpose |
|---|---|
| Administrative Devices | Trusted devices permitted to administer the homelab |
| Local Networks | Internal networks used to distinguish local and external destinations |
| Infrastructure Hosts | Proxmox nodes and other management systems |
| Service Hosts | Systems hosting applications and monitoring services |
| Service Targets | Approved destinations required by specific applications |
| Management Ports | Ports used by web-based administrative interfaces |
| DNS Hosts and Ports | Approved DNS destinations and the standard DNS port |

Aliases were also created for individual services when they required specific communication paths.

For example, monitoring services used aliases containing approved destinations, while application integrations used aliases containing their required ports.

An example of a sanitized alias configuration is shown below:

| Setting | Value |
|---|---|
| Name | `ADMIN_DEVICES` |
| Type | Host(s) |
| Content | Trusted desktop and laptop IP addresses (omitted) |
| Purpose | Identify devices authorized for administrative access |

This made firewall rules easier to read, maintain, and update as the homelab expanded.

---

## Firewall Rule Organization

Firewall rules were organized by interface and assigned categories based on their purpose.

The categories provided a consistent visual system for identifying different types of traffic policies.

| Category | Purpose |
|---|---|
| DNS | DNS permissions and restrictions |
| Inter-VLAN | Communication between network segments |
| Internet Access | Outbound Internet connectivity |
| Security / Isolation | Restrictions between networks |
| Services | Application and monitoring exceptions |
| Tailscale | Remote administrative access |

Each category was assigned a different color within OPNsense to make related rules easier to identify.

Rules were also given descriptive names explaining the intended action.

This organization helped distinguish general access permissions from service-specific exceptions and security restrictions.

### Rule Ordering

OPNsense firewall rules are generally evaluated in order, with the first matching applicable rule determining how traffic is handled.

Because of this, rule placement was an important part of the implementation.

On the Server and Management interfaces, the rules were organized around the following sequence:

1. **DNS permissions and restrictions:** Allow approved DNS traffic and block unauthorized external DNS requests.
2. **Service exceptions:** Permit specific applications and monitoring services to reach approved destinations.
3. **Local access exceptions:** Allow required communication with firewall interfaces, such as ICMP requests to the gateway.
4. **Network isolation:** Block unauthorized communication between VLANs and the upstream household network.
5. **Internet access:** Permit outbound connectivity to destinations outside the defined local networks.

Administrative access rules were configured separately on the upstream-facing interface, while dedicated permissions were established for Tailscale remote access.

An example of a sanitized administrative access rule is shown below:

| Setting | Configuration |
|---|---|
| Action | Pass |
| Interface | WAN |
| Source | `ADMIN_DEVICES` |
| Destination | Server VLAN network |
| Protocol | Any |
| Logging | Disabled |
| Description | Allow Admin Devices to Servers |

Rules permitting Internet connectivity were configured to exclude internal networks, preventing those permissions from unintentionally allowing communication between protected network segments.

Rule ordering was reviewed during testing to ensure that the intended restrictions were being enforced.

### Server VLAN Firewall Rules

The screenshot shows the Server VLAN rule order, including DNS restrictions, service exceptions, isolation rules, and outbound Internet access. I took it before enabling logging on **Block Servers from External DNS** during validation. [Testing and Validation](06-testing-and-validation.md#the-external-dns-block-was-missing-from-live-view)

![Server VLAN Firewall Rules](../screenshots/04-server-firewall-rules.png)

### Management VLAN Firewall Rules

The following screenshot shows the final Management VLAN firewall rules, including DNS enforcement, network isolation, and permitted outbound connectivity.

![Management VLAN Firewall Rules](../screenshots/05-management-firewall-rules.png)

---

## Inter-VLAN Access Control

One of the primary security objectives was restricting communication between the Server and Management VLANs.

The Server VLAN hosts applications and services, while the Management VLAN contains systems used to administer the infrastructure.

These networks serve different purposes and do not require unrestricted communication with each other.

If a hosted application on the Server VLAN were compromised, unrestricted access to the Management VLAN could allow an attacker to attempt connections to Proxmox or other administrative interfaces. Restricting this communication reduces potential lateral movement and limits unnecessary exposure of critical infrastructure.

Firewall rules were configured to block general traffic between the two VLANs.

Additional restrictions were implemented to prevent devices within the segmented homelab from freely accessing the upstream household network.

Specific exceptions were created for services that required communication across these boundaries.

This allowed the VLANs to remain isolated without preventing necessary infrastructure functions.

---

## Administrative Access Restrictions

Administrative access was restricted to trusted devices rather than being available to every device on the household network.

A dedicated alias identifies the primary devices used to manage the homelab, including a desktop and laptop.

Firewall rules allow these devices to access the Server and Management VLANs.

A separate rule permits trusted administrative devices to access the OPNsense web management interface.

This provides a controlled administrative path into the homelab without allowing general household devices the same level of access.

Remote administration is also supported through Tailscale, which has its own firewall permissions.

These administrative permissions are intentionally broader than the access provided to normal devices and hosted services.

---

## Service-Specific Exceptions

Although general communication between VLANs was restricted, certain applications required access to infrastructure located in other network segments.

Rather than permitting unrestricted communication, individual exceptions were created for these services.

Examples include:

| Service | Required Access | Purpose |
|---|---|---|
| Homarr | TCP ports 80, 443, 8000, 8006 to approved hosts | Dashboard integrations |
| Uptime Kuma | ICMP to selected infrastructure targets | Availability monitoring |
| Uptime Kuma | TCP port 8006 to Proxmox management endpoints | Service monitoring |
| Nginx Proxy Manager | TCP port 8000 to NetBox | Reverse proxy connectivity |

These rules use aliases to identify approved destinations and ports.

For example, monitoring services can communicate with the infrastructure they need to check without receiving unrestricted access to the entire Management VLAN.

These rules limit the destinations, ports, and protocols available to the Infra LXC’s source IP. Processes on that host can share those permissions. The overlap between the Homarr, Proxmox, and NetBox rules is documented in [Testing and Validation](06-testing-and-validation.md#findings-fixes-and-retests).

---

## Internet Access Policies

Both the Server and Management VLANs require Internet connectivity for normal operation.

Hosted services may need access to external resources, while infrastructure systems require connectivity for tasks such as software updates.

Outbound Internet access was preserved through dedicated firewall rules.

These rules use an alias representing internal networks to distinguish external destinations from local network segments.

By excluding internal networks from the general Internet access permissions, the firewall can preserve outbound connectivity without bypassing local isolation rules.

Separate restrictions were also implemented for DNS traffic to ensure that normal Internet access rules did not permit unauthorized standard DNS connections.

The DNS configuration and enforcement process are covered in the next document.

---

## Firewall Logging

Logging was enabled on explicit network isolation rules to provide visibility into blocked traffic.

These logs can help identify attempted connections between restricted networks and assist with troubleshooting when legitimate communication is unexpectedly blocked.

For example, if a server attempts to initiate a connection to a protected management system, a logged block can provide information about the traffic that was denied.

A simplified example of a logged block is shown below:

| Field | Example |
|---|---|
| Interface | Servers |
| Action | Block |
| Protocol | TCP |
| Source | Server VLAN host |
| Destination | Management VLAN host |
| Matched Rule | Block Servers from Management |

*This is an illustrative example, not an actual exported firewall log.*

Logging was focused on the explicit isolation rules rather than enabling detailed logging for every permitted connection.

This provides useful troubleshooting information without unnecessarily increasing log volume.

---

## Final Firewall Policy

After implementation and testing, the temporary permissive rules were removed.

The final firewall configuration uses a combination of specific allow rules, explicit isolation rules, and OPNsense's default blocking behavior.

The primary access policies are summarized below.

| Source | Destination | Policy |
|---|---|---|
| Trusted Administrative Devices | Server VLAN | Allow |
| Trusted Administrative Devices | Management VLAN | Allow |
| Trusted Administrative Devices | OPNsense Management | Allow HTTPS |
| Server VLAN | Management VLAN | Block except approved services |
| Management VLAN | Server VLAN | Block except approved services |
| Server VLAN | Upstream Household Network | Block general access |
| Management VLAN | Upstream Household Network | Block general access |
| Server and Management VLANs | Internet | Allow, subject to DNS restrictions |
| Approved Monitoring Services | Selected Infrastructure Targets | Allow required protocols |
| Tailscale Network | Server and Management VLANs | Allow |
| Other Unmatched Traffic | Protected Networks | Block by default |

The policy allows trusted administrative access while restricting unnecessary communication between network segments.

Service-specific exceptions preserve required application functionality without granting unrestricted access to entire VLANs.

Tailscale provides a separate trusted access path for remote administration. Its permissions are broader than the service-specific exceptions and are documented in the remote-access section of the project.

---

## Final Outcome

The firewall-hardening stage replaced the original permissive configuration with a more restrictive and organized ruleset.

Testing was performed with the temporary permissive rules disabled to confirm that the new policies functioned independently.

The temporary rules were then removed, leaving a segmented environment with controlled administrative access, service-specific exceptions, and restrictions on unnecessary communication between networks.

---

## Next Step

With the firewall policy established, the next stage focused on controlling DNS resolution and preventing devices from bypassing the approved DNS infrastructure.

[Continue to DNS Enforcement](04-dns-enforcement.md)
