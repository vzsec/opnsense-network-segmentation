# OPNsense Network Segmentation Lab
<p>
  <strong>Built with</strong> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/opnsense.svg" height="16" alt="">&nbsp;OPNsense
  &nbsp;·&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/proxmox.svg" height="16" alt="">&nbsp;Proxmox
  &nbsp;·&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/pi-hole.svg" height="16" alt="">&nbsp;Pi-hole
  &nbsp;·&nbsp;
  <img src="https://cdn.simpleicons.org/tailscale/737B87" height="16" alt="">&nbsp;Tailscale
  &nbsp;·&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/nginx-proxy-manager.svg" height="16" alt="">&nbsp;Nginx Proxy Manager
</p>

My hosted apps and management interfaces used to share the same network. I used OPNsense to put them on separate VLANs while keeping my existing household gateway in place.

I tested the setup against one Proxmox node on TCP `8006`. My admin desktop could open the web UI. The Media container timed out on the same IP and port, and OPNsense logged the block.

[Testing and validation](docs/06-testing-and-validation.md) · [Troubleshooting and lessons learned](docs/07-troubleshooting-and-lessons.md)

## How I set up the network

![Final network topology showing the household gateway, OPNsense, managed switch, and Proxmox hosts](diagrams/Final_Home_Network_Diagram.png)

*The household gateway stays upstream. OPNsense routes and filters lab traffic, and the managed switch carries both VLANs to the Proxmox hosts.*

- **Servers VLAN 20** hosts services such as Pi-hole, the reverse proxy, monitoring tools, and media applications.
- **Management VLAN 50** holds infrastructure management endpoints, including the Proxmox web interfaces and NetBox.

I used VLAN tags so both networks could share the same physical links. I set firewall rules to block general traffic between the VLANs and added exceptions for the admin and service connections I needed. Lab devices use Pi-hole for DNS. For household devices using the configured DNS path, Unbound on OPNsense forwards general queries to Pi-hole.

I configured Tailscale on OPNsense to reach both lab VLANs remotely. Split DNS sends queries for the lab domain to Pi-hole so I can use the same internal hostnames when I’m away from home.

## What I verified

| Check | Result |
| --- | --- |
| **Media LXC to Proxmox** | My admin desktop reached Proxmox on TCP `8006`. The Media LXC timed out on the same endpoint, and OPNsense logged the block. |
| **Infra LXC service connections** | The Infra LXC reached NetBox on TCP `8000`, OPNsense on TCP `443`, and the tested Proxmox node on TCP `8006`. The allow rules overlap, so the exact rule that handled each successful connection remains unverified. |
| **Normal DNS and web access** | The Media LXC resolved a public hostname through Pi-hole and reached a public website over IPv4 HTTPS. |
| **Direct external DNS** | Pi-hole received replies from the tested upstream resolver. OPNsense logged blocks when the Media LXC queried that same resolver on UDP and TCP port `53`. |
| **Tailscale over cellular** | My laptop reached the tested Proxmox endpoint with Tailscale connected. The same check failed with it disconnected. While connected, I also queried Pi-hole directly and resolved an internal hostname to the expected private address. |

![OPNsense Live View showing blocked TCP traffic from the Servers VLAN to Proxmox on port 8006](screenshots/12-server-to-management-block.png)

*The firewall log shows which rule blocked the Media LXC’s attempt to reach Proxmox.*

## What went wrong and what I learned

**DHCP traffic reached the household network.** In an early setup, some household devices received network settings from OPNsense. I disconnected OPNsense to restore the household network, then changed the layout to create a clearer boundary between the two networks. That taught me to check which DHCP server and default gateway a client is actually using.

**I locked myself out of the managed switch.** A management VLAN change cut off access from my workstation. I factory reset the switch and reconfigured it. I now keep a switch port available for direct recovery so I have a way back in if another management change breaks access.

## Project documentation

| Chapter | What it covers |
| --- | --- |
| [01 · Planning and Design](docs/01-planning-and-design.md) | The original network, design decisions, and final topology |
| [02 · OPNsense Deployment](docs/02-opnsense-deployment.md) | Interfaces, VLAN tagging, DHCP, and managed switch setup |
| [03 · Firewall Hardening](docs/03-firewall-hardening.md) | Rule ordering, administrator access, and service exceptions |
| [04 · DNS Enforcement](docs/04-dns-enforcement.md) | Pi-hole, Unbound forwarding, and the scope of the DNS rules |
| [05 · Tailscale Remote Access](docs/05-tailscale-remote-access.md) | Subnet routes, remote firewall rules, and split DNS |
| [06 · Testing and Validation](docs/06-testing-and-validation.md) | **Commands, results, firewall logs, and retests** |
| [07 · Troubleshooting and Lessons Learned](docs/07-troubleshooting-and-lessons.md) | **Deployment problems, recovery steps, and what I learned** |

## How I Used AI

I used AI to help plan tests, interpret command output, organize the Markdown, and review the documentation for clarity and sensitive details. I configured the lab, ran the tests myself, and checked the write-up against my command output and OPNsense firewall logs.
