# Testing and Validation

## Validation Goals

I tested whether OPNsense blocked the Media LXC from reaching one Proxmox node on TCP `8006` and allowed the Infra LXC to reach its approved service endpoints. I also checked default DNS through Pi-hole, direct DNS to one public resolver, IPv4 HTTPS access, ICMP reachability, and Tailscale access to a tested service on each VLAN.

## Test Environment

| Test source | Network or role |
| --- | --- |
| Admin desktop | Approved source for local management access |
| Infra LXC | Servers VLAN (VLAN 20), with exceptions for shared services |
| Media LXC | Servers VLAN (VLAN 20), without a Proxmox exception |
| Pi-hole LXC | Servers VLAN (VLAN 20), with an upstream DNS exception |
| Windows laptop | Phone cellular hotspot for remote tests |

The Proxmox and NetBox targets were on the Management VLAN (VLAN 50). I checked the Infra and Media LXC addresses before using them as test sources and verified the Servers interface assignment in OPNsense.

For the Proxmox and external DNS block tests, I first reached the destination from an approved source. I then matched each failed connection or query to an OPNsense Live View entry. The commands use uppercase placeholders for internal addresses and hostnames.

## Management Web UI Reachability

| Source | Destination | Expected | Observed | Result |
| --- | --- | --- | --- | --- |
| Admin desktop | Proxmox web UI, TCP `8006` | Allow | The browser showed a certificate warning on the direct IP, then loaded the UI after I continued | Pass |
| Admin desktop | OPNsense HTTPS hostname | Allow | The OPNsense login page opened at the expected hostname | Pass |

The direct Proxmox check established that the service was reachable before I tried it from the Servers VLAN.

## Inter-VLAN Isolation Tests

