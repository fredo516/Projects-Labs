# Palo Alto Networks - Dynamic Routing (RIPv2) & Route Redistribution Lab

## Objective
Configure **RIPv2** on the Palo Alto Networks Virtual Firewall (`PA-VM`) to dynamically learn internal loopback subnets (`1.1.1.0/24` – `4.4.4.0/24`) from an internal router (`R1`) and redistribute connected/static routes (`0.0.0.0/0` default route) back to `R1`.

---

## Network Topology

```text
+-----------------------------------+

| Simulated Loopbacks (on R1)       |
| 1.1.1.1/24, 2.2.2.2/24            |
| 3.3.3.3/24, 4.4.4.4/24            |
+-----------------------------------+
                 |
            [ Router R1 ]
            192.168.78.50/24
                 |
                 |  (RIPv2 Updates - UDP 520)
                 v
           [ ethernet1/2 ]  (Inside Zone - 192.168.78.100/24)
        +-------------------+

        |  PA-VM Firewall   |---- [ MGMT ] (192.168.183.100/24)
        +-------------------+
           [ ethernet1/1 ]  (Outside Zone - 192.168.17.100/24)
                 |
                 v
           [ ISP Gateway ]  (192.168.17.2/24)
```

---

## IP Addressing Table

| Device / Interface | Zone / Role | IP Address | Subnet Mask | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **PA-VM `MGMT`** | Management | `192.168.183.100` | `/24` | WebUI & SSH Administration |
| **PA-VM `ethernet1/1`** | `Outside` | `192.168.17.100` | `/24` | WAN / ISP Facing Interface |
| **PA-VM `ethernet1/2`** | `Inside` | `192.168.78.100` | `/24` | LAN / RIPv2 Peer Interface |
| **Router R1 (`eth0`)** | Inside Peer | `192.168.78.50` | `/24` | RIPv2 Neighbor |
| **Router R1 (`lo1`–`lo4`)**| Loopbacks | `1.1.1.1` – `4.4.4.4` | `/24` | Simulated Internal Networks |

---

## Configuration Steps

### 1. Internal Router (`R1`) Setup
* Configured loopback interfaces (`1.1.1.1/24`, `2.2.2.2/24`, `3.3.3.3/24`, `4.4.4.4/24`) on `R1` (`192.168.78.50`).
* Advertised all four subnets via **RIPv2** multicast (`224.0.0.9`, UDP port `520`).

### 2. Enable RIPv2 on PA-VM
1. Navigated to **Network > Virtual Routers > `default` > RIP**.
2. Checked **Enable** and **Reject Default Route** (to preserve the static default route toward `192.168.17.2`).
3. Under **Interfaces**, added **`ethernet1/2`** (`Mode: normal`) and enabled RIP.

### 3. Configure Route Redistribution & Export Rules
1. Navigated to **Network > Virtual Routers > `default` > Redistribution Profile** (IPv4) and created **`Redist-RIP`** (`Priority: 1`, Action: `Redist`, Source Types: `connect` and `static`).
2. Under **RIP > Export Rules**, enabled **Allow Redistribute Default Route** and attached the **`Redist-RIP`** profile.
3. Committed the configuration.

---

## Verification & Testing

### WebUI Runtime Verification
* **Network > Virtual Routers > More Runtime Stats > Routing > Route Table:** Confirmed `1.1.1.0/24`, `2.2.2.0/24`, `3.3.3.0/24`, and `4.4.4.0/24` installed with flags **`A R`** (Active, RIP), metric `2`, next-hop `192.168.78.50` via `ethernet1/2`.
* **RIP > Peer Tab:** Confirmed active RIPv2 peer `192.168.78.50` with `0` invalid packets.

### CLI Verification (`PA-VM`)
```bash
show routing protocol rip peer
show routing protocol rip database
ping source 192.168.78.100 host 1.1.1.1
```
* **Result:** 100% ICMP echo reply success from all learned RIP loopback subnets.
