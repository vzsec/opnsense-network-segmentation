# Planning and Design

## Overview

This project was created to gain hands-on experience with network segmentation, routing, firewall policy, DNS, remote access, and infrastructure security in a homelab environment.

I had previously worked with several of these concepts in classroom and lab environments, but I wanted to design, deploy, and maintain a segmented network that supported real services and systems.

I considered both pfSense and OPNsense before beginning the project. I ultimately chose OPNsense because I preferred its interface and update model while still providing the routing, firewall, VLAN, and VPN functionality required for the project.

The design evolved from a broader network redesign into a dedicated segmented environment for the homelab.

---

## Original Network

Before this project, the homelab operated as part of the existing home network.

The existing router provided services such as:

- Internet routing
- Firewalling
- DHCP
- Wireless connectivity
- General client networking

Homelab systems and normal client devices shared the same general network.

### Original Network Topology

![Original Network Diagram](../diagrams/Original_Home_Network_Diagram.png)

[Download editable draw.io source](../diagrams/Original_Home_Network_Diagram.drawio)

### Original Network Summary

| Component | Role |
|---|---|
| Existing Gateway | Internet routing, firewalling, and DHCP |
| Wireless Network | General client connectivity |
| Ethernet Switching | Wired network distribution |
| Homelab Systems | Virtualization and hosted infrastructure |
| Client Devices | Administrative and general network access |

This design worked for basic connectivity, but it did not provide meaningful separation between hosted services, management interfaces, and general client devices.

That lack of separation became one of the main reasons for starting the segmentation project.

---

## Motivation

The primary goal of the project was to gain practical networking and security experience.

I wanted to move beyond learning about VLANs, routing, and firewall rules conceptually and build a network where those technologies were used together.

The original design presented two main concerns:

- Homelab systems shared the same general network as normal client devices.
- Management interfaces and hosted services were not separated into different security zones.

I also wanted greater control and visibility than the existing network equipment provided.

OPNsense provided a platform for experimenting with:

- VLAN segmentation
- Inter-VLAN firewall policy
- Routing
- DNS control
- DHCP
- Static addressing
- Firewall logging
- Remote access
- Traffic restrictions

The goal was to create an environment where networking and security changes could be tested without making the homelab a required dependency for the rest of the network.

---

## Project Goals

The project was designed around several goals.

### Learning

Gain practical experience designing, deploying, securing, and troubleshooting a segmented network.

### Segmentation

Separate hosted services from infrastructure management systems.

### Security

Reduce unnecessary communication between network segments and explicitly control which systems are allowed to communicate.

### Reliability

Keep the segmented homelab independent enough that configuration changes would not unnecessarily affect other network users.

### Remote Access

Provide secure remote administrative access without exposing management services directly to the Internet.

### DNS Control

Use centralized DNS filtering and resolution within the segmented environment.

### Expandability

Use a network structure that can support additional VLANs, services, and device categories in the future.

---

## Constraints

The design needed to work within several practical limitations.

### Existing Network Infrastructure

The existing network equipment was designed primarily for general household connectivity rather than advanced network segmentation.

Replacing the entire network infrastructure was outside the scope of the project.

Instead, the segmented homelab was designed to operate alongside the existing network.

### Reliability

The homelab should not become a required dependency for unrelated devices.

This influenced the decision to place the segmented environment behind its own OPNsense firewall rather than replacing the existing network gateway.

### Cost

The project was designed to reuse existing and repurposed hardware where possible.

Only equipment required to support routing, firewalling, and VLAN-aware switching was added.

### Network Performance

Gigabit Ethernet provides sufficient bandwidth for the current services and workloads.

---

## Hardware

The design uses a combination of dedicated networking hardware and repurposed systems.

| Component | Role |
|---|---|
| OPNsense Appliance | Routing and firewalling for the segmented environment |
| Managed Switch | VLAN-aware switching |
| Ethernet Switching | General wired connectivity |
| Proxmox Hosts | Virtualization and hosted workloads |
| Pi-hole | DNS filtering |
| Existing Gateway | Upstream Internet connectivity |

Specific hardware models and device-level addressing are intentionally excluded from the public documentation.

---

## Initial Design

The original design considered using OPNsense as the primary router for the entire network.

Under that design, OPNsense would have handled:

- Routing
- Firewalling
- VLANs
- DNS
- DHCP
- Remote access

Early testing showed that replacing the existing network gateway introduced unnecessary compatibility and reliability concerns with the existing network infrastructure.

The design was therefore changed so that the existing network remained operational while OPNsense became the routing and security boundary specifically for the homelab.

This provided the networking features needed for the project while reducing the impact of configuration changes on unrelated devices.

---

## Final Network Design

The final design places the segmented homelab behind OPNsense while leaving the existing network infrastructure in place.

At a high level:

