# 🛡️ Splunk SIEM Home Lab: Universal Forwarder Ingestion & Log Gap Verification

## Overview
This lab documents deploying the Splunk Universal Forwarder (`v10.6.1.1`) to ship custom firewall log files over TCP port `9997` and executing Search Processing Language (SPL) gap-verification and host-heartbeat checks to ensure continuous SIEM visibility.

---

## 🔧 Lab Steps & Key Concepts Practiced
- **Hourly Ingestion Volume & Gap Verification (`timechart`):** Ran `index=wineventlog | timechart span=1h count by sourcetype` across 16,135 Windows Security events over a 24-hour window and inspected the column chart visualization to verify continuous ingestion with zero flatlines or blind spots.
- **Host Heartbeat & Timestamp Auditing (`metadata`):** Executed `| metadata type=hosts index=wineventlog | convert ctime(lastTime) as Last_Log_Received, ctime(firstTime) as First_Log_Received | table host, totalCount, First_Log_Received, Last_Log_Received` across 49,861 total events to validate active host reporting and exact first-seen/last-seen timestamps.
- **Universal Forwarder Deployment:** Installed Splunk Universal Forwarder (`v10.6.1.1`) and configured the Receiving Indexer to forward data to `127.0.0.1` on TCP port `9997`.
- **CLI File Monitor Configuration:** Generated a custom test firewall log (`C:\test_fw.log`) and added a live file monitor via the Splunk CLI (`splunk.exe add monitor C:\test_fw.log -index wineventlog`).
- **End-to-End Ingestion Verification:** Queried `index=wineventlog source="C:\\test_fw.log"` in Splunk Search & Reporting and confirmed the test event (`Firewall_Test_Log SRC=10.0.0.5 DST=192.168.1.10 ACTION=DENY`) was received over port `9997` and indexed cleanly.

---

## 🛠 Tools & SPL Commands Used
- **Platforms:** Splunk Enterprise Web UI, Splunk Universal Forwarder (`v10.6.1.1`), Windows Command Prompt (Admin)
- **CLI:** `splunk.exe add monitor`
- **SPL Commands:** `timechart`, `metadata`, `convert ctime`, `table`

---

## 🔐 Real-World Applications
- Detecting silent forwarder drops or logging outages before security alerts go blind
- Auditing endpoint heartbeat timestamps (`First_Log_Received` / `Last_Log_Received`) to validate SIEM health
- Configuring lightweight forwarders to ship custom firewall or application logs to a central indexer

---

## ✅ Completed By:
**Alfredo San Miguel**  
Documented from Splunk Enterprise & Universal Forwarder home lab work *(full captioned screenshots available in the accompanying PDF/Word lab report in this repository)*
