# Architecture

## Current topology

A NiPoGi mini PC runs Proxmox. OPNsense runs as a virtual machine and acts as the router and firewall. Its LAN connection carries the management network natively and the other networks as tagged VLANs. A managed switch connects the Proxmox host and UniFi access point.

```text
Internet
   |
[ FRITZ!Box ]
   |-- TCP 80/443 port forwards
   |
[ Proxmox host ]
   |-- [ OPNsense VM ] ---- VLAN trunk ---- [ Managed switch ] ---- [ UniFi AP ]
   |       |-- WAN connected to FRITZ!Box
   |       |-- DynDNS update to Strato
   |       +-- destination NAT to DMZ web service
   |
   |-- [ UniFi Network Application LXC ]
   |
   |-- [ Debian Docker VM - VLAN40 ]
   |       |-- NetBox
   |       |-- Immich
   |       +-- Supporting containers
   |
   |-- [ Home Assistant OS VM ]
   |       +-- Mosquitto MQTT add-on
   |
   +-- [ Debian DMZ LXC - VLAN41 ]
           |-- Caddy reverse proxy
           +-- Jukebox application
```

The UniFi Network Application runs in a Debian LXC. The access point is adopted and online. A separate Debian VM in VLAN40 (Services) runs Docker Engine and Docker Compose. VLAN41 is a separate DMZ for Internet-facing services.

## Responsibilities

- **Proxmox:** virtualization host for VMs and containers.
- **OPNsense:** routing, inter-VLAN firewalling, Internet access control, DHCP, DNS, mDNS repeating, DynDNS updates, and destination NAT.
- **UniFi Network Application:** management of the UniFi access point and WLAN configuration.
- **Docker VM:** runtime for containerized self-hosted applications.
- **NetBox:** infrastructure documentation and IP address management (IPAM).
- **Immich:** photo and video library, with a local machine-learning service for features such as Smart Search.
- **Home Assistant OS:** smart-home platform in a separate VM.
- **Mosquitto:** MQTT broker provided as a Home Assistant add-on.
- **Caddy:** reverse proxy for the public Jukebox service; handles HTTPS and forwards requests to the application.
- **Jukebox:** Internet-facing application hosted in the VLAN41 DMZ.

## Public service ingress and dynamic DNS

The Jukebox is hosted in a Debian LXC in VLAN41. Caddy and the Jukebox application are installed as separate services in that LXC. The public domain is hosted with Strato; OPNsense updates the configured DynDNS record with the current public IP address. This avoids depending on a fixed public IP.

Inbound TCP ports 80 and 443 are forwarded by the FRITZ!Box to the OPNsense WAN address. OPNsense then uses destination NAT to forward those ports to the DMZ LXC running Caddy. The application port is not exposed directly at the router. VLAN41 is intended for Internet-facing services and is isolated from internal networks by firewall policy.

A dedicated VPN subdomain pointing to the same dynamically updated public endpoint may be used in the future. This is a possible extension only; VPN-specific DNS records, port forwards, and service configuration are not yet documented as implemented.

## Docker services

- NetBox runs as a Docker Compose stack on the Debian Docker VM. Its stack includes the web application, background worker, PostgreSQL, and Valkey.
- Immich runs as a Docker Compose stack on the same VM, with its server, PostgreSQL, Redis/Valkey, and machine-learning service.
- Docker uses an explicit DNS server configuration on the host to provide reliable DNS resolution from containers.
- Immich machine learning normally runs locally on the Docker VM. An optional alternative is the Ubuntu installation on the gaming PC; that machine must be deliberately booted into Ubuntu with its hot-swap drive connected before it can provide the ML service.
- Document durable service placement and dependencies, not transient troubleshooting steps, password rotations, or private environment values.

## NetBox scope

The initial infrastructure inventory import is complete. NetBox is the source of truth for detailed devices, interfaces, VLANs, prefixes, and IP assignments. Application services are recorded in NetBox; add each newly deployed service there as it is created. Detailed firewall-rule and physical/logical connection records are optional follow-up work: model them where they materially help operations or troubleshooting, but do not pursue exhaustive documentation for its own sake. OPNsense remains the source of truth for the actual firewall configuration.

## Network security and discovery

OPNsense provides inter-VLAN routing and firewalling. All existing Cast receivers are in VLAN30. Discovery and Cast communication from VLAN50 Trusted Clients have been verified, and the required OPNsense firewall access is configured. mDNS discovery alone does not authorize Cast control or media traffic; both discovery and communication must be allowed.

Home Assistant is hosted separately in its own VM. Access from VLAN50 Trusted Clients is explicitly permitted to the Home Assistant service; this was required for the mobile app connection. Internal access currently uses HTTP. A private certificate authority (CA) to provide trusted HTTPS for internal services, including Home Assistant, is a planned future service and has not yet been deployed.

IPv6 is currently blocked/disabled. A complete IPv6 design—including addressing, routing, firewall policy, and validation—is deferred until a later phase.

See [NETWORK.md](NETWORK.md) for VLAN purposes and network policy, and [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) for current open work.
