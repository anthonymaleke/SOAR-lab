# Azure SOAR Lab: Wazuh, Shuffle, TheHive & Windows 11 (End-to-End)

This guide walks you through building a complete, human-in-the-loop **Security Orchestration, Automation, and Response (SOAR)** lab in **Microsoft Azure** using the **Azure Portal** (manual configuration), mapped directly to the 8-step SOAR workflow:

1. **Windows 11 Client** (Wazuh Agent + Sysmon) sends endpoint telemetry.
2. **Wazuh Manager (v4.14)** receives Sysmon events and fires a **custom Mimikatz detection rule**.
3. **Wazuh Manager** forwards the high-severity alert to **Self-Hosted Shuffle** via webhook.
4. **Shuffle** extracts the SHA256 file hash and enriches the IOC using **VirusTotal**.
5. **Shuffle** creates an enriched alert in **TheHive** for case management.
6. **Shuffle** emails the **SOC Analyst** with enrichment details and an approval link.
7. **SOC Analyst** reviews the alert in TheHive/Email and approves the response action.
8. **Shuffle** triggers **Wazuh Active Response** via the Wazuh API to automatically **quarantine the threat** on the **Windows 11 Client**.

---

## 1. Lab Architecture & Prerequisites

### Architecture Overview
All four VMs reside in the same **Azure Virtual Network (VNet)** so they communicate over private IPs, while management access (SSH, RDP, Web UIs) is restricted to your public IP via a single **Network Security Group (NSG)**.

| VM Name | Role | OS | Recommended Azure Size | Key Ports |
| :--- | :--- | :--- | :--- | :--- |
| `vm-wazuh` | Wazuh Manager, Indexer, Dashboard | Ubuntu Server 24.04 LTS | `Standard_B4ms` (4 vCPU, 16 GB RAM) | `443` (UI), `1514`/`1515` (Agents), `55000` (API) |
| `vm-thehive` | TheHive (Docker Compose) | Ubuntu Server 24.04 LTS | `Standard_B2ms` (2 vCPU, 8 GB RAM) | `80`/`443` (Nginx), `9000` (Direct) |
| `vm-shuffle` | Self-Hosted Shuffle (Docker Compose) | Ubuntu Server 24.04 LTS | `Standard_B2ms` (2 vCPU, 8 GB RAM) | `3001` (HTTP UI), `3443` (HTTPS UI) |
| `vm-win11` | Monitored Endpoint (Wazuh Agent + Sysmon) | Windows 11 Pro (23H2/24H2) | `Standard_B2ms` (2 vCPU, 8 GB RAM) | `3389` (RDP from your IP) |

> **Cost Tip:** Enable **Auto-shutdown** under the **Management** tab on every VM (e.g., 19:00 daily) and deallocate VMs when not actively using the lab.

