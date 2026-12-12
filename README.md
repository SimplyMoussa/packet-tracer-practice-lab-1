# packet-tracer-practice-lab-1: Two-Site Campus Network 
A two-site campus network with redundant distribution and core layers, HSRP gateways, OSPF routing and DHCP relay. Each site has its own DHCP and DNS servers, and the two sites are joined by a WAN link between their edge routers.

> **Status:** Practice lab with the purpose to pass the CCNA exam.

## Contents

- [Topology](#topology)
- [Devices](#devices)
- [Addressing](#addressing)
- [Features](#features)
- [Getting started](#getting-started)
- [Verification](#verification)

## Topology

<img width="1857" height="548" alt="Capture d&#39;écran 2026-12-11 100424" src="https://github.com/user-attachments/assets/36d2b436-a250-4184-905c-38347bb9605b" />


## Devices

| Role | Site 1 | Site 2 |
|---|---|---|
| Edge routers (2911) | edge0 | edge1 |
| Core L3 switches (3560-24PS) | core0, core1 | core0-1, core1-1 |
| Distribution (2960-24TT) | dist0, dist1 | dist0-1, dist1-1 |
| Access (2960-24TT) | access0 to access3 | access0-1, access1-1, access2-1 |
| Servers | DNS, FTP, DHCP | DNS1, DHCP1 |
| PCs | PC0 to PC6 | PC7 to PC12 |
| Power distribution devices | 2 | 1 |

Totals: 38 devices, 48 links.

## Addressing

### Site 1

| VLAN | Subnet | HSRP gateway | core0 / core1 |
|---|---|---|---|
| 10 | 192.168.0.0/24 | 192.168.0.1 | .2 / .3 |
| 20 | 192.168.1.0/24 | 192.168.1.1 | .2 / .3 |
| 30 | 192.168.2.0/24 | 192.168.2.1 | .2 / .3 |
| 40 | 192.168.3.0/24 | 192.168.3.1 | .2 / .3 |
| 99 | 10.0.0.0/30 | n/a | 10.0.0.1 / 10.0.0.2 |

DHCP server: 192.168.0.6. DNS server: 192.168.0.5.

### Site 2

| VLAN | Subnet | HSRP gateway | core0-1 / core1-1 |
|---|---|---|---|
| 10 | 192.168.5.0/29 | 192.168.5.1 | .2 / .3 |
| 20 | 192.168.6.0/24 | 192.168.6.1 | .2 / .3 |
| 30 | 192.168.7.0/24 | 192.168.7.1 | .2 / .3 |
| 99 | 10.10.0.0/30 | n/a | 10.10.0.1 / 10.10.0.2 |

DHCP server (DHCP1): 192.168.5.6. DNS server (DNS1): 192.168.5.5.

### Routed links

| Link | Subnet |
|---|---|
| core0 to edge0 | 10.0.1.0/30 |
| core1 to edge0 | 10.0.2.0/30 |
| core0-1 to edge1 | 10.10.1.0/30 |
| core1-1 to edge1 | 10.10.2.0/30 |
| edge0 to edge1 (WAN) | 10.10.10.0/30 |

## Features

- **HSRP:** core0 and core0-1 are the active gateways (priority 110 with preempt). core1 and core1-1 are standby.
- **STP:** core0 is the root at priority 4096 for the Site 1 VLANs, and core1 is the backup at 8192. The same pattern applies at Site 2.
- **EtherChannel:** the core pairs are bundled over Fa0/21-23 (LACP).
- **OSPF:** process 2, area 0, on all cores and edge routers.
- **DHCP relay:** `ip helper-address` on the user VLAN SVIs points to the site DHCP server.
- **Redundant uplinks:** every access switch connects to both distribution switches.

## Getting started

1. Download `LAB-5-pt.pkt`.
2. Open it in Cisco Packet Tracer 9.0.
3. Wait about 30 seconds for HSRP and OSPF to converge.
4. Set the PCs to DHCP if they have not picked up an address.

## Verification

On a core switch (core0 shown):

```
show standby brief
show ip ospf neighbor
show ip route ospf
show etherchannel summary
```

From a PC command prompt:

```
ipconfig
ping 192.168.0.1
ping <a PC at the other site>
```

Failover test: shut down core0's uplinks, or power it off. The standby core should take over the gateway address, and pings should continue after a short gap.
