# Enterprise Campus Network Design

This project demonstrates a **professional enterprise campus network design** suitable for a medium‑sized organisation.  Unlike the repositories reviewed (which primarily provide collections of solved Packet‑Tracer labs【940732845069215†L0-L19】【75137920721312†L2-L13】), this project focuses on designing a *complete network from scratch* with proper documentation, diagrams and configuration files.  The design follows modern best practices, including hierarchical architecture, VLAN segmentation, routing protocols and redundancy.

## 1. Design goals

The network is built for a fictional company with three floors and multiple departments (Engineering, Human Resources, Finance and Guest Wi‑Fi).  The objectives are:

* Provide segmentation between departments using VLANs to enhance security and performance.
* Implement a **three‑tier hierarchical architecture** (core, distribution and access) for scalability and ease of management.
* Use **OSPF** as the dynamic routing protocol inside the campus and implement **HSRP** for default gateway redundancy.
* Provide centralised **DHCP**, **NAT** for Internet access and **AAA** for device management.
* Create a clear addressing scheme and documentation to support future expansion.

## 2. Network topology

The campus comprises the following devices:

| Layer        | Devices                                            |
|-------------|-----------------------------------------------------|
| **Core**       | 2 × multilayer switches acting as redundant core switches |
| **Distribution** | 2 × distribution switches per floor (one active, one standby) |
| **Access**       | 2 × access switches per floor (for user ports and PoE) |
| **Edge router**  | 1 × Internet router with NAT and site‑to‑site VPN capabilities |
| **Servers**      | DHCP, AAA and internal services (DNS, mail etc.) |

### 2.1 Addressing scheme

The network uses a private IP addressing plan summarised below.  Each VLAN is allocated a `/24` subnet.  The third octet increments by 10 per floor for easy identification.

| VLAN | Description       | Subnet     | Gateway      |
|-----:|------------------|-----------|-------------|
| 10   | Engineering      | 10.10.10.0/24 | 10.10.10.1  |
| 20   | Human Resources  | 10.10.20.0/24 | 10.10.20.1  |
| 30   | Finance          | 10.10.30.0/24 | 10.10.30.1  |
| 40   | Guest (Wi‑Fi)     | 10.10.40.0/24 | 10.10.40.1  |

### 2.2 Topology diagram

The following Mermaid diagram describes the physical and logical topology.  GitHub renders Mermaid diagrams automatically.

```mermaid
graph TD
    subgraph Core Layer
        C1[Core Switch 1]
        C2[Core Switch 2]
    end
    subgraph Distribution Layer
        D1_1[Dist Switch 1 – Floor 1]
        D1_2[Dist Switch 2 – Floor 1]
        D2_1[Dist Switch 1 – Floor 2]
        D2_2[Dist Switch 2 – Floor 2]
        D3_1[Dist Switch 1 – Floor 3]
        D3_2[Dist Switch 2 – Floor 3]
    end
    subgraph Access Layer
        A1_1[Access Switch 1 – Floor 1]
        A1_2[Access Switch 2 – Floor 1]
        A2_1[Access Switch 1 – Floor 2]
        A2_2[Access Switch 2 – Floor 2]
        A3_1[Access Switch 1 – Floor 3]
        A3_2[Access Switch 2 – Floor 3]
    end
    subgraph Edge
        R1[Edge Router]
        FW[Firewall]
    end
    C1 -- redundant links --> C2
    C1 -- uplinks --> D1_1
    C1 -- uplinks --> D2_1
    C1 -- uplinks --> D3_1
    C2 -- uplinks --> D1_2
    C2 -- uplinks --> D2_2
    C2 -- uplinks --> D3_2
    D1_1 -- downlinks --> A1_1
    D1_1 -- downlinks --> A1_2
    D1_2 -- downlinks --> A1_1
    D1_2 -- downlinks --> A1_2
    D2_1 -- downlinks --> A2_1
    D2_1 -- downlinks --> A2_2
    D2_2 -- downlinks --> A2_1
    D2_2 -- downlinks --> A2_2
    D3_1 -- downlinks --> A3_1
    D3_1 -- downlinks --> A3_2
    D3_2 -- downlinks --> A3_1
    D3_2 -- downlinks --> A3_2
    C1 -- uplink --> R1
    C2 -- uplink --> R1
    R1 -- internet --> FW
```

## 3. Configuration files

The `configs` directory contains example Cisco IOS configuration files for each major device in the topology.  These include:

* `core1.conf` and `core2.conf` – Core switches configured for OSPF, HSRP, inter‑VLAN routing and redundant uplinks.
* `dist_FloorX_switch.conf` – Distribution switches with VLAN trunking, routing to the core and HSRP standby roles.
* `access_FloorX_switch.conf` – Access switches configured with access ports, port security and VLAN assignments.
* `edge_router.conf` – Edge router performing NAT, DHCP relay, OSPF adjacency to the core and supporting a placeholder for future site‑to‑site VPN.
* `firewall_rules.txt` – High‑level firewall rule set (permit required traffic, deny everything else).

All configuration examples are well‑commented to explain the reasoning behind each command.

## 4. How to use this project

1. Clone or download this repository.
2. Open the `enterprise-campus-network` folder.
3. Review the `README.md` for the design overview and study the Mermaid diagram.
4. Explore the `configs` directory to examine individual device configurations.  These can be adapted to your own Packet‑Tracer or GNS3 lab.

## 5. Further reading

To extend this design you might integrate wireless controllers, implement 802.1X authentication with RADIUS, or connect a remote branch (see the **branch-office-vpn** project for an example).  Remember to regularly back up your configuration and test failover scenarios.