```text
Internet
   |
Existing Network
   |
OPNsense Firewall
   |
802.1Q Trunk
   |
Managed Switch
   |
   +---- VLAN 20 - Servers
   |
   +---- VLAN 50 - Management
```

OPNsense provides routing and firewall enforcement between the segmented networks.

The managed switch carries VLAN traffic between OPNsense and the virtualization infrastructure using IEEE 802.1Q tagging.

This design creates a dedicated security boundary for the homelab without requiring the lab infrastructure to replace the existing network.

---

## VLAN Design

Two VLANs were deployed for the initial implementation.

| Network | Purpose |
|---|---|
| VLAN 20 | Servers and hosted services |
| VLAN 50 | Infrastructure management |

The VLAN numbering scheme was intentionally kept simple and organized so additional network segments could be added later.

Exact IP addressing is excluded from the public documentation.

---

## Device Placement

### VLAN 20: Servers

VLAN 20 is used for systems that provide applications and network services.

Examples include:

- Containerized services
- DNS filtering
- Reverse proxy services
- Monitoring platforms
- Media and application services
- Other hosted workloads

These systems provide services to other devices and applications within the environment.

### VLAN 50: Management

VLAN 50 is used for administrative and infrastructure management systems.

Examples include:

- OPNsense management
- Managed switch administration
- Proxmox management interfaces
- Infrastructure documentation and management tools

Management systems are treated differently from normal hosted services because they provide administrative control over the environment.

Separating these systems creates a clearer security boundary and allows more restrictive firewall policy to be applied.

---

## Address Assignment

Systems that require consistent addressing generally use static assignments or other predictable addressing methods.

Consistent addresses are useful for infrastructure referenced by:

- DNS
- Monitoring
- Firewall rules
- Reverse proxy configurations
- Administrative tools

Dynamic addressing can still be used for systems that do not require a persistent address.

Exact device addresses are intentionally excluded from the public repository.

---

## Security Design

The security design is based on separating systems according to their purpose and allowing only the communication required for normal operation.

The server and management networks are treated as separate logical security zones.

At a high level, the design follows several principles:

- Normal client devices should not require unrestricted access to management interfaces.
- Server systems should not automatically receive unrestricted access to management systems.
- Administrative access should originate from trusted devices.
- DNS should be centrally controlled through Pi-hole.
- Remote management should use Tailscale rather than publicly exposed administrative interfaces.
- Public port forwarding should be avoided unless specifically required.
- Systems that require Internet connectivity should retain appropriate outbound access.
- Firewall exceptions should be limited to required services and destinations.

Detailed firewall policy is documented separately using sanitized examples.

---

## Design Decisions

Several major design decisions shaped the final implementation.

### OPNsense Instead of pfSense

Both pfSense and OPNsense were considered before the project began.

OPNsense was selected because I preferred its interface, development model, and update frequency while still receiving the routing, firewalling, VLAN, and remote-access functionality required for the project.

### VLANs Instead of Separate Physical Networks

VLANs were used instead of creating completely independent physical networks.

This allows multiple logical security zones to share the same switching infrastructure while remaining logically separated.

It also provided practical experience configuring IEEE 802.1Q VLAN tagging.

### Retaining the Existing Network

The existing upstream network remained in place rather than being replaced.

The household gateway still handles routing and DHCP. Household devices using the configured DNS path depend on OPNsense and Pi-hole for name resolution.

### Separate Server and Management Networks

Hosted services and management interfaces were placed on different VLANs because they serve different purposes and should not automatically receive the same level of network access.

### OPNsense as the Routing and Security Boundary

OPNsense became the central routing and firewall boundary for the segmented environment.

This provides a single location for controlling communication between network segments.

### Tailscale for Remote Access

Tailscale was selected for remote administration so management services could remain private instead of being directly exposed to the Internet.

---

## Final Network Topology

![Final Network Diagram](../diagrams/Final_Home_Network_Diagram.png)

[Download editable draw.io source](../diagrams/Final_Home_Network_Diagram.drawio)

The public topology diagram is intentionally sanitized and focuses on logical network design rather than device-specific addressing or physical placement.

---

## Expected Final State

The project was considered successfully implemented when the following conditions were met:

- Systems were placed in the appropriate network segments.
- Hosted services remained accessible where required.
- Management interfaces were protected from unnecessary access.
- Required Internet connectivity remained functional.
- DNS resolution operated consistently.
- Remote administrative access worked through Tailscale.
- Firewall policy matched the intended trust boundaries.
- VLAN tagging and routing functioned correctly.
- The environment was stable enough to maintain and document.
- Configuration changes could be tested without unnecessarily affecting unrelated devices.

The goal was not to replicate a full enterprise network.

The goal was to create a practical segmented environment that provided hands-on experience with networking, security, infrastructure management, and troubleshooting.

---

## Next Step

With the network design finalized, the next stage of the project was deploying OPNsense and configuring the interfaces required for the segmented environment.

[Continue to OPNsense Deployment](02-opnsense-deployment.md)
