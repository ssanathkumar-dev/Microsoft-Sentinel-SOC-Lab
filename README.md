# Microsoft Sentinel SOC & Detection Engineering Lab

**Author:** S. Sanath Kumar  
**GitHub:** [ssanathkumar-dev](https://github.com/ssanathkumar-dev)  
**Focus Areas:** Cloud SIEM Deployment, Log Ingestion, Azure Policy Governance, KQL Threat Hunting  

---

## Project Overview

This repository documents a hands-on **Microsoft Sentinel** lab built to practice cloud-native Security Information and Event Management (SIEM) deployment, telemetry ingestion, data governance, and KQL threat hunting aligned with **SC-200 (Microsoft Security Operations Analyst)** workflows.

### Lab Architecture & Telemetry Pipeline

```text
[Azure Activity Logs] ─────────────┐
[Microsoft Defender for Cloud] ────┼──► [Log Analytics Workspace] ──► [Microsoft Sentinel]
[Windows Security Events (Hub)] ───┘    (180-day retention)                  │
                                                                             ▼
                                                              [Advanced Hunting (KQL)]
                                                                             │
                                                                             ▼
                                                              [VM Deletion Investigation]
```

---

## Phase 1: Workspace Setup, Connectors & Governance

### 1. Log Analytics Workspace & Data Connectors
Deployed the primary Log Analytics workspace (`sk-sentinel`) in Central India, onboarded Microsoft Sentinel, and verified core data connectors.

![Log Analytics Workspace Overview](screenshots/01-workspace-overview.png)
![Microsoft Sentinel Data Connectors](screenshots/02-data-connectors.png)
![Tenant-based Microsoft Defender for Cloud Connector](screenshots/03-defender-for-cloud-connector.png)

### 2. Automated Azure Activity Ingestion via Policy
Configured the built-in Azure Policy (`Configure Azure Activity logs to stream to specified Log Analytics workspace`) with a **DeployIfNotExists** remediation task scoped to the lab resource group.

![Azure Activity Policy Definition](screenshots/04-azure-activity-policy.png)
![Assign Policy Scope](screenshots/05-assign-policy-azure-activity.png)
![Policy Remediation Task](screenshots/06-assign-policy-remediation.png)

---

## Phase 2: Workspace Redesign, Content Hub & Retention

Re-deployed a dedicated Phase 2 workspace (`sk-sentinel-phase2` inside `sentinel-phase2-rg`), installed the **Windows Security Events (`v3.0.12`)** Content Hub solution, and extended workspace data retention to **180 days**.

![Create Phase 2 Workspace](screenshots/07-phase2-create-workspace.png)
![Phase 2 Deployment Complete](screenshots/08-phase2-deployment-complete.png)
![Content Hub Windows Security Events](screenshots/09-content-hub-windows-events.png)
![Data Retention 180 Days](screenshots/10-data-retention-180-days.png)

---

## KQL Threat Hunting (Microsoft Defender Portal)

All hunting queries are stored in [`detections/kql-hunting-queries.kql`](detections/kql-hunting-queries.kql).

### 1. Log Verification & Baseline Summarization
Confirmed live ingestion into the `AzureActivity` table and summarized event totals and failure counts by caller and operation over a 24-hour window.

![Raw Azure Activity Logs](screenshots/11-kql-raw-azure-activity.png)
![Events and Failures by Caller](screenshots/12-kql-events-by-caller.png)

### 2. Activity Visualization (Timechart & Caller Distribution)
Visualized hourly activity spikes and top caller distribution to establish a baseline for anomalous control-plane behavior.

![Activity Volume Timechart](screenshots/13-kql-activity-timechart.png)
![Top Callers Pie Chart](screenshots/14-kql-activity-piechart.png)

### 3. Control-Plane Hunt: Virtual Machine Deletion
Deleted a lab virtual machine to simulate a destructive cloud action, then hunted for `MICROSOFT.COMPUTE/VIRTUALMACHINES/DELETE` to capture the caller identity, source IP, timestamp, status, and target resource group.

![VM Deletion KQL Hunt](screenshots/15-kql-vm-delete-expanded.png)
![VM Cleanup Verification](screenshots/16-vm-cleanup.png)

---

## Credentials & Cost Hygiene

- Completed **Microsoft Applied Skills: Get started with cloud security and monitoring tasks** (`06/12/2026`).
- Deleted all resource groups and lab resources upon completion to prevent ongoing Azure charges.

![Microsoft Applied Skills Credential](screenshots/17-microsoft-applied-skills.png)

---

## Next Phase Roadmap
- [ ] Re-provision lab environment under a fresh Azure subscription
- [ ] Configure live Windows Security Event collection via AMA / DCR
- [ ] Trigger scheduled Analytics Rules and document incident triage & entity mapping
- [ ] Build Logic Apps automation playbooks for automated incident response
