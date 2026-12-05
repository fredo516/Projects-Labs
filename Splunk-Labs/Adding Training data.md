# Splunk Enterprise SIEM & SOC Home Lab

A hands-on security operations and SIEM engineering lab built using **Splunk Enterprise** and **Splunk Universal Forwarder**. This repository documents end-to-end log ingestion pipelines, index-time metadata normalization, ingestion gap auditing, and automated SOC alert triage with false-positive reduction.

---

## 🎯 Lab Objectives & Skills Demonstrated
* **SIEM Architecture & Ingestion:** Configured receiving ports (`TCP 9997`), deployed Splunk Universal Forwarders, and configured both CLI file monitors and manual file uploads.
* **Data Normalization & Metadata:** Enforced consistent index-time metadata (`index`, `sourcetype`, `host`, `source`) across multi-server web, Linux security, Windows event, and firewall telemetry.
* **Log Pipeline Auditing & Gap Detection:** Built SPL queries using `timechart` and `metadata` to verify continuous ingestion, detect flatlines, and monitor host heartbeats.
* **SOC Alert Engineering & Tuning:** Created cron-scheduled authentication alerts with false-positive filtering to detect brute-force and credential access anomalies.

---

## 📂 Lab Walkthroughs

### Lab 1: Universal Forwarder Deployment & Ingestion Gap Auditing
**Goal:** Deploy a Splunk Universal Forwarder to ship custom firewall logs and audit SIEM ingestion health to eliminate blind spots.
* **Receiving & Forwarding Setup:** Enabled receiving on `TCP 9997` on the Splunk Indexer and configured Splunk Universal Forwarder (`v10.6.1.1`) to forward telemetry.
* **CLI File Monitoring:** Configured a custom firewall log monitor via CLI (`splunk.exe add monitor C:\test_fw.log -index wineventlog`) and verified ingestion of `ACTION=DENY` events.
* **Ingestion Health & Heartbeat Checks:**
  * Audited hourly event volume across 16,135+ events to verify continuous flow without flatlines:
    ```spl
    index=wineventlog | timechart span=1h count by sourcetype
    ```
  * Verified active host reporting and exact first-seen / last-seen timestamps across 49,861+ events:
    ```spl
    | metadata type=hosts index=wineventlog 
    | convert ctime(lastTime) as Last_Log_Received, ctime(firstTime) as First_Log_Received 
    | table host, totalCount, First_Log_Received, Last_Log_Received
    ```
* 📄 **[View Full Lab Report (PDF)](./labs/Splunk_Universal_Forwarder_and_Log_Gap_Lab.pdf)**

---

### Lab 2: Windows Security Event Ingestion & Brute-Force Alert Triage
**Goal:** Collect Windows Security logs and engineer a low-noise, scheduled SOC alert for credential anomalies.
* **Log Collection:** Configured local Windows Security event log ingestion into a dedicated `wineventlog` index.
* **SPL Aggregation & False-Positive Tuning:** Analyzed 32,370+ authentication events (`EventCode` `4625`, `4624`, `5379`), filtered out noisy computer accounts (`NOT Account_Name="*$"`), and isolated anomalous activity (`count >= 5`):
  ```spl
  index=wineventlog (EventCode=4625 OR EventCode=4624 OR EventCode=5379) NOT Account_Name="*\$"
  | stats count by EventCode, Account_Name
  | where count >= 5
  | sort -count
  ```
* **Automated Cron Alerting:** Configured a High-severity scheduled alert running every 5 minutes (`*/5 * * * *`) over a rolling 15-minute window to surface detections in the Triggered Alerts console.
* 📄 **[View Full Lab Report (PDF)](./labs/Splunk_Windows_Log_Ingestion_and_Alert_Triage.pdf)**

---

### Lab 3: Multi-Host Web & Linux Security Log Normalization
**Goal:** Ingest multi-server web and Linux authentication logs while enforcing proper index-time parsing and metadata assignment.
* **Web Access Log Parsing (`index=web`):** Ingested web access logs (`access.log`) across three hosts (`webserv1`, `webserv2`, `webserv3`), overriding auto-detection (`access_combined_wcookie`) to `access_combined` and validating event breaks and timestamps.
* **Linux Security Log Parsing (`index=security`):** Ingested Linux authentication logs (`secure.log`) from `webserv3`, overriding the `default` sourcetype to `linux_secure` to ensure proper field extraction for SSH and privilege escalation events.
* **Metadata Routing & Verification:** Assigned static `host` values per server and routed traffic into dedicated `web` and `security` indexes, verifying ingestion across 53,160+ web events (`index=web sourcetype=access_combined`) and security events (`index=security sourcetype=linux_secure`).

---

## 🛠️ Environment & Tools
* **SIEM:** Splunk Enterprise
* **Log Forwarder:** Splunk Universal Forwarder (`v10.6.1.1`)
* **Telemetry Sources:** Windows Security Event Logs, Apache Web Access Logs (`access_combined`), Linux Authentication Logs (`linux_secure`), Custom Firewall Telemetry
* **Query Language:** Splunk Search Processing Language (SPL)

---

## 🚀 Future Roadmap
* [ ] Ingest **Palo Alto Networks** firewall traffic and threat logs (`pan:traffic`, `pan:threat`) via syslog/forwarder.
* [ ] Build a **SOC Triage Dashboard** visualizing failed logins, firewall denies, and host ingestion health.
* [ ] Integrate **Python** scripts via Splunk REST API to automate alert enrichment and indicator lookups.
