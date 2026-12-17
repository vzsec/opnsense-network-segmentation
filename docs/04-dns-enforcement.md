
# DNS Enforcement

*Note: Internal network addresses and hostnames are omitted or replaced with sanitized examples where appropriate.*

## Overview

After establishing a restrictive firewall policy, the next stage of the project focused on centralizing DNS resolution and preventing devices within the segmented homelab from using unauthorized DNS servers.

Although Pi-hole was already operating before the OPNsense deployment, devices could manually configure alternative DNS servers and bypass the intended DNS infrastructure.

This stage focused on:

- Centralizing DNS resolution through Pi-hole
- Restricting unauthorized external DNS requests
- Mitigating DNS bypass through encrypted DNS protocols
- Preserving internal domain resolution
- Maintaining compatibility with existing hosted services
- Extending DNS filtering to the upstream household network

The goal was to establish a controlled DNS architecture that improved network security while preserving the functionality of the existing environment.

---

## Original DNS Configuration

Before OPNsense was introduced, Pi-hole was hosted in a Linux container on the primary Proxmox server.

The household gateway was configured to distribute the Pi-hole address as its DNS server, allowing household devices to benefit from centralized DNS filtering and advertisement blocking.

Pi-hole also maintained local DNS records used to access applications hosted within the homelab.

Although this configuration provided centralized DNS resolution, it did not enforce its use.

Devices could manually configure alternative DNS servers and communicate directly with external resolvers, bypassing Pi-hole and its filtering capabilities.

The introduction of OPNsense provided an opportunity to enforce DNS restrictions within the newly segmented network.

---

## DNS Security Objectives

DNS is a critical component of network communication because it allows devices to resolve domain names into IP addresses.

If a system were compromised, an attacker could potentially modify its DNS configuration to use an unauthorized or malicious resolver. This could allow fraudulent DNS responses to redirect users or applications toward unintended destinations.

This type of unauthorized modification is commonly associated with DNS hijacking.

By restricting access to unauthorized DNS servers, the firewall reduces the ability of compromised or improperly configured devices to bypass the approved DNS infrastructure through conventional DNS requests.

The primary security objectives were to:

- Restrict conventional DNS requests to approved resolvers
- Prevent unauthorized external DNS communication
- Limit the ability of devices to bypass centralized DNS filtering
- Preserve visibility into DNS activity
- Reduce opportunities for unauthorized DNS redirection

These restrictions provide an additional layer of protection but do not eliminate every possible DNS-based attack or bypass technique.

---

## DNS Architecture

Pi-hole serves as the primary DNS resolver for the segmented homelab.

The DNS architecture separates filtering, forwarding, local domain resolution, and application access into distinct functions.

| Component | Purpose |
|---|---|
| Pi-hole | Centralized DNS filtering and local domain resolution |
| OPNsense | Firewall enforcement and DNS forwarding for household devices |
| Unbound | Processes and forwards DNS requests received by OPNsense |
| Dnsmasq | Handles applicable local domain resolution |
| Cloudflare DNS | Provides upstream public DNS resolution |
| Nginx Proxy Manager | Routes application connections using internal hostnames |

Devices within the Server and Management VLANs are configured to use Pi-hole directly.

Household devices use OPNsense as their DNS server, allowing Unbound to forward general DNS requests to Pi-hole without requiring direct access to the Server VLAN.

General DNS resolution follows these paths:

**Homelab DNS:**

`Homelab Device > Pi-hole > Cloudflare DNS`

**Household DNS:**

`Household Device > OPNsense / Unbound > Pi-hole > Cloudflare DNS`

Local DNS records and cached responses can be resolved without forwarding every request to an external resolver.

This architecture provides centralized filtering while preserving the separation between the household network and the segmented homelab.

---

## Pi-hole Configuration

Pi-hole operates within a dedicated Linux container hosted on the primary Proxmox server and is located on the Server VLAN.

A static IP address was assigned to the container to ensure that its DNS address remains consistent.

Pi-hole uses Cloudflare as its upstream DNS provider.

