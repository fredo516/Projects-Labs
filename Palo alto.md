# Palo Alto Networks NGFW — Initial Working Lab

A hands-on Next-Generation Firewall (NGFW) lab built on **Palo Alto PA-VM** in VMware, establishing end-to-end Layer 3 routing, Security Zones, Dynamic IP and Port (DIPP) Source NAT, and Security Policies between isolated internal and external Linux endpoints.

---

## Topology & Addressing

```text
+------------------+          +-------------------------------+          +-------------------+

|   Slax Inside    |          |          PA-VM (NGFW)         |          |   Slax Outside    |
|  192.168.78.50   +----------> ethernet1/2       ethernet1/1 +---------->   192.168.17.2    |
|  GW: .78.100     |  Inside  | .78.100/24         .17.100/24 | Outside  |  (Simulated ISP)  |
+------------------+   Zone   +-------------------------------+   Zone   +-------------------+
```

| Device | Interface | Security Zone | IP Address / Mask | Default Gateway | Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PA-VM** | `ethernet1/1` | `Outside` | `192.168.17.100/24` | `192.168.17.2` | WAN / Untrusted Interface |
| **PA-VM** | `ethernet1/2` | `Inside` | `192.168.78.100/24` | — | LAN / Trusted Gateway |
| **Slax Inside** | `ens33` | `Inside` | `192.168.78.50/24` | `192.168.78.100` | Internal Client Host |
| **Slax Outside** | `ens33` | `Outside` | `192.168.17.2/24` | — | External Next-Hop / ISP Host |

---

## Lab Objectives Completed

1. **Security Zones (`Network > Zones`)**
   * Created Layer 3 zones: `Inside` and `Outside`.
2. **Layer 3 Interface Configuration (`Network > Interfaces`)**
   * Configured `ethernet1/1` (`192.168.17.100/24`) in the `Outside` zone and `default` Virtual Router.
   * Configured `ethernet1/2` (`192.168.78.100/24`) in the `Inside` zone and `default` Virtual Router.
3. **Static Default Routing (`Network > Virtual Routers > default`)**
   * Configured static route `Default-Outside` (`0.0.0.0/0`) via `ethernet1/1` with Next Hop `192.168.17.2` (Administrative Distance: `10`, Metric: `10`).
4. **Source NAT / PAT (`Policies > NAT`)**
   * Created `Inside-To-Outside` rule translating `Inside` traffic destined for `Outside` (`ethernet1/1`) using **Dynamic IP and Port (DIPP)** bound to `ethernet1/1`'s interface IP (`192.168.17.100`).
5. **Security Policy Enforcement (`Policies > Security`)**
   * Created `Inside to Outside` interzone policy permitting traffic from `Inside` to `Outside`.
6. **Endpoint Configuration & Traffic Verification (`Monitor > Session Browser`)**
   * Configured static IP networking on Slax Linux VMs and verified live `ping` (ICMP) and `dns` (UDP/53) sessions traversing `ethernet1/2` → `ethernet1/1` with active Source NAT translation.

---

## Endpoint Configuration Commands (Slax Linux)

### Slax Inside (`192.168.78.50/24`)
```bash
killall dhcpcd dhclient 2>/dev/null
ip addr flush dev ens33
ip addr add 192.168.78.50/24 dev ens33
ip link set ens33 up
ip route add default via 192.168.78.100
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

### Slax Outside (`192.168.17.2/24`)
```bash
killall dhcpcd dhclient 2>/dev/null
ip addr flush dev ens33
ip addr add 192.168.17.2/24 dev ens33
ip link set ens33 up
```

---

## Verification & Key Takeaways

* **Session Browser Inspection:** Confirmed active sessions from `192.168.78.50` (`Inside`) to `192.168.17.2` and `8.8.8.8` (`Outside`), validating App-ID classification (`ping`, `dns`), ingress/egress interface mapping (`ethernet1/2` → `ethernet1/1`), and policy rule hits (`Inside to Outside`).
* **Architectural Insight:** Interzone traffic is denied by default in PAN-OS; end-to-end connectivity requires coordinated configuration across **Zones**, **Interfaces**, **Virtual Routers**, **NAT Policies**, and **Security Policies** followed by a **Commit** to promote Candidate Configuration to Running Configuration.
