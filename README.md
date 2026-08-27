# CoastalShield Secure Network Lab

Cisco Packet Tracer network security lab for a fictional Department of Forestry, Fisheries and the Environment Fisheries Branch. The project demonstrates segmented campus networking, VLSM planning, ASA firewall and DMZ placement, inter-site routing and a refined IDS/IPS, SIEM, VPN, and QoS security design.


## What This Project Shows

- VLSM subnet planning for administration, licensing, monitoring, HR/finance, vessel tracking, IT/logistics and environmental monitoring teams.
- VLAN-based segmentation with access ports, trunks, native VLAN handling and unused-port shutdown.
- Layer 3 switching and inter-VLAN routing for internal collaboration.
- ASA-style zone separation for inside, outside and DMZ traffic.
- DMZ hosting model for public web and email services.
- Site-to-site connectivity design across Cape Town, Durban and Port Elizabeth.
- Production hardening notes for least-privilege ACLs, IDS/IPS placement, centralized logging, VPN policy and QoS.

## Architecture Snapshot

```mermaid
flowchart LR
    Internet((Internet / WAN)) --> ASA[ASA Firewall]
    ASA --> DMZ[DMZ Services<br/>Web + Email]
    ASA --> Core[Core Layer 3 Switch]
    Core --> Admin[VLAN 10<br/>Administration]
    Core --> Licensing[VLAN 20<br/>Licensing + Compliance]
    Core --> Monitoring[VLAN 30<br/>Fisheries Monitoring]
    Core --> HR[VLAN 40<br/>HR + Finance]
    Internet --> Durban[Durban Router<br/>VLAN 50 + 60]
    Internet --> PE[Port Elizabeth Router<br/>VLAN 70]
```

## Repository Structure

```text
.
|-- README.md
|-- configs/
|   |-- asa/
|   |   `-- cape-town-asa-hardening.template.txt
|   `-- cisco-ios/
|       |-- core-switch-hardening.template.ios
|       `-- site-router-reference.template.ios
|-- docs/
|   |-- assignment-analysis.md
|   |-- github-publishing-checklist.md
|   |-- network-design.md
|   `-- security-controls.md
`-- packet-tracer/
    |-- README.md
    `-- dffe-secure-network-lab.pkt
```

## How To Open The Lab

1. Install Cisco Packet Tracer.
2. Open `packet-tracer/dffe-secure-network-lab.pkt`.
3. Inspect VLANs, trunks, router interfaces, ASA zones, and the connectivity test.
4. Use the documents in `docs/` as the public explanation of the design and the suggested production hardening.

## GitHub Description

Packet Tracer network security lab for a DFFE Fisheries scenario, covering VLAN segmentation, VLSM subnetting, ASA firewall/DMZ design, inter-site routing, and IDS/IPS/VPN hardening.

## Suggested Topics

`packet-tracer`, `network-security`, `cisco`, `vlan`, `subnetting`, `firewall`, `vpn`, `ids-ips`, `siem`, `cybersecurity-lab`

