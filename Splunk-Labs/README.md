# Splunk Enterprise SIEM Home Labs

Hands-on Security Information and Event Management (SIEM) labs demonstrating Splunk deployment, data onboarding, Universal Forwarder log collection, and ingestion troubleshooting. These guides cover both step-by-step configurations and real-world log pipeline diagnostics.

## Lab Focus & Architecture
* **Platform:** Splunk Enterprise (Indexer / Search Head) & Splunk Universal Forwarder
* **Log Sources:** Sample training datasets, Windows Event Logs, and forwarded endpoint telemetry
* **Core Workflows:** Data ingestion pipelines, forwarder-to-indexer communication, and missing log gap troubleshooting

## Included Labs
* **[Splunk SIEM Home Lab (PDF)](./splunk-siem-home-lab.pdf)** — End-to-end visual walkthrough of setting up and configuring the core Splunk SIEM home lab environment.
* **[Adding Training Data (Markdown)](./adding-training-data.md) | [(PDF)](./adding-training-data.pdf)** — Step-by-step guide to uploading, indexing, and searching sample log datasets in Splunk.
* **[Splunk Universal Forwarder Setup](./splunk-universal-forwarder.md)** — Installing and configuring the Splunk Universal Forwarder to ship remote endpoint logs to the Splunk indexer.
* **[Windows Log Ingestion](./splunk-windows-log-ingestion.md)** — Configuring Windows Event Log inputs and verifying host log visibility in Splunk search.
* **[Troubleshooting Universal Forwarder Log Ingestion Gaps (PDF)](./splunk-universal-forwarder-ingestion-log-gap.pdf)** — Root-cause analysis and remediation steps for resolving missing or delayed log ingestion from a Universal Forwarder.

## Key Skills Demonstrated
* Splunk Enterprise administration and data onboarding (`inputs.conf` / `outputs.conf`)
* Remote log collection using Splunk Universal Forwarders and Windows Event Log monitoring
* SIEM pipeline troubleshooting and log ingestion gap resolution
