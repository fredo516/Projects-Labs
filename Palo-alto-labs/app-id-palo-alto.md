# Palo Alto Networks App-ID, Application Filters & Application Override Lab

## Objective
Build Layer 7 traffic inspection and enforcement policies on **PA-FW10** directly on top of the existing multi-Virtual Router OSPF topology (`default` and `VR-R1`). This lab demonstrates how PAN-OS identifies applications beyond port/protocol numbers, dynamically blocks traffic using **Application Filters**, organizes objects via **Application Groups**, and overrides Layer 7 detection using **Application Override** policies.

---

## Lab Topology & IP Addressing

Traffic flows from an internal Slax Linux client (`Inside` zone) through **PA-FW10** to an external Slax Linux web server (`Outside` zone), while preserving the existing Layer 3 OSPF peering across `default` and `VR-R1`.

```text
+-------------------+          +-------------------------------+          +--------------------+

|   Slax-Inside     |          |            PA-FW10            |          |    Slax-Outside    |
|  192.168.78.10/24 |--------->| eth1/2 (Inside)  .78.100/24   |--------->|  192.168.17.50/24  |
|  GW: .78.100      |          | eth1/1 (Outside) .17.100/24   |          |  HTTP Server (:80) |
+-------------------+          | VR: default <-> VR-R1 (OSPF)  |          +--------------------+
                               +-------------------------------+
```

| Device / Host | Interface | IP Address / Mask | Security Zone | Role |
|---|---|---|---|---|
| **Slax-Inside** | `ens33` | `192.168.78.10/24` | `Inside` | Internal test client (`curl` / `nc`) |
| **PA-FW10** | `ethernet1/2` | `192.168.78.100/24` | `Inside` | Internal gateway (`default` VR) |
| **PA-FW10** | `ethernet1/1` | `192.168.17.100/24` | `Outside` | External gateway (`default` VR) |
| **Slax-Outside** | `ens33` | `192.168.17.50/24` | `Outside` | Local HTTP listener (`busybox httpd`) |

---

## Step 1: Test Environment & Baseline Security Policy

1. **Configure Test Endpoints:**
   * **Slax-Inside:** Assigned static IP `192.168.78.10/24` with default gateway `192.168.78.100`.
   * **Slax-Outside:** Assigned static IP `192.168.17.50/24` with default gateway `192.168.17.100` and started a persistent HTTP listener on TCP port 80:
     ```bash
     echo "Hello from Outside-Slax" > /tmp/index.html
     busybox httpd -f -p 80 -h /tmp
     ```
2. **Baseline Security Policy (`Policies > Security`):**
   * Created **`Inside-to-Outside`** (`Inside` -> `Outside`, Application: `any`, Service: `application-default`, Action: `Allow`) above `interzone-default` and committed.
   * Verified end-to-end Layer 3 and Layer 7 HTTP reachability from `Slax-Inside`:
     ```bash
     curl http://192.168.17.50
     # Output: Hello from Outside-Slax
     ```

---

## Step 2: Dynamic Application Filter Enforcement (`MyFilter`)

1. **Create Application Filter (`Objects > Application Filters`):**
   * **Name:** `MyFilter`
   * **Criteria:** Category = `general-internet`, Subcategory = `internet-utility`, Technology = `browser-based` (dynamically matches `web-browsing`).
2. **Create Blocking Security Policy (`Policies > Security`):**
   * Added **`Block-Web-Filter`** at Rule #1 (above `Inside-to-Outside`):
     * **Source Zone:** `Inside` | **Destination Zone:** `Outside`
     * **Application:** `MyFilter`
     * **Action:** `Deny`
   * Committed changes.
3. **Verification:**
   * Re-ran `curl` from `Slax-Inside`. PAN-OS allowed the initial TCP 3-way handshake, inspected the HTTP `GET` payload at Layer 7, identified it as `web-browsing` (matching `MyFilter`), and terminated the session with a TCP reset:
     ```bash
     curl --max-time 5 http://192.168.17.50
     # Output: curl: (56) Recv failure: Connection reset by peer
     ```

---

## Step 3: Nested Application Groups (`Objects > Application Groups`)

Organized individual applications and dynamic filters into nested object groups to simplify policy management:
* **`Web-Basic`:** `web-browsing`, `ssl`, `dns`
* **`Social_Network`:** `facebook-base`, `linkedin-base`, `twitter-base`
* **`Combine-Group`:** Nested `Web-Basic`, `Social_Network`, and the dynamic `MyFilter` object.

---

## Step 4: Application Override Policy (`TEST-MSN`)

1. **Prepare Security Policy:**
   * Disabled `Block-Web-Filter`.
   * Updated **`Inside-to-Outside`** **Service** from `application-default` to **`any`** so overridden applications running on non-standard ports (TCP/80) are not dropped by port mismatch.
2. **Create Application Override Rule (`Policies > Application Override`):**
   * **Name:** `TEST-MSN`
   * **Source Zone:** `Inside` | **Destination Zone:** `Outside`
   * **Protocol:** `TCP` | **Port:** `80`
   * **Application:** `ssh`
   * Committed changes.
3. **CLI Dataplane Verification:**
   * Generated traffic on TCP/80 from `Slax-Inside` (`nc 192.168.17.50 80` / `curl http://192.168.17.50`) and verified via PAN-OS CLI that Layer 7 App-ID inspection was bypassed and the HTTP flow was classified as `ssh`:
     ```text
     admin@PA-VM> show session all filter application ssh

     ID    Application   State   Type Flag  Src[Sport]/Zone/Proto (translated IP[Port])
                                            Dst[Dport]/Zone (translated IP[Port])
     --------------------------------------------------------------------------------
     310   ssh           ACTIVE  FLOW       192.168.78.10[57742]/Inside/6 (192.168.78.10[57742])
                                            192.168.17.50[80]/Outside (192.168.17.50[80])
     ```

---

## Key Takeaways & Lab Environment Notes

* **How App-ID Inspects TCP Sessions:** App-ID permits the initial TCP 3-way handshake before inspecting the Layer 7 payload (`HTTP GET`). Once identified, matching a `Deny` rule triggers an immediate TCP reset (`Connection reset by peer`).
* **Port Enforcement (`application-default` vs. `any`):** When using Application Override to map traffic onto a non-standard port (e.g., `ssh` on `TCP/80`), the corresponding Security Policy must use `Service: any` rather than `application-default` (which restricts `ssh` to `TCP/22`).
* **Unlicensed PA-VM Lab Behavior:** On an unlicensed evaluation VM without an active Threat Prevention/Apps & Threats content package, creating custom regex objects under `Objects > Applications` throws `TDB_UPDATE_BLOCK` during commit, and local management-plane log indexing (`Monitor > Logs > Traffic`) is disabled. Verifying live dataplane sessions directly via CLI (`show session all filter application ...`) and **Policy Hit Counts** provides reliable real-time validation.