| Setting | Configuration |
|---|---|
| Hosting Platform | Proxmox |
| Deployment Type | Linux Container (LXC) |
| Network Segment | Server VLAN |
| Address Assignment | Static |
| Primary Upstream DNS | `1.1.1.1` |
| Secondary Upstream DNS | `1.0.0.1` |
| Upstream Provider | Cloudflare |
| Local DNS Records | Enabled |
| DNS Filtering | Enabled |

The following screenshot shows the upstream DNS configuration in Pi-hole, with both Cloudflare IPv4 resolvers selected.

![Pi-hole Upstream DNS Configuration](../screenshots/06-pihole-upstream-dns.png)

Pi-hole processes DNS requests using its configured filtering policies and local DNS records.

Requests requiring external resolution are forwarded to the configured upstream DNS servers.

Dedicated firewall permissions allow Pi-hole to communicate with its approved upstream resolvers while restricting other devices from initiating unauthorized conventional DNS requests.

---

## DNS Address Assignment

Systems within the homelab primarily use static IP addresses to maintain consistent addressing for hosted services and management infrastructure.

DNS settings for applicable Linux containers are configured through Proxmox alongside their network configuration.

When deploying a new container, its network address and DNS configuration are assigned according to the intended network segment and service requirements.

The Pi-hole address is used as the approved DNS server for systems within the homelab.

This provides consistent DNS configuration across hosted services and reduces dependence on dynamically assigned network settings.

Firewall enforcement provides an additional security control beyond the DNS settings configured on individual systems.

If a system attempts to use an unauthorized external DNS resolver, the applicable firewall restrictions prevent that communication from occurring over the restricted protocols and ports.

---

## Local DNS and Reverse Proxy Integration

In addition to filtering public DNS requests, Pi-hole maintains local DNS records for applications hosted within the homelab.

These records allow services to be accessed using descriptive domain names rather than individual IP addresses and application ports.

Local DNS records resolve the configured application hostnames to the address of Nginx Proxy Manager.

Nginx Proxy Manager receives the subsequent client connection and uses the requested hostname to determine which internal application should receive the traffic.

The application access process follows four stages:

1. A client requests the domain name of an internal application.

2. Pi-hole resolves the domain name to the address of Nginx Proxy Manager.

3. The client establishes a connection to Nginx Proxy Manager using the resolved address.

4. Nginx Proxy Manager identifies the requested hostname and forwards the connection to the appropriate internal service.

HTTPS connections are secured using certificates issued by Let's Encrypt.

This separates DNS resolution from application routing and allows multiple hosted applications to be accessed through a centralized reverse proxy.

The integration also simplifies service management because changes to backend application addresses or ports can be handled through the reverse proxy without requiring changes to the corresponding local DNS records.

---

## VLAN DNS Enforcement

DNS enforcement was implemented through interface-specific firewall rules on the Server and Management VLANs.

Rather than relying exclusively on the DNS settings configured on individual devices, OPNsense restricts which destinations can receive routed DNS traffic.

Firewall aliases were used to identify approved DNS hosts, upstream resolvers, and DNS-related ports.

The primary conventional DNS policies are summarized below.

| Interface | Source | Destination | Action |
|---|---|---|---|
| Servers | Pi-hole | Approved Upstream DNS | Allow |
| Servers | Server Network | Pi-hole | Allow |
| Servers | Server Network | Other DNS Destinations | Block |
| Management | Management Network | Pi-hole | Allow |
| Management | Management Network | Other DNS Destinations | Block |
| WAN | Household Network | OPNsense DNS | Allow |

These rules apply to conventional IPv4 DNS communication using TCP and UDP port 53.

The following screenshot shows the complete DNS firewall rule category, including approved DNS permissions, conventional DNS restrictions, and encrypted DNS blocking rules across the Server, Management, and WAN interfaces.

![DNS Firewall Rules](../screenshots/07-dns-firewall-rules.png)

The permissions allow Pi-hole to perform external DNS resolution while preventing other systems from directly communicating with unauthorized external DNS servers over port 53.

The Management VLAN receives a specific exception permitting access to Pi-hole despite the general restrictions on inter-VLAN communication.

Communication between systems on the same VLAN does not necessarily traverse OPNsense and is therefore not subject to the same routed firewall enforcement.

---

## External DNS Restrictions

