# Palo Alto Networks: OSPF Dynamic Routing Lab

## Lab Objective
Configure Open Shortest Path First (OSPFv2) dynamic routing on a Palo Alto Networks next-generation firewall (`PA-FW10`) in Area `0.0.0.0`. Using a dual-Virtual Router (`default` and `VR-R1`) architecture bridged over a shared VMware Host-Only segment, this lab demonstrates establishing a `Full` OSPF neighbor adjacency, advertising passive loopback networks, and dynamically installing OSPF intra-area (`A Oi`) routes while protecting the firewall's static default route (`0.0.0.0/0`).

---

## Network Topology

```text
+-----------------------------------------------------------------------+

|                       Palo Alto Firewall (PA-FW10)                    |
|                                                                       |
|  +-----------------------------+     +-----------------------------+  |
|  |   Virtual Router: default   |     |    Virtual Router: VR-R1    |  |
|  |   Router ID: 192.168.78.100 |     |    Router ID: 4.4.4.4       |  |
|  |                             |     |                             |  |
|  |  [ethernet1/1] Outside      |     |  [loopback.1] 1.1.1.1/32    |  |
|  |   192.168.17.100/24         |     |  [loopback.2] 2.2.2.2/32    |  |
|  |        |                    |     |  [loopback.3] 3.3.3.3/32    |  |
|  |        v                    |     |  [loopback.4] 4.4.4.4/32    |  |
|  |   ISP Next-Hop              |     |                             |  |
|  |   192.168.17.2              |     |                             |  |
|  |                             |     |                             |  |
|  |  [ethernet1/2] Inside       |     |  [ethernet1/3] Inside       |  |
|  |   192.168.78.100/24         |     |   192.168.78.50/24          |  |
|  +--------------+--------------+     +--------------+--------------+  |
|                 |                                   |                 |
+-----------------|-----------------------------------|-----------------+

                  |                                   |
                  +--- VMware Host-Only (Area 0) -----+
```

---

## IP Addressing & Interface Table

| Device / Virtual Router | Interface | Security Zone | IP Address / Mask | OSPF Role / Passive |
| :--- | :--- | :--- | :--- | :--- |
| **PA-FW10 (`default`)** | `mgmt` | Management | `192.168.183.100/24` | Out-of-Band Management |
| **PA-FW10 (`default`)** | `ethernet1/1` | `Outside` | `192.168.17.100/24` | Excluded from OSPF (Static Default Route to `192.168.17.2`) |
| **PA-FW10 (`default`)** | `ethernet1/2` | `Inside` | `192.168.78.100/24` | Area `0.0.0.0` (Active / Broadcast) |
| **PA-FW10 (`VR-R1`)** | `ethernet1/3` | `Inside` | `192.168.78.50/24` | Area `0.0.0.0` (Active / Broadcast) |
| **PA-FW10 (`VR-R1`)** | `loopback.1` | `Inside` | `1.1.1.1/32` | Area `0.0.0.0` (Passive) |
| **PA-FW10 (`VR-R1`)** | `loopback.2` | `Inside` | `2.2.2.2/32` | Area `0.0.0.0` (Passive) |
| **PA-FW10 (`VR-R1`)** | `loopback.3` | `Inside` | `3.3.3.3/32` | Area `0.0.0.0` (Passive) |
| **PA-FW10 (`VR-R1`)** | `loopback.4` | `Inside` | `4.4.4.4/32` | Area `0.0.0.0` (Passive) |

---

## Configuration Steps

### 1. Security Zones & Base Interfaces
1. Created Layer 3 Security Zones **`Outside`** and **`Inside`** under **Network > Zones**.
2. Configured **`ethernet1/1`** (`Layer3`, `default` VR, `Outside` zone, `192.168.17.100/24`) and **`ethernet1/2`** (`Layer3`, `default` VR, `Inside` zone, `192.168.78.100/24`).
3. Configured a static default route **`Default-ISP`** (`0.0.0.0/0` via `ethernet1/1`, Next Hop `192.168.17.2`) inside the `default` Virtual Router.

