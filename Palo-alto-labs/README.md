# Palo Alto Networks Firewall Labs (PAN-OS)

Hands-on firewall and dynamic routing labs built in **VMware Workstation** using a Palo Alto Networks VM-Series firewall (`PA-FW10`). These labs demonstrate Layer 3 interface segmentation, security zones, and multi-virtual-router dynamic routing topologies.

## Lab Environment & Base Topology
* **Hypervisor:** VMware Workstation (5.5 GB RAM, 2 vCPUs)
* **Interfaces & Zones:**
  * `ethernet1/1` (`192.168.17.100/24`) — **Outside** zone (`default` Virtual Router, NAT to ISP)
  * `ethernet1/2` (`192.168.78.100/24`) — **Inside** zone (`default` Virtual Router)
  * `ethernet1/3` (`192.168.78.50/24`) — **Inside** zone (`VR-R1` Virtual Router, shared Layer 2 broadcast domain with `ethernet1/2`)
* **Simulated Internal Networks:** Loopback interfaces `loopback.1` – `loopback.4` (`1.1.1.1/32` – `4.4.4.4/32`)

## Included Labs
* **[Initial Working Lab](./initial-working-lab.md)** — Base VMware network adapter mapping, Layer 3 interface setup, security zones, and static default routing.
* **[RIP Dynamic Routing Lab](./rip-dynamic-routing-lab.md)** — Dynamic route exchange between virtual routers using RIP.
* **[OSPF Dynamic Routing Lab (Markdown)](./ospf-dynamic-routing-lab.md)** — Single-area OSPF (`Area 0.0.0.0`) neighbor adjacency between `default` and `VR-R1`, passive loopback advertisements, and default route protection.
* **[OSPF Palo Alto Lab Guide (PDF)](./OSPF%20Palo%20Alto%20Lab.pdf)** — Step-by-step visual walkthrough with PAN-OS and VMware configuration screenshots.

## Key Skills Demonstrated
* Multi-Virtual Router (`VR`) segmentation on a single PAN-OS instance
* OSPF Area `0.0.0.0` configuration, passive interfaces, and `Reject Default Route` upstream protection
* Routing table verification (`More Runtime Stats`, `A Oi` route flags, and neighbor `Full` state validation)
