# Automated Cloud SOAR Lab on Azure (Wazuh + Shuffle + TheHive)

## Project Overview

This repository documents an end-to-end, **human-in-the-loop Security Orchestration, Automation, and Response (SOAR)** lab built on **Microsoft Azure**. The lab simulates a modern Security Operations Center (SOC) pipeline: detecting credential-dumping activity (**Mimikatz / MITRE ATT&CK T1003**) on a Windows 11 endpoint, automatically enriching indicators of compromise (IOCs) via **VirusTotal**, creating an incident alert in **TheHive**, notifying a SOC analyst for approval, and executing automated endpoint containment via **Wazuh Active Response**.

>for step-by-step build guide. See [`INSTRUCTIONS.md`](./INSTRUCTIONS.md).

## Architecture & Workflow

All four virtual machines are deployed inside an isolated Azure Virtual Network (`vnet-soar-lab`) protected by a single Network Security Group (`nsg-soar-lab`) restricting management access to the analyst's IP.

![architecture-diagram](./screenshots/architecture-diagram.png)

### 8-Step SOAR Pipeline

| Step | Component | Action | 
| ----- | ----- | ----- | 
| **1. Telemetry** | **Windows 11 (`vm-win11`)** | Sysmon (Olaf Hartong's modular config) captures Process Creation (Event ID 1) with SHA256 hashes and forwards logs via the Wazuh Agent. | 
| **2. Detection** | **Wazuh Manager (`vm-wazuh`)** | Custom Wazuh rule (`100010`) detects Mimikatz via `OriginalFileName` (evasion-resistant even if the binary is renamed) and tags **MITRE T1003**. | 
| **3. Ingestion** | **Wazuh → Shuffle** | Wazuh Manager forwards the JSON alert to self-hosted Shuffle via a webhook integration. | 
| **4. Enrichment** | **Shuffle → VirusTotal** | Shuffle extracts the SHA256 hash using Regex and queries the VirusTotal API for threat intelligence. | 
| **5. Case Mgmt** | **Shuffle → TheHive** | Shuffle creates a High-Severity alert in TheHive containing the host details, file hash, and VirusTotal detection ratio. | 
| **6. Notification** | **Shuffle → SOC Analyst** | Shuffle's `User Input` node pauses the workflow and emails the SOC Analyst with enrichment data and an approval link. | 
| **7. Decision** | **SOC Analyst** | The analyst reviews the alert in TheHive/Email and clicks **Approve** to authorize containment. | 
| **8. Containment** | **Shuffle → Wazuh API → Win11** | Shuffle authenticates to the Wazuh API (`:55000`) and triggers a custom Active Response script (`quarantine-threat.cmd`) that kills and quarantines the binary on `vm-win11`. | 

## Tech Stack & Infrastructure

* **Cloud Provider:** Microsoft Azure (Resource Group, VNet, Subnet, NSG, Standard SSD VMs)

* **SIEM / XDR:** Wazuh 4.14 (Manager, Indexer, Dashboard) on Ubuntu 24.04 LTS

* **SOAR:** Self-Hosted Shuffle (Docker Compose) on Ubuntu 24.04 LTS

* **Case Management:** TheHive (Docker Compose) on Ubuntu 24.04 LTS

* **Endpoint:** Windows 11 Pro with Sysmon & Wazuh Agent

* **Threat Intelligence:** VirusTotal v3 API

## Implementation Highlights

### 1. Azure Cloud Infrastructure

All lab components were provisioned manually in the Azure Portal inside `rg-soar-lab`, communicating over private VNet IPs (`10.0.0.0/24`).

![Azure Resources](./screenshots/01-azure-resources.png) 

### 2. Endpoint Telemetry & Active Agent

Sysmon was configured to log SHA256 hashes for all process creations, and the Wazuh Agent on `vm-win11` was configured to forward the `Microsoft-Windows-Sysmon/Operational` event channel.

![Wazuh Agent Active](./screenshots/02-wazuh-agent-active.png)

### 3. Evasion-Resistant Detection Rule (MITRE T1003)

Rather than relying solely on filename matching, a custom Wazuh rule (`local_rules.xml`) inspects the PE metadata field `OriginalFileName`:

```
<group name="sysmon,mimikatz,">
  <rule id="100010" level="15">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.originalFileName" type="pcre2">(?i)mimikatz\.exe</field>
    <description>Custom Alert: Mimikatz Execution Detected on $(win.system.computer)!</description>
    <mitre>
      <id>T1003</id>
    </mitre>
  </rule>
</group>
```

### 4. Shuffle SOAR Playbook

The Shuffle workflow automates hash extraction, VirusTotal enrichment, TheHive alert creation, analyst approval, and Wazuh API Active Response execution.

![Shuffle SOAR Workflow](./screenshots/03-shuffle-workflow.png)

## Attack Simulation & Proof of Execution

To validate the entire pipeline, Mimikatz (`mimikatz.exe "version" "exit"`) was executed on the isolated `vm-win11` endpoint.

### Step 1: Wazuh Detection

Wazuh immediately fired **Rule `100010`** (Level 15) mapped to **MITRE ATT&CK T1003**.

![Wazuh Mimikatz Alert](./screenshots/04-wazuh-mimikatz-alert.png)

### Step 2: Automated VirusTotal Enrichment

Shuffle extracted the SHA256 hash from the Sysmon payload and queried VirusTotal, confirming the binary as malicious.

![Shuffle VirusTotal Enrichment](./screenshots/05-shuffle-virustotal-enrichment.png)

### Step 3: TheHive Case Management

An enriched, high-severity alert was automatically generated in TheHive for SOC triage.

![TheHive Alert](./screenshots/06-thehive-alert.png)

### Step 4: Human-in-the-Loop Analyst Approval

Shuffle emailed the SOC Analyst with the threat summary and paused execution until the analyst approved the containment action.

![Analyst Approval Email](./screenshots/07-analyst-approval-email.png)

### Step 5: Automated Endpoint Quarantine

Upon approval, Shuffle called the Wazuh Manager API, which executed `quarantine-threat.cmd` on `vm-win11`—terminating the process, moving the binary into `C:\Quarantine\mimikatz.exe.quarantined`, and writing a timestamped entry to `C:\Quarantine\response.log`.

![Windows 11 Quarantine Proof](./screenshots/08-win11-quarantine-proof.png)

## Key Takeaways & Lessons Learned

* **Detection Engineering:** Matching on Sysmon's `OriginalFileName` catches renamed binaries that bypass naive filename-based rules.

* **Cloud Networking:** Using a single subnet-level NSG with private VNet communication keeps inter-service traffic (Wazuh API, Shuffle webhooks, TheHive API) off the public internet.

* **Human-in-the-Loop SOAR:** Combining automated enrichment with analyst approval prevents false positives from disrupting production endpoints while keeping Mean Time to Respond (MTTR) under a minute.

## Repository Structure

```
.
├── README.md                                  # Project documentation & portfolio writeup
├── instructions.md                            # Complete step-by-step Azure deployment guide
└── screenshots/
    ├── architecture-diagram.png
    ├── 01-azure-resources.png
    ├── 02-wazuh-agent-active.png
    ├── 03-shuffle-workflow.png
    ├── 04-wazuh-mimikatz-alert.png
    ├── 05-shuffle-virustotal-enrichment.png
    ├── 06-thehive-alert.png
    ├── 07-analyst-approval-email.png
    └── 08-win11-quarantine-proof.png
```

## Disclaimer

All attack simulations (Mimikatz) were performed strictly inside an isolated, personal Azure lab environment for educational and defensive engineering purposes.