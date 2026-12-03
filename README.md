[README.md](https://github.com/user-attachments/files/35835073/README.md)
# Enterprise Network Lab (HQ + Branch + ISP)

A small enterprise network built in **Cisco Packet Tracer** (8.2.2) where **every device can ping every other device**.

![Topology](docs/topology.png)

## Features
- Router-on-a-Stick (inter-VLAN routing) at HQ
- VLANs: 10 (Sales), 20 (IT)
- OSPF single area (Area 0) between HQ and Branch, with a default route originated by R1
- DHCP server on each router (HQ VLANs on R1, Branch LAN on R2)
- NAT overload (PAT) to the simulated Internet (`8.8.8.8`)
- Full any-to-any reachability, including the ISP router (static return routes)

## Repository Structure
```
.
├── README.md
├── LICENSE
├── docs/
│   └── topology.png
└── packet-tracer/
    ├── Enterprise_Lab.pkt    # ready-to-open Packet Tracer file
    └── cli-configs.txt       # same configs as paste-ready CLI commands
```

## Topology (Mermaid)
```mermaid
graph LR
  PC1[PC1 VLAN10] --- SW1
  PC2[PC2 VLAN20] --- SW1
  SW1 -- Trunk --- R1
  R1 -- 10.0.12.0/30 --- R2
  R2 --- SW2 --- PC3[PC3 Branch]
  R1 -- 200.1.1.0/30 --- ISP[ISP 8.8.8.8]
```

## Links
| Device | Port | Connects to |
|---|---|---|
| R1 | g0/0 | ISP g0/0 |
| R1 | g0/1 | R2 g0/1 |
| R1 | g0/2 | SW1 g0/1 (trunk) |
| R2 | g0/0 | SW2 f0/1 |
| SW1 | f0/1, f0/2 | PC1 (VLAN 10), PC2 (VLAN 20) |
| SW2 | f0/2 | PC3 |

## IP Addressing
| Network | Subnet | Gateway |
|---|---|---|
| VLAN 10 Sales | 192.168.10.0/24 | 192.168.10.1 (R1) |
| VLAN 20 IT | 192.168.20.0/24 | 192.168.20.1 (R1) |
| Branch LAN | 192.168.30.0/24 | 192.168.30.1 (R2) |
| R1 - R2 | 10.0.12.0/30 | R1 .1 / R2 .2 |
| R1 - ISP | 200.1.1.0/30 | ISP .1 / R1 .2 |
| Internet (simulated) | 8.8.8.8/32 | ISP loopback |

## How to Use
Open `packet-tracer/Enterprise_Lab.pkt` and wait about a minute for OSPF and DHCP to converge.
If the PCs have no address yet, set them to DHCP (Desktop > IP Configuration > DHCP).

Alternatively, build the topology yourself and paste each device's section from `packet-tracer/cli-configs.txt`.

## How "ping everything" works
- **Inter-VLAN / Branch:** R1 routes between VLAN 10 and 20; OSPF carries all LANs between R1 and R2.
- **PCs -> Internet:** R1 has a default route to the ISP and PATs the LAN subnets to `200.1.1.2`.
- **ISP -> LANs:** the ISP has static routes for `192.168.0.0/16` and `10.0.12.0/30` via R1 (`200.1.1.2`).
- **No NAT toward the ISP link:** the `NAT_LIST` ACL skips `200.1.1.0/30`, so replies to pings *from* the ISP are not translated.

## Verification
```
R1# show ip ospf neighbor
R1# show ip route
R1# show ip nat translations
R1# show ip dhcp binding

PC1> ping 192.168.20.x   (PC2)   OK
PC1> ping 192.168.30.x   (PC3)   OK
PC2> ping 192.168.30.x   (PC3)   OK
PC1/PC2/PC3> ping 8.8.8.8        OK (via NAT)
PC1/PC2/PC3> ping 200.1.1.1      OK

ISP# ping 192.168.10.x           OK
ISP# ping 192.168.20.x           OK
ISP# ping 192.168.30.x           OK
ISP# ping 10.0.12.2              OK
```
Replace `x` with the address each PC received from DHCP (see `show ip dhcp binding` on R1/R2).

## Notes
- The `.pkt` file was edited programmatically and has not been opened in Packet Tracer itself.
  If anything looks off, rebuild from `cli-configs.txt`.
- DHCP excludes `.1` - `.10` in each subnet, so the first PC in each LAN gets `.11`.

## License
MIT
