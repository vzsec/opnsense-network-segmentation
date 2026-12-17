# OPNsense Deployment

## Overview

With the network design established, the next stage of the project was deploying OPNsense and building the network foundation required for segmentation.

This stage focused on:

- Establishing upstream and downstream connectivity
- Configuring the WAN and LAN interfaces
- Creating the server and management VLANs
- Enabling DHCP where appropriate
- Integrating OPNsense with the managed switch
- Connecting the Proxmox hosts to the segmented environment
- Verifying basic routing and Internet connectivity
- Resolving deployment issues before firewall hardening began

The goal during this stage was to make the network functional before applying restrictive firewall policy.

Detailed firewall rules, DNS controls, and remote-access configuration are documented separately.

---

## Initial Configuration

The OPNsense appliance arrived with OPNsense pre-installed.

Initial setup was completed using the local console before moving to the web interface for the remainder of the configuration.

Most default installation settings were retained, while network interfaces and other settings were adjusted to match the planned homelab environment.

The appliance was configured with separate physical interfaces for:

- WAN connectivity to the existing network
- LAN connectivity to the segmented homelab

The WAN interface connects upstream toward the existing household network.

The LAN interface connects downstream toward the managed switch and serves as the parent interface for the VLANs used by the homelab.

---

## WAN and LAN Deployment

The final deployment keeps OPNsense behind the existing household gateway rather than replacing it.

At a high level, the path is:

    Internet
       |
    Existing Gateway
       |
    Upstream Network
       |
    OPNsense WAN
       |
    OPNsense
       |
    OPNsense LAN
       |
    Managed Switch
       |
    Homelab Infrastructure

The WAN interface uses a static address on the upstream network.

Using a predictable upstream address makes the OPNsense appliance easier to identify and manage from the existing network.

Because OPNsense operates behind the existing gateway, the design uses multiple routing and NAT layers.

This was accepted as a tradeoff because keeping the household network independent was more important than replacing the existing gateway.

The LAN interface provides the downstream connection into the segmented environment.

Exact interface addressing is intentionally excluded from the public documentation.

---

## VLAN Configuration

After basic WAN and LAN connectivity was established, the two planned VLANs were created.

The VLANs use the LAN interface as their parent interface.

The deployed VLANs are:

| VLAN | Purpose |
|---|---|
| VLAN 20 | Servers and hosted services |
| VLAN 50 | Infrastructure management |

The VLAN configuration screenshot also shows a VLAN 10 entry. The interface assignment screenshot shows VLANs 20 and 50 assigned for the lab. [VLAN configuration](../screenshots/02-vlan-configuration.png) · [Interface assignments](../screenshots/03-interface-assignments.png)

The VLAN objects were created first and then assigned as individual OPNsense interfaces.

Each interface was enabled and configured separately.

This allowed OPNsense to route between the logical networks while also providing a point where firewall policy could later be enforced.

---

## Interface Assignment

The primary interfaces used during this stage were:

| Interface | Purpose |
|---|---|
| WAN | Upstream connectivity |
| LAN | Downstream network and VLAN parent |
| Servers | Hosted applications and services |
| Management | Infrastructure administration |

The interface names were chosen to make their purpose immediately recognizable when configuring routing, DHCP, and firewall policy.

Additional virtual interfaces used by other services were configured later and are documented separately.

---

## DHCP and Addressing

DHCP was enabled on the LAN, Servers, and Management interfaces.

This provides automatic network configuration for devices that do not require a permanent address.

Infrastructure systems that depend on predictable addressing use static configuration.

Examples include systems referenced by:

- Firewall rules
- Monitoring platforms
- DNS
- Reverse proxy configurations
- Administrative tools

Using predictable addresses for infrastructure avoids configuration problems that could occur if an important service received a different address after a DHCP lease change.

Exact device addresses are intentionally excluded from the public repository.

---

## Managed Switch Integration

After the OPNsense interfaces were configured, the LAN connection was connected to the managed switch.

The connection between OPNsense and the managed switch carries the server and management VLANs using IEEE 802.1Q tagging.

The managed switch also connects the Proxmox hosts that run the virtualized workloads used throughout the homelab.

Tagged VLAN traffic can therefore travel between OPNsense, the managed switch, and the Proxmox hosts.

This allows virtual machines and containers to be placed into the appropriate network segment without requiring separate physical switching infrastructure for each VLAN.