Unauthorized conventional DNS requests are blocked rather than redirected to Pi-hole.

This approach was selected to enforce the intended DNS configuration without silently modifying the destination of unauthorized requests.

A device attempting to use an unauthorized external DNS resolver will be unable to complete the request over TCP or UDP port 53 when the traffic traverses the applicable firewall rules.

No manually configured destination NAT rules were created to redirect DNS requests.

Rule ordering was important to ensure that approved DNS traffic remained functional.

DNS permissions and restrictions were placed in the following general order:

1. Allow Pi-hole to communicate with approved upstream DNS servers.
2. Allow devices to communicate with Pi-hole.
3. Block unauthorized conventional DNS requests.
4. Block standard encrypted DNS ports.
5. Apply the remaining service, network isolation, and Internet access policies.

The Pi-hole upstream exception applies to the Server interface because Pi-hole is hosted on the Server VLAN.

Placing these restrictions before general Internet access rules prevents broader outbound permissions from unintentionally allowing unauthorized DNS communication.

The overall firewall rule organization is documented in [Firewall Hardening](03-firewall-hardening.md).

---

## Encrypted DNS Restrictions

Conventional DNS restrictions alone do not prevent devices from using alternative DNS protocols.

Encrypted DNS protocols can provide privacy by encrypting DNS requests, but they can also allow devices to bypass centralized DNS filtering when unauthorized resolvers are used.

Two encrypted DNS protocols were addressed during this stage:

| Protocol | Transport | Standard Port |
|---|---|---|
| DNS over TLS (DoT) | TCP | 853 |
| DNS over QUIC (DoQ) | UDP | 853 |

A dedicated firewall alias was created to identify the standard port used by these protocols.

| Setting | Value |
|---|---|
| Name | `ENCRYPTED_DNS_PORTS` |
| Type | Port(s) |
| Content | `853` |
| Purpose | Identify the standard DoT and DoQ port |

Individual blocking rules were then created on both the Server and Management interfaces.

An example of the Server VLAN rule is shown below.

| Setting | Configuration |
|---|---|
| Action | Block |
| Interface | Servers |
| Direction | In |
| IP Version | IPv4 |
| Protocol | TCP/UDP |
| Source | Server VLAN network |
| Destination | Any |
| Destination Port | `ENCRYPTED_DNS_PORTS` |
| Logging | Enabled |
| Description | Block Servers from Encrypted DNS |

The Management VLAN uses an equivalent rule with its respective network as the source.

These rules were placed directly below the existing conventional DNS blocking rules.

The additional restrictions reduce opportunities for devices to bypass Pi-hole using standard DoT and DoQ connections without interfering with Pi-hole's existing conventional DNS communication.

DNS over HTTPS was not included in these restrictions because it commonly uses port 443, which is also required for normal HTTPS communication.

---

## OPNsense and Unbound

Unbound was configured on OPNsense to provide DNS resolution to devices on the upstream household network.

Rather than configuring household devices to communicate directly with Pi-hole across the network boundary, OPNsense acts as a DNS intermediary.

Unbound uses query forwarding to send general DNS requests to Pi-hole using port 53.

A separate forwarding configuration directs queries for the local `home.arpa` domain to Dnsmasq using its configured local service port.

| Query Type | Forwarding Destination | Port |
|---|---|---|
| General DNS Queries | Pi-hole | 53 |
| `home.arpa` | Local Dnsmasq Service | 53053 |

The following screenshot shows the Unbound query forwarding configuration, including the forwarding entries for Pi-hole and the local Dnsmasq service.

![Unbound Query Forwarding](../screenshots/08-unbound-query-forwarding.png)

This allows OPNsense to support local domain resolution while using Pi-hole for general DNS filtering.

Pi-hole forwards external DNS requests directly to Cloudflare rather than forwarding them back to Unbound.

Maintaining this separation avoids creating a circular DNS forwarding dependency between OPNsense and Pi-hole.

---

## Household Network DNS Integration

Although the household network remains outside the segmented homelab, OPNsense was configured to provide DNS resolution to devices on the upstream network.

A dedicated firewall rule permits DNS requests from the household network to OPNsense.