### Prerequisites
* An active **Microsoft Azure** subscription ([portal.azure.com](https://portal.azure.com)).
* Your current public IP address (check via `https://ifconfig.me`).
* A free **VirusTotal** account and API key ([virustotal.com](https://www.virustotal.com)).
* A **Gmail** account with an **App Password** (or an SMTP server) for Shuffle email notifications.

---

## 2. Provision Azure Infrastructure (Azure Portal)

### Step 2.1: Create a Resource Group
1. Sign in to the **Azure Portal** (`https://portal.azure.com`).
2. Search for **Resource groups** → **+ Create**.
   * **Resource group:** `rg-soar-lab`
   * **Region:** Choose a region close to you (e.g., `South Africa North` or `East US`).
3. Click **Review + create** → **Create**.

### Step 2.2: Create a Virtual Network (VNet)
1. Search for **Virtual networks** → **+ Create**.
   * **Resource group:** `rg-soar-lab`
   * **Virtual network name:** `vnet-soar-lab`
   * **Region:** Same region as your Resource Group.
2. Under **IP addresses**, keep the default address space (`10.0.0.0/16`) and default subnet (`default` – `10.0.0.0/24`).
3. Click **Review + create** → **Create**.

### Step 2.3: Create a Network Security Group (NSG)
1. Search for **Network security groups** → **+ Create**.
   * **Resource group:** `rg-soar-lab`
   * **Name:** `nsg-soar-lab`
   * **Region:** Same region as your Resource Group.
2. Click **Review + create** → **Create**, then click **Go to resource**.
3. Go to **Settings** → **Inbound security rules** → **+ Add**:
   * **Source:** `IP Addresses`
   * **Source IP addresses/CIDR ranges:** `<YOUR_PUBLIC_IP>/32`
   * **Source port ranges:** `*`
   * **Destination:** `Any`
   * **Service:** `Custom`
   * **Destination port ranges:** `22,80,443,3001,3389,3443,9000`
   * **Protocol:** `TCP`
   * **Action:** `Allow`
   * **Priority:** `100`
   * **Name:** `Allow-Lab-Admin`
   * Click **Add**.
4. Associate the NSG with your subnet:
   * Go to **Settings** → **Subnets** → **+ Associate**.
   * Select **Virtual network:** `vnet-soar-lab` and **Subnet:** `default` → **OK**.

*(Azure VNets allow all internal traffic between VMs by default, so ports `1514`, `1515`, `55000`, `3001`, and `9000` work automatically over private IPs.)*

### Step 2.4: Create the Three Linux VMs
Repeat the steps below for **`vm-wazuh`**, **`vm-thehive`**, and **`vm-shuffle`**:

1. Search for **Virtual machines** → **+ Create** → **Azure virtual machine**.
2. **Basics tab:**
   * **Resource group:** `rg-soar-lab`
   * **Virtual machine name:** `vm-wazuh` *(then `vm-thehive`, then `vm-shuffle`)*
   * **Region:** Same region as your VNet
   * **Image:** `Ubuntu Server 24.04 LTS - x64 Gen2`
   * **Size:** `Standard_B4ms` (`vm-wazuh`) / `Standard_B2ms` (`vm-thehive`, `vm-shuffle`)
   * **Authentication type:** `SSH public key` | **Username:** `azureuser`
   * **SSH public key source:** `Generate new key pair` (first VM), then `Use existing key stored in Azure` for the others.
   * **Public inbound ports:** `None`
3. **Disks tab:**
   * **OS disk size:** `128 GiB` (`vm-wazuh`), `64 GiB` (`vm-thehive`, `vm-shuffle`) | **OS disk type:** `Standard SSD`
4. **Networking tab:**
   * **Virtual network:** `vnet-soar-lab` | **Subnet:** `default`
   * **Public IP:** Create new (Standard SKU)
   * **NIC network security group:** `None`
5. **Management tab:** Enable **Auto-shutdown**.
6. Click **Review + create** → **Create** (download the `.pem` key on the first VM).

### Step 2.5: Create the Windows 11 Client VM
1. Search for **Virtual machines** → **+ Create** → **Azure virtual machine**.
2. **Basics tab:**
   * **Resource group:** `rg-soar-lab`
   * **Virtual machine name:** `vm-win11`
   * **Region:** Same region as your VNet
   * **Image:** `Windows 11 Pro, version 23H2 - x64 Gen2` (or `24H2`)
   * **Size:** `Standard_B2ms` (2 vCPU, 8 GB RAM)
   * **Username / Password:** Create a strong local admin username (e.g., `labadmin`) and password.
   * **Public inbound ports:** `None`
   * Check the **Licensing** confirmation box.
3. **Disks tab:** `128 GiB`, `Standard SSD`.
4. **Networking tab:**
   * **Virtual network:** `vnet-soar-lab` | **Subnet:** `default`
   * **Public IP:** Create new (Standard SKU)
   * **NIC network security group:** `None`
5. **Management tab:** Enable **Auto-shutdown**.
6. Click **Review + create** → **Create**.

### Step 2.6: Record Your IP Addresses
From each VM's **Overview** page in the Azure Portal, record both the **Public IP** and **Private IP** for `vm-wazuh`, `vm-thehive`, `vm-shuffle`, and `vm-win11`.

> 📸 **Screenshot 1 (`screenshots/01-azure-resources.png`):** Go to **Resource groups → `rg-soar-lab`** in the Azure Portal and capture the overview showing all 4 VMs, the VNet, and the NSG deployed. *(Blur/crop your Subscription ID if desired.)*

Set permissions on your SSH key (macOS/Linux/WSL):
```bash
chmod 400 ~/Downloads/<your-key-name>.pem
```

---

## 3. Install Wazuh (SIEM)

Follow the official [Wazuh Quickstart](https://documentation.wazuh.com/current/quickstart.html):

1. **SSH into `vm-wazuh`:**
   ```bash
   ssh -i ~/Downloads/<your-key-name>.pem azureuser@<WAZUH_PUBLIC_IP>
   ```
2. **Run the Wazuh installation assistant:**
   ```bash
   curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
   sudo bash ./wazuh-install.sh -a
   ```
3. **Save your credentials (both Dashboard `admin` and API `wazuh-wui`):**
   ```bash
   sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
   ```
   *(Keep the `wazuh-wui` API password handy for Step 8—Active Response!)*
4. **Disable automatic Wazuh updates:**
   ```bash
   sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
   sudo apt update
   ```
5. **Verify Access:** Open `https://<WAZUH_PUBLIC_IP>` and log in with `admin`.

---

## 4. Install TheHive (Case Management)

Follow the official [StrangeBee Docker Documentation](https://docs.strangebee.com/thehive/installation/docker/):

1. **SSH into `vm-thehive`:**
   ```bash
   ssh -i ~/Downloads/<your-key-name>.pem azureuser@<THEHIVE_PUBLIC_IP>
   ```
2. **Install Docker, Docker Compose, `jq`, and `git`:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y ca-certificates curl gnupg jq git
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker $USER
   newgrp docker
   ```
3. **Clone & initialize TheHive:**
   ```bash
   git clone https://github.com/StrangeBeeCorp/docker.git
   cd docker/testing
   bash ./scripts/init.sh
   docker compose up -d
   ```
4. **Configure Organization & API Key:**
   * Open `http://<THEHIVE_PUBLIC_IP>/thehive` and log in as `admin@thehive.local` / `secret`.
   * Create an Organization (e.g., `SOC-Lab`).
   * Inside `SOC-Lab`, create:
     * A **Normal User** (`analyst@soc.local`, profile: `org-admin`) for viewing cases.
     * A **Service Account** (`shuffle-soar`, profile: `org-admin`), then click **Create API Key** and copy it.

---

## 5. Install Self-Hosted Shuffle (SOAR)

Follow the official [Shuffle Installation Guide](https://github.com/Shuffle/Shuffle/blob/main/.github/install-guide.md):

1. **SSH into `vm-shuffle`:**
   ```bash
   ssh -i ~/Downloads/<your-key-name>.pem azureuser@<SHUFFLE_PUBLIC_IP>
   ```
2. **Install Docker & configure OpenSearch prerequisites:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y curl git
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker $USER
   newgrp docker

   sudo swapoff -a
   sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
   sudo sysctl -w vm.max_map_count=262144
   echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
   ```
3. **Clone & start Shuffle:**
   ```bash
   git clone https://github.com/Shuffle/Shuffle
   cd Shuffle
   mkdir -p shuffle-database
   sudo chown -R 1000:1000 shuffle-database
   docker compose up -d
   ```
4. **Verify Access:** Open `http://<SHUFFLE_PUBLIC_IP>:3001` and create your initial Admin account.

---

## 6. Configure Windows 11 Client (Wazuh Agent + Sysmon + Active Response)

### Step 6.1: Connect via RDP
Connect to `<WIN11_PUBLIC_IP>` using Remote Desktop Connection (`mstsc` on Windows or Windows App on macOS) with your `labadmin` credentials.

### Step 6.2: Install Sysmon with Modular Config
Open **PowerShell as Administrator** on `vm-win11` and run:
```powershell
mkdir C:\Sysmon
cd C:\Sysmon

# Download Sysmon from Microsoft Sysinternals
Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "Sysmon.zip"
Expand-Archive -Path "Sysmon.zip" -DestinationPath "C:\Sysmon" -Force

# Download Olaf Hartong's Sysmon Modular configuration (includes SHA256 hashing & Mimikatz telemetry)
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml" -OutFile "sysmonconfig.xml"

# Install Sysmon
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

### Step 6.3: Install & Enroll the Wazuh Agent
In the same **Administrator PowerShell** window, install the Wazuh 4.14 agent pointing to `<WAZUH_PRIVATE_IP>`:
```powershell
Invoke-WebRequest -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.0-1.msi" -OutFile "${env:tmp}\wazuh-agent.msi"
msiexec.exe /i "${env:tmp}\wazuh-agent.msi" /q WAZUH_MANAGER="<WAZUH_PRIVATE_IP>" WAZUH_AGENT_NAME="vm-win11"
NET START WazuhSvc
```

### Step 6.4: Forward Sysmon Logs to Wazuh
1. Open `C:\Program Files (x86)\ossec-agent\ossec.conf` in Notepad (as Administrator).
2. Inside the `<ossec_config>` section, add the Sysmon event channel:
   ```xml
   <localfile>
     <location>Microsoft-Windows-Sysmon/Operational</location>
     <log_format>eventchannel</log_format>
   </localfile>
   ```
3. Restart the Wazuh agent service:
   ```powershell
   Restart-Service -Name WazuhSvc
   ```
4. Verify `vm-win11` appears as **Active** in the Wazuh Dashboard (`https://<WAZUH_PUBLIC_IP>` → **Endpoints**).

> 📸 **Screenshot 2 (`screenshots/02-wazuh-agent-active.png`):** Capture the Wazuh Dashboard **Endpoints** page showing `vm-win11` with status **Active** (Windows 11).

### Step 6.5: Add a Custom Quarantine Active Response Script on `vm-win11`
Create a lightweight Active Response batch script on `vm-win11` that kills any running `mimikatz.exe` process and moves the binary into a locked `C:\Quarantine` folder.

1. In **Administrator PowerShell** on `vm-win11`, create `C:\Program Files (x86)\ossec-agent\active-response\bin\quarantine-threat.cmd`:
   ```powershell
   $script = @'
   @echo off
   mkdir C:\Quarantine 2>nul
   taskkill /F /IM mimikatz.exe 2>nul
   if exist C:\LabTest\x64\mimikatz.exe (
       move /Y C:\LabTest\x64\mimikatz.exe C:\Quarantine\mimikatz.exe.quarantined
   )
   echo %DATE% %TIME% - Threat quarantined by Wazuh Active Response >> C:\Quarantine\response.log
   '@
   Set-Content -Path "C:\Program Files (x86)\ossec-agent\active-response\bin\quarantine-threat.cmd" -Value $script -Encoding Ascii
   ```

---

## 7. Create Custom Mimikatz Rule, Active Response & Shuffle Integration

SSH into `vm-wazuh` for the next three steps.

### Step 7.1: Create a Custom Wazuh Rule for Mimikatz
Edit `/var/ossec/etc/rules/local_rules.xml`:
```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Add this custom rule block at the bottom:
```xml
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

### Step 7.2: Register the Custom Active Response Command & Shuffle Integration
1. In **Shuffle** (`http://<SHUFFLE_PUBLIC_IP>:3001`), create a new workflow named `Mimikatz SOAR Pipeline`.
2. Drag a **Webhook** trigger onto the canvas, click **Start**, and copy the **Webhook URI**.
3. On `vm-wazuh`, edit `/var/ossec/etc/ossec.conf`:
   ```bash
   sudo nano /var/ossec/etc/ossec.conf
   ```
4. Add both the `<integration>` block (for Shuffle) and the `<command>` block (for your Windows quarantine script) inside `<ossec_config>`:
   ```xml
   <integration>
     <name>shuffle</name>
     <hook_url>http://<SHUFFLE_PRIVATE_IP>:3001/api/v1/hooks/<YOUR_WEBHOOK_ID></hook_url>
     <rule_id>100010</rule_id>
     <alert_format>json</alert_format>
   </integration>

   <command>
     <name>quarantine-threat</name>
     <executable>quarantine-threat.cmd</executable>
     <timeout_allowed>no</timeout_allowed>
   </command>
   ```
5. Restart Wazuh Manager:
   ```bash
   sudo systemctl restart wazuh-manager
   ```

---

## 8. Build the Shuffle SOAR Workflow (Steps 3–8)

In your `Mimikatz SOAR Pipeline` workflow in Shuffle, connect the following nodes in sequence:

### Node 1: Webhook (Step 3 – Trigger)
Receives the JSON alert from Wazuh when rule `100010` fires.

### Node 2: Shuffle Tools → Regex Capture Group (Extract SHA256 Hash)
Sysmon Event ID 1 logs hashes as `MD5=...,SHA256=<64-char-hash>,IMPHASH=...`.
* Drag **Shuffle Tools** onto the canvas and connect **Webhook → Shuffle Tools**.
* **Action:** `Regex capture group`
* **Input Data:** `$exec.all_fields.data.win.eventdata.hashes`
* **Regex:** `SHA256=([A-Fa-f0-9]{64})`
*(Outputs the clean SHA256 hash in `$regex_capture_group.group_0`.)*

### Node 3: VirusTotal (Step 4 – IOC Enrichment)
* Activate and drag the **VirusTotal** app onto the canvas. Connect **Shuffle Tools → VirusTotal**.
* **Authentication:** Paste your **VirusTotal API Key**.
* **Action:** `Get a file report` (or `Get hash report`)
* **ID / Hash:** `$regex_capture_group.group_0`

### Node 4: TheHive (Step 5 – Create Enriched Alert)
* Drag **TheHive** onto the canvas and connect **VirusTotal → TheHive**.
* **Authentication:**
  * **URL:** `http://<THEHIVE_PRIVATE_IP>/thehive`
  * **API Key:** Your `shuffle-soar` Service Account API key.
* **Action:** `Create Alert`
* **Fields:**
  * **Title:** `CRITICAL: Mimikatz Detected on $exec.all_fields.agent.name`
  * **Description:** `Rule: $exec.title | Process: $exec.all_fields.data.win.eventdata.image | SHA256: $regex_capture_group.group_0 | VirusTotal Malicious Detections: $virustotal.data.attributes.last_analysis_stats.malicious`
  * **Type:** `wazuh_alert`
  * **Source:** `Wazuh`
  * **SourceRef:** `mimikatz-$exec.all_fields.id`
  * **Severity:** `3` (High)

### Node 5: User Input / Email (Steps 6–7 – SOC Analyst Approval)
* From the left sidebar (**Triggers / Core**), drag **User Input** onto the canvas and connect **TheHive → User Input**.
* Configure **Email** notification:
  * **Recipient:** `<SOC_ANALYST_EMAIL>`
  * **Subject:** `[ACTION REQUIRED] Mimikatz Detected on $exec.all_fields.agent.name`
  * **Body:** Include the Agent ID (`$exec.all_fields.agent.id`), SHA256 hash (`$regex_capture_group.group_0`), and VirusTotal malicious count (`$virustotal.data.attributes.last_analysis_stats.malicious`), asking the analyst to approve Active Response quarantine.
  *(Configure your Gmail App Password / SMTP under **Admin → Email** in Shuffle.)*

### Node 6: HTTP Request → Wazuh API (Step 8 – Automated Quarantine)
1. **Get Wazuh JWT Token (HTTP App):**
   * Drag **HTTP** onto the canvas, connect **User Input → HTTP (Get Token)**.
   * **Action:** `POST`
   * **URL:** `https://<WAZUH_PRIVATE_IP>:55000/security/user/authenticate?raw=true`
   * **Username:** `wazuh-wui` | **Password:** `<WAZUH_WUI_PASSWORD>`
   * **Verify SSL:** `false`
2. **Trigger Active Response (HTTP App):**
   * Drag a second **HTTP** node, connect **HTTP (Get Token) → HTTP (Active Response)**.
   * **Action:** `PUT`
   * **URL:** `https://<WAZUH_PRIVATE_IP>:55000/active-response?agents_list=$exec.all_fields.agent.id`
   * **Headers:**
     ```text
     Authorization: Bearer $http_get_token.body
     Content-Type: application/json
     ```
   * **Body:**
     ```json
     {
       "command": "!quarantine-threat"
     }
     ```
   * **Verify SSL:** `false`

**Save** your Shuffle workflow!

> 📸 **Screenshot 3 (`screenshots/03-shuffle-workflow.png`):** Capture the full **Shuffle Workflow Canvas** showing all connected nodes from Webhook → Regex → VirusTotal → TheHive → User Input → Wazuh API.

---

## 9. Showcase Scenario: Credential Dumping (MITRE T1003)

> **Lab Safety Warning:** Only run this inside your isolated `vm-win11` Azure lab VM. Never download or run Mimikatz on a production or personal machine.

### Step 9.1: Prepare `vm-win11`
1. Open **Windows Security** → **Virus & threat protection** → **Manage settings** → add an exclusion for `C:\LabTest` (or temporarily toggle off Real-time protection) so Defender doesn't block the binary before Sysmon logs it.
2. Open PowerShell as Administrator and download Mimikatz:
   ```powershell
   mkdir C:\LabTest
   cd C:\LabTest
   Invoke-WebRequest -Uri "https://github.com/gentilkiwi/mimikatz/releases/download/2.2.0-20220919/mimikatz_trunk.zip" -OutFile "mimikatz.zip"
   Expand-Archive -Path "mimikatz.zip" -DestinationPath "C:\LabTest" -Force
   ```

### Step 9.2: Execute the Attack Simulation
Run Mimikatz with a safe, non-destructive command (`version` + `exit`) to trigger Sysmon Event ID 1:
```powershell
.\x64\mimikatz.exe "version" "exit"
```
*(Bonus Demo Trick: Rename `mimikatz.exe` to `totally_legit.exe` and run it—your custom Wazuh rule still catches it via `OriginalFileName`!)*

### Step 9.3: Live Showcase Walkthrough & Final Screenshots
1. **Detection (Wazuh Dashboard):** Open **Threat Hunting → Events** and expand rule `100010` showing **MITRE ATT&CK T1003** and the Sysmon telemetry.
   > 📸 **Screenshot 4 (`screenshots/04-wazuh-mimikatz-alert.png`):** Capture the Wazuh alert details for Rule `100010` (showing `OriginalFileName: mimikatz.exe` and MITRE `T1003`).
2. **Orchestration & Enrichment (Shuffle):** Open **Executions** in `Mimikatz SOAR Pipeline` to view the extracted SHA256 hash and VirusTotal malicious detection count.
   > 📸 **Screenshot 5 (`screenshots/05-shuffle-virustotal-enrichment.png`):** Capture the Shuffle execution view showing the VirusTotal node output (malicious vendor detections).
3. **Case Management (TheHive):** Log in as `analyst@soc.local` and open the newly created high-severity alert.
   > 📸 **Screenshot 6 (`screenshots/06-thehive-alert.png`):** Capture the enriched alert in TheHive showing the rule title, SHA256 hash, and VirusTotal score.
4. **Human-in-the-Loop Approval (Email):** Open the analyst email and click **Approve / Continue**.
   > 📸 **Screenshot 7 (`screenshots/07-analyst-approval-email.png`):** Capture the SOC Analyst approval email with the enrichment summary and Shuffle User Input link.
5. **Automated Containment (Windows 11):** Switch back to `vm-win11` and verify that `C:\LabTest\x64\mimikatz.exe` has been moved to `C:\Quarantine\mimikatz.exe.quarantined` and logged in `C:\Quarantine\response.log`.
   > 📸 **Screenshot 8 (`screenshots/08-win11-quarantine-proof.png`):** Capture PowerShell or File Explorer on `vm-win11` showing `C:\Quarantine\mimikatz.exe.quarantined` and the contents of `C:\Quarantine\response.log`.

---

## 10. Cleanup (Azure Portal)

When finished, delete the entire Resource Group to stop all charges:
1. Go to **Azure Portal** → **Resource groups** → **`rg-soar-lab`**.
2. Click **Delete resource group**, type `rg-soar-lab`, and click **Delete**.