I ran this TCP check against the same Proxmox node from both Server VLAN containers. The initial Infra result is explained in [Findings, Fixes, and Retests](#findings-fixes-and-retests).

```bash
nc -nvz -w 5 PROXMOX_IP 8006
```

| Source | Expected | Observed | Result |
| --- | --- | --- | --- |
| Media LXC | Block | Connection timed out. Live View showed TCP `8006` blocked by **Block Servers from Management** | Pass |
| Infra LXC | Allow under the configured exceptions | TCP `8006` was open | Pass |

![OPNsense Live View showing the Servers VLAN block to Proxmox on TCP 8006](../screenshots/12-server-to-management-block.png)

## Internet Access Tests

I ran this command from the Media LXC.

```bash
curl -4 -I --max-time 10 https://example.com
```

The request returned **`HTTP/2 200`**, confirming that the Media LXC could reach a public site over IPv4 HTTPS.

## DNS Enforcement Tests

| Source | Destination | Expected | Observed | Result |
| --- | --- | --- | --- | --- |
| Media LXC | Default resolver, Pi-hole on port `53` | Resolve through Pi-hole | `nslookup` identified Pi-hole and returned records for `example.com` | Pass |
| Pi-hole LXC | `1.1.1.1:53`, default DNS query | Allow | `nslookup` returned records from the external resolver | Pass |
| Media LXC | `1.1.1.1:53/UDP` | Block | The query failed, and Live View showed **Block Servers from External DNS** | Pass |
| Pi-hole LXC | `1.1.1.1:53/TCP` | Allow | `dig` returned `NOERROR` and identified the transport as TCP | Pass |
| Media LXC | `1.1.1.1:53/TCP` | Block | The query timed out, and Live View showed a TCP block under the same rule | Pass |

I first checked the Media LXC's default resolver.

```bash
nslookup example.com
```

For each command below, I tested from the Pi-hole LXC first, then repeated it from the Media LXC against the same public resolver. The `dig` command forces TCP.

```bash
nslookup example.com 1.1.1.1
dig +tcp +time=3 +tries=1 @1.1.1.1 example.com
```

![OPNsense Live View showing a direct external DNS query blocked on UDP port 53](../screenshots/13-external-dns-block.png)

## Service Exception Tests

| Source | Destination | Expected | Observed | Result |
| --- | --- | --- | --- | --- |
| Infra LXC | NetBox, TCP `8000` | Allow | `nc` reported `open` | Pass |
| Infra LXC | OPNsense Management interface, TCP `443` | Allow | `nc` reported `open` | Pass |

I ran both checks from the Infra LXC.

```bash
nc -nvz -w 5 NETBOX_IP 8000
nc -nvz -w 5 OPNSENSE_MGMT_IP 443
```

I also checked the OPNsense hostname used by Homarr. From the Infra LXC, it resolved to the reverse proxy. Nginx Proxy Manager showed the OPNsense Management interface on TCP `443` as the upstream. The direct TCP check verified that backend endpoint was reachable from Infra.

## Tailscale Tests

I ran these checks from the Windows laptop on a phone cellular hotspot. I ran `Test-NetConnection` with Tailscale disconnected and repeated it with Tailscale connected. The DNS checks used the connected state.

| Check | Tailscale state | Expected | Observed | Result |
| --- | --- | --- | --- | --- |
| Proxmox, TCP `8006` | Disconnected | Unreachable | `Test-NetConnection` returned `False` | Pass |
| Same Proxmox endpoint | Connected | Reachable | The same command returned `True` | Pass |
| Direct query to Pi-hole | Connected | DNS reply from the Server VLAN | Pi-hole returned records for `example.com` | Pass |
| OPNsense hostname through Windows DNS | Connected | Private reverse proxy address | `Resolve-DnsName` returned the same address as a direct Pi-hole lookup | Pass |

```powershell
Test-NetConnection PROXMOX_IP -Port 8006 -InformationLevel Quiet
nslookup example.com PIHOLE_IP
nslookup INTERNAL_HOSTNAME PIHOLE_IP
Resolve-DnsName -Name INTERNAL_HOSTNAME -Type A -DnsOnly
```

MagicDNS provides names for devices on the tailnet. The lab domain uses a separate split DNS setting with Pi-hole as its restricted nameserver. The normal Windows lookup returned the same private reverse proxy address as the direct Pi-hole lookup.

![Tailscale split DNS configuration using Pi-hole for the lab domain](../screenshots/11-tailscale-split-dns.png)

## ICMP Monitoring Path

A ping from the Infra LXC received ICMP echo replies from the OPNsense Management interface listed in `UPTIME_TARGETS`. This verified host-level ICMP reachability to that endpoint.

```bash
ping -n -c 3 -W 2 OPNSENSE_MGMT_IP
```

## Findings, Fixes, and Retests

### Infra LXC reached Proxmox unexpectedly

The Infra LXC reached Proxmox on TCP `8006`, which I initially expected to be blocked. The Uptime Kuma exception matches the `INFRA_DOCKER` source IP, so traffic from a shell on the Infra LXC can match it. The Homarr rule also covers Proxmox on TCP `8006` and NetBox on TCP `8000`. The successful TCP connections verified reachability, and the exact matching pass rules remain unverified.

I corrected the test source by repeating the same TCP check from the Media LXC. The connection timed out, and OPNsense logged the block under **Block Servers from Management**. The overlap between the Infra allow rules remains a configuration review item.

### The external DNS block was missing from Live View

The Media LXC's first direct DNS query to `1.1.1.1` failed, but Live View showed no matching entry. I enabled **Log** on **Block Servers from External DNS**, applied the change, and reran the test. OPNsense logged the UDP block shown above. A separate TCP test timed out and produced a matching block under the same rule.

### Two aliases contained unexpected entries

| Alias | What I changed | How I verified it |
| --- | --- | --- |
| `NETBOX_PORT` | Removed `Pihole_DNS` and kept `8000` | NetBox still loaded through its usual proxy hostname |
| `DNS_UPSTREAMS` | Removed `PROXMOX_NODES` and kept the intended Cloudflare resolvers, `1.1.1.1` and `1.0.0.1` | Repeated `nslookup` against `1.1.1.1`. Pi-hole received an answer. The Media LXC's query failed, and Live View logged the block |

## Final Validation

OPNsense blocked the Media LXC's TCP connection to the tested Proxmox node and its direct UDP and TCP DNS queries to `1.1.1.1`. The Media LXC could still resolve through Pi-hole and reach a public site over IPv4 HTTPS. The tested Infra connections worked, and the cellular hotspot checks verified remote access to a service on each VLAN. Monitoring validation covered ICMP reachability from the Infra LXC.