| Setting | Configuration |
|---|---|
| Action | Pass |
| Interface | WAN |
| Source | Household Network |
| Destination | OPNsense DNS |
| Protocol | TCP/UDP |
| Destination Port | 53 |

This allows household devices to communicate with the DNS service running on OPNsense without granting them general access to the protected network segments.

The household gateway was configured to distribute the OPNsense WAN address as its DNS server through DHCP.

As household devices receive updated network configurations, their DNS requests can be processed through Unbound and forwarded to Pi-hole for filtering and resolution.

This provides centralized DNS filtering while maintaining the existing household network architecture.

Unlike devices within the Server and Management VLANs, household devices remain outside the primary DNS enforcement boundary.

Because OPNsense is not their default gateway, household devices can potentially communicate with alternative external DNS resolvers without traversing the homelab firewall.

---

## DNS Logging and Visibility

Centralized DNS resolution provides additional visibility into the domains requested by devices using the approved DNS infrastructure.

Pi-hole maintains DNS query information that can be used to investigate resolution problems, filtering behavior, and unexpected domain requests.

Logging was also enabled on the encrypted DNS blocking rules in OPNsense.

These logs provide information about attempted connections to restricted encrypted DNS ports.

| Monitoring Source | Purpose |
|---|---|
| Pi-hole Query Log | Review DNS requests and filtering activity |
| OPNsense Firewall Logs | Identify traffic matched by logged firewall rules |

Together, these monitoring capabilities support troubleshooting and provide visibility into attempts to communicate through restricted DNS protocols.

Unexpected DNS activity can indicate misconfigured applications or potential security concerns. However, blocked traffic alone does not establish that a device has been compromised.

---

## Security Limitations

Although the implemented restrictions improve control over DNS communication, several limitations remain.

### DNS over HTTPS

DNS over HTTPS (DoH) commonly uses port 443, which is also used by normal HTTPS traffic.

Blocking this port would interfere with legitimate websites and applications.

Dedicated DoH filtering was not implemented during this project. Devices may therefore retain the ability to bypass centralized DNS resolution using unauthorized DoH services.

### IPv6

The implemented DNS restrictions explicitly address IPv4 traffic.

IPv6 routing and DNS enforcement were not independently validated as part of this implementation.

Additional configuration and testing would be required before equivalent DNS enforcement could be established for IPv6.

### Intra-VLAN Communication

Traffic between devices within the same VLAN can be switched directly without traversing OPNsense.

As a result, the firewall cannot independently enforce DNS restrictions against every possible resolver hosted within the same network segment.

Addressing this limitation would require additional security controls, such as host-based firewalls, switch-level restrictions, or further network segmentation.

### Household Network Enforcement

The household network remains outside the OPNsense routing boundary.

Although household devices can use the centralized DNS infrastructure, OPNsense cannot enforce their use of that infrastructure when their traffic follows an alternative network path.

### Service Availability

Pi-hole currently operates as a single DNS service hosted on the primary Proxmox server.

An outage affecting this server or its Pi-hole container could interrupt DNS resolution for devices that depend on it.

Potential future improvements include deploying a secondary Pi-hole instance on separate hardware and configuring automatic system recovery following power loss.

These improvements would reduce dependence on a single DNS host and improve the reliability of household and homelab DNS resolution.

---

## Final Outcome

The DNS enforcement stage established a centralized DNS architecture using Pi-hole, OPNsense, and Unbound.

Lab devices are configured to use Pi-hole for DNS. The firewall is configured to block routed IPv4 traffic from the Server and Management VLANs on TCP and UDP port `853`. The validation tests confirmed the recorded DNS block on TCP and UDP port `53` against the tested resolver.

Local DNS records and reverse proxy integration continue to provide access to hosted applications through descriptive domain names and HTTPS.

Household DNS integration was configured through OPNsense without granting household devices unrestricted access to the segmented networks.

Normal DNS resolution remained functional following the introduction of the additional encrypted DNS restrictions.

Detailed testing procedures and results are covered in [Testing and Validation](06-testing-and-validation.md).

---

## Next Step

With centralized DNS resolution and network-level DNS restrictions established, the next stage focused on providing secure remote access to the homelab through Tailscale.

[Continue to Tailscale Remote Access](05-tailscale-remote-access.md)
