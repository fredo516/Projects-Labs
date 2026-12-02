# 🛡️ Splunk SIEM Home Lab: Windows Log Ingestion & Brute-Force Alert Triage

## Overview
This lab documents configuring Splunk Enterprise to ingest Windows Security event logs, writing custom Search Processing Language (SPL) queries with false-positive filtering, and building a cron-scheduled alert to detect authentication anomalies.

---

## 🔧 Key Concepts Practiced
- Configured Splunk Enterprise receiving ports (`TCP 9997`) and created a dedicated `wineventlog` index
- Enabled local Windows Security event log collection via the Add Data workflow
- Queried over 32,000 ingested Windows Security events (`EventCode=4625`, `4624`, `5379`) using SPL
- Reduced false positives by excluding machine/computer accounts (`NOT Account_Name="*$"`) and applying count thresholds (`| where count >= 5`)
- Built and verified a high-severity alert running on a 5-minute cron schedule (`*/5 * * * *`)

---

## 🛠 Tools Used
- Splunk Enterprise (Web UI, Search & Reporting, Scheduled Alerts)
- Windows Security Event Logs (`EventCode=4625`, `4624`, `5379`)
- Search Processing Language (`stats`, `where`, `sort`, wildcard filtering)
- Cron scheduling (`*/5 * * * *`)

---

## 🔐 Real-World Applications
- Centralizing endpoint security logs into a SIEM for visibility and auditability
- Tuning alert thresholds and filtering benign system noise to prevent analyst alert fatigue
- Automating continuous detection of brute-force login attempts and credential anomalies

---

## ✅ Completed By:
**Alfredo San Miguel**  
Documented from Splunk Enterprise SIEM home lab work