The managed switch also retains an unused port that can be used for recovery or temporary access if management connectivity is lost during future configuration changes.

---

## Initial Connectivity Testing

Before restrictive firewall policy was introduced, temporary permissive rules were used to verify that the underlying network configuration was working correctly.

Testing focused on confirming that:

- Interfaces were active
- VLANs were functioning
- Devices could reach their assigned gateway
- Internet connectivity was available
- Inter-VLAN routing worked
- Proxmox hosts could communicate over the expected network segments
- VLAN tagging was operating correctly

Using temporary permissive rules made it easier to separate basic network problems from firewall-policy problems.

Once connectivity was confirmed, the temporary rules were later replaced with more restrictive policies.

---

## Deployment Challenges

The deployment process included several issues that resulted in changes to the final design.

These problems were useful because they exposed weaknesses in the original approach and required troubleshooting at both the routing and switching layers.

---

## Existing Gateway and Wi-Fi Compatibility

The original plan was to use OPNsense as the primary router for the entire network.

Under that design, the existing gateway would have been placed into bridge mode while OPNsense handled routing and firewalling.

During testing, the existing wireless access points stopped functioning correctly because they depended on the original gateway and its existing software integration.

This made replacing the existing router impractical without also changing the wireless infrastructure.

Rather than expanding the project into a complete household network replacement, the original gateway was restored and OPNsense was moved behind it.

The revised design allowed OPNsense to provide segmentation and security for the homelab while keeping the existing household network operational.

---

## DHCP Leakage and Network Separation

After moving away from the original gateway-replacement design, an early version of the network still connected the upstream network, OPNsense, normal client devices, and homelab systems through the same managed switching environment.

Logical separation was attempted through switch configuration.

However, the configuration did not fully isolate the OPNsense LAN-side broadcast domain from the existing household network.

As a result, DHCP traffic from OPNsense reached devices that were intended to remain on the normal home network.

Some devices began receiving network configuration from OPNsense instead of the intended household gateway.

Once the problem was identified, OPNsense was disconnected from the shared switching environment and the household network was restored.

The physical layout was then redesigned to create a clearer boundary between the upstream household network and the downstream homelab network.

This change reduced the chance of Layer 2 broadcast traffic crossing into the wrong part of the network and made the separation between the household network and the homelab easier to understand and maintain.

---

## Managed Switch Lockout

Another issue occurred while configuring the switch management network.

A management VLAN configuration error removed the workstation's ability to communicate with the switch management interface.

Because there was no longer a valid path to the switch management interface, the switch became inaccessible through normal administration methods.

The switch was factory reset and reconfigured.

Afterward, the configuration approach was changed to reduce the chance of being completely locked out during future changes.

An unused switch port is kept available for temporary recovery or direct access if management connectivity is lost again.

This reinforced the importance of maintaining a recovery path when changing VLAN or management-network settings.

---

## Final Deployment Layout

After the initial issues were resolved, the final deployment used a clear upstream and downstream boundary around OPNsense.

The managed switch carries both the server and management VLANs to the virtualization hosts.

OPNsense provides routing between the network segments and acts as the central point where firewall policy can be applied.

The household gateway continues to handle routing and DHCP. Household devices using the configured DNS path depend on OPNsense and Pi-hole for name resolution.

The complete network topology is documented in [Planning and Design](01-planning-and-design.md).

---

## Deployment Verification

The deployment stage was considered complete once the basic network foundation was operating reliably.

The following conditions were verified:

- OPNsense had upstream Internet connectivity
- The LAN interface was operational
- The server and management VLANs were active
- DHCP was functioning on the required interfaces
- Infrastructure systems could use predictable static addressing
- Proxmox hosts were reachable
- Tagged VLAN traffic was functioning
- Devices could reach their assigned gateway
- Internet connectivity worked from the segmented networks
- Inter-VLAN routing worked during initial testing
- The managed switch could carry both VLANs to the virtualization hosts
- The household gateway continued to handle routing and DHCP after the topology change

At this point, the underlying routing and switching configuration was functional.

The next stage was replacing the temporary permissive firewall rules with a more restrictive policy based on the intended trust boundaries.

---

## Next Step

With OPNsense, VLANs, DHCP, routing, and managed-switch integration working, the next stage of the project focused on replacing the temporary permissive rules with a more restrictive firewall policy.

[Continue to Firewall Hardening](03-firewall-hardening.md)
