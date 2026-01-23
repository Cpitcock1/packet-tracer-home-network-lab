# Packet Tracer Home Network Lab

This project is a Cisco Packet Tracer lab where I built a small “home network” style topology to practice core networking skills (IP addressing, DHCP, default gateway/DNS settings, and connectivity validation).

## Objectives
- Build a basic LAN topology in Cisco Packet Tracer
- Configure router interface addressing
- Configure DHCP for LAN clients
- Configure a server with a static IPv4 address
- Validate connectivity using `ping` and configuration verification commands

## Topology
The topology includes:
- 1 Router
- 1 Switch
- 1 PC (DHCP client)
- 1 Server (Static IPv4)
- Wireless access point + laptop (present in topology)


![Topology Diagram](screenshots/01_Topology_Diagram.png)
> Topology diagram showing router, switch, DHCP client PC, static server, and wireless access point/laptop.


## Addressing / Configuration Summary
- LAN Network: `192.168.10.0/24`
- Router (Default Gateway): `192.168.10.1`
- DNS Server: `192.168.10.10`
- PC (DHCP): `192.168.10.50`
- Server (Static): `192.168.10.10` (also used as DNS server in this lab)



## Verification / Proof
Screenshots are included showing:
- PC DHCP address assignment (`ipconfig /all`)
- PC IP configuration settings in Packet Tracer
- Successful ping tests:
  - PC → Default Gateway
  - PC → DNS Server
  - Server → Default Gateway
  - Router → PC
- Router verification:
  - `show ip interface brief`
  - `show running-config`

All screenshots are located in the `screenshots/` folder.

## Files
- `packet-tracer-home-network-lab.pkt` — Cisco Packet Tracer lab file
- `/screenshots` — configuration + connectivity verification screenshots

## Skills Demonstrated
- TCP/IP fundamentals
- DHCP configuration and validation
- Default gateway + DNS configuration
- Router interface configuration
- Basic troubleshooting / connectivity testing
- Documentation of results