### 2. Simulated Internal Router (`VR-R1`) & Loopbacks
1. Created a second Virtual Router named **`VR-R1`** under **Network > Virtual Routers**.
2. Configured **`ethernet1/3`** (`Layer3`, `VR-R1`, `Inside` zone, `192.168.78.50/24`) and placed both `Network Adapter 3` (`ethernet1/2`) and `Network Adapter 4` (`ethernet1/3`) on the same VMware Host-Only switch.
3. Created four loopback interfaces (`loopback.1` through `loopback.4`) assigned to **`VR-R1`** and the **`Inside`** zone with `/32` host addresses (`1.1.1.1/32` – `4.4.4.4/32`).

### 3. OSPF Configuration (`Area 0.0.0.0`)
* **`default` Virtual Router:**
  * Enabled **OSPF**, checked **Reject Default Route** (preventing OSPF from overriding the static ISP default route), and set **Router ID** to **`192.168.78.100`**.
  * Added Area **`0.0.0.0`** (`Normal`) with interface **`ethernet1/2`**.
* **`VR-R1` Virtual Router:**
  * Enabled **OSPF** and set **Router ID** to **`4.4.4.4`**.
  * Added Area **`0.0.0.0`** (`Normal`) with **`ethernet1/3`** (active) and **`loopback.1`–`loopback.4`** (checked **Passive** so networks are advertised without sending unnecessary OSPF Hello packets).

---

## Verification & Results

### 1. OSPF Neighbor State (`More Runtime Stats > OSPF > Neighbor`)
* Neighbor **`192.168.78.50`** (Router ID **`4.4.4.4`**) successfully transitioned through `Init` → `2-Way` → `ExStart` → `Exchange` → `Loading` → **`Full`** on interface `ethernet1/2`.

### 2. Routing Table Verification (`More Runtime Stats > Routing > Route Table`)
The `default` Virtual Router dynamically learned all four loopback subnets as OSPF intra-area routes (`A Oi`) while keeping the static default route (`A S`):

| Destination | Next Hop | Metric | Flags | Interface |
| :--- | :--- | :--- | :--- | :--- |
| `0.0.0.0/0` | `192.168.17.2` | `10` | `A S` | `ethernet1/1` |
| `1.1.1.1/32` | `192.168.78.50` | `20` | `A Oi` | `ethernet1/2` |
| `2.2.2.2/32` | `192.168.78.50` | `20` | `A Oi` | `ethernet1/2` |
| `3.3.3.3/32` | `192.168.78.50` | `20` | `A Oi` | `ethernet1/2` |
| `4.4.4.4/32` | `192.168.78.50` | `20` | `A Oi` | `ethernet1/2` |
| `192.168.17.0/24` | `192.168.17.100` | `0` | `A C` | `ethernet1/1` |
| `192.168.78.0/24` | `192.168.78.100` | `0` | `A C` | `ethernet1/2` |

### 3. CLI Verification Commands
```bash
show routing protocol ospf summary
show routing protocol ospf neighbor
show routing protocol ospf lsdb
show routing route type ospf
ping source 192.168.78.100 host 1.1.1.1
```

---

## Key Takeaways & Troubleshooting Notes
* **VLAN Tag Uniqueness on Subinterfaces:** PAN-OS enforces unique VLAN tags across logical subinterfaces on the same physical parent port; using separate physical/virtual interfaces (`ethernet1/2` and `ethernet1/3`) on a shared Layer 2 broadcast domain avoids tag conflicts cleanly.
* **Passive Interfaces:** Enabling **Passive** on loopback interfaces allows OSPF to advertise stub host routes (`/32`) into Area `0.0.0.0` without generating unnecessary multicast Hello traffic.
* **Default Route Protection:** Checking **Reject Default Route** ensures an internal OSPF speaker cannot inadvertently inject a competing `0.0.0.0/0` route and blackhole outbound internet traffic.
