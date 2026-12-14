# Palo Alto Firewall Labs

Practical routing and security labs built in **VMware Workstation** on a VM-Series firewall (`PA-FW10`) alongside two Slax Linux endpoints. These exercises demonstrate zone segmentation, virtual routing, and Layer 7 App-ID enforcement.

## Topology & Addressing

* **Hypervisor:** VMware Workstation (5.5 GB RAM, 2 vCPUs)
* **Firewall Interfaces (`PA-FW10`):**
  * `ethernet1/1` (`192.168.17.100/24`) — **Outside** zone (`default` VR)
  * `ethernet1/2` (`192.168.78.100/24`) — **Inside** zone (`default` VR)
  * `ethernet1/3` (`192.168.78.50/24`) — **Inside** zone (`VR-R1` VR)
* **Loopback Subnets:** `loopback.1`–`loopback.4` (`1.1.1.1/32`–`4.4.4.4/32`)
* **Linux Test Hosts:**
  * `Slax-Inside` (`192.168.78.10/24`, gateway `192.168.78.100`)
  * `Slax-Outside` (`192.168.17.50/24`, gateway `192.168.17.100`, local HTTP listener on port 80)

## Lab Index

1. **[Base Setup](Initial-working-lab.md)** — VMware network mapping, security zones, and static default routing.
2. **[RIP Routing](rip-palo-alto.md)** — Dynamic route advertisement across virtual routers using RIP.
3. **[OSPF Routing](ospf-palo-alto.md)** ([PDF Walkthrough](ospf-palo-alto.pdf)) — Area `0.0.0.0` adjacency between `default` and `VR-R1`, passive loopbacks, and default route filtering.
4. **[App-ID & Policy Control](app-id-palo-alto.md)** — Interzone security rules, dynamic Application Filters, nested Application Groups, and Application Override verification.

## Core Skills Covered

* **Layer 3 Routing:** Multi-VR isolation, OSPF neighbor states, passive interfaces, and route-table verification.
* **Layer 7 Enforcement:** Dynamic App-ID blocking (`MyFilter`), nested object groups, and port-based Application Override (`TCP/80` -> `ssh`).
* **Troubleshooting:** Resolving `interzone-default` drops, `application-default` port mismatches, and verifying live dataplane flows via CLI (`show session all`).

## Core Skills Covered

* **Layer 3 Routing:** Multi-VR isolation, OSPF neighbor states, passive interfaces, and route-table verification.
* **Layer 7 Enforcement:** Dynamic App-ID blocking (`MyFilter`), nested object groups, and port-based Application Override (`TCP/80` -> `ssh`).
* **Troubleshooting:** Resolving `interzone-default` drops, `application-default` port mismatches, and verifying live dataplane flows via CLI (`show session all`).
