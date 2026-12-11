# Building a Wazuh SIEM Lab — Monitoring Windows & Linux Endpoints

A hands-on home lab where I deployed a full **Wazuh 4.14** SIEM stack (indexer + manager + dashboard)
and connected **two live endpoints** — a Kali Linux box and a Windows 11 workstation — then used the
single dashboard to analyze each system's alerts, vulnerabilities, MITRE ATT&CK activity and CIS
hardening posture.

Everything runs on a single MacBook Pro (Apple M2, 8 GB RAM) using the UTM/QEMU hypervisor, which
made resource management part of the challenge rather than an afterthought.

> **Why this project matters:** This is the exact stack a small business uses to gain visibility into
> its systems from one place. The lab covers the full lifecycle — deploy the server, enroll agents,
> read the telemetry, and troubleshoot the real failures that happen along the way.

---

## Architecture

```
                 +----------------------------------------------+
                 |          wazuh-server (Ubuntu 24.04)          |
                 |   Indexer  .  Manager  .  Dashboard           |
                 |              192.168.64.21                    |
                 +---------------^---------------^---------------+
                                 | 1514/tcp      | 1514/tcp
               enrollment & events               enrollment & events
                                 |               |
                 +---------------+---+     +------+-----------------+
                 |  kali-linux (001)  |     |  windows-agent (002)  |
                 |  192.168.64.11     |     |  192.168.64.22        |
                 |  Linux agent       |     |  Windows agent        |
                 +--------------------+     +-----------------------+

            All VMs share the UTM "Shared Network" -> 192.168.64.0/24
```

### Lab environment

| VM | Operating system | Resources | IP address | Role |
|----|------------------|-----------|------------|------|
| **wazuh-server** | Ubuntu Server 24.04.4 LTS (arm64) | 4 GB RAM · 4 vCPU · 40 GB | `192.168.64.21` | Wazuh indexer, manager & dashboard |
| **kali-linux** | Kali GNU/Linux 2025.3 (aarch64) | 1.4 GB RAM · 2 vCPU | `192.168.64.11` | Linux agent (ID 001) |
| **windows-agent** | Windows 11 Pro 24H2 (ARM64) | 4 GB RAM · 4 vCPU | `192.168.64.22` | Windows agent (ID 002) |

*Wazuh **4.14.11** was used for the server and both agents. All VMs are ARM64 (Apple Silicon host).*

---

## 1. Deploying the Wazuh server

Ubuntu Server was installed, the root LVM volume extended to the full disk, and the all-in-one
installation assistant was run as root:

```bash
# Extend the root logical volume to use the entire disk
lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv

# Install the full Wazuh stack (indexer + manager + filebeat + dashboard)
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
bash wazuh-install.sh -a
```

The assistant installs and starts the **Wazuh indexer, manager, Filebeat and dashboard**. The admin
password is stored in `wazuh-install-files.tar`. The dashboard was then reached at `https://192.168.64.21`.

![UTM configuration of the server VM](./images/01-utm-server-vm-config.png)
*Figure 1 — UTM configuration of the server VM (ARM64, 4 GB RAM, 4 cores, 40 GB).*

---

## 2. Enrolling the Linux agent (Kali)

On Kali, the Wazuh APT repository and GPG key were added, then the agent was installed with the
manager address passed as a deployment variable and enabled as a service:

```bash
WAZUH_MANAGER="192.168.64.21" WAZUH_AGENT_NAME="kali-linux" \
  apt-get install -y wazuh-agent=4.14.11-1

systemctl daemon-reload && systemctl enable --now wazuh-agent
```

![Kali agent connected](./images/02-kali-agent-connected.png)
*Figure 2 — Agent installed on Kali, configured with server `192.168.64.21:1514`, showing the log line "Connected to the server".*

---

## 3. Enrolling the Windows agent (Windows 11)

In an **Administrator PowerShell**, the official MSI package was downloaded and installed silently
with the manager address and agent name as deployment variables, then the service was started:

```powershell
Invoke-WebRequest -OutFile C:\w.msi `
  -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi

msiexec.exe /i C:\w.msi /q WAZUH_MANAGER="192.168.64.21" `
  WAZUH_AGENT_NAME="windows-agent"

Start-Service WazuhSvc
```

The agent log (`C:\Program Files (x86)\ossec-agent\ossec.log`) confirms the key was received, the
agent connected to `192.168.64.21:1514/tcp`, and it is online. The manager registered it as **agent 002**.

![Windows agent service running](./images/03-windows-agent-service-running.png)
*Figure 3 — Windows: the `WazuhSvc` service running, VM IP `192.168.64.22`, and the agent log showing "Connected to the server" / "Agent is now online".*

![Both agents on the dashboard](./images/04-dashboard-endpoints-both-agents.png)
*Figure 4 — Endpoints page: both agents registered (001 kali-linux, 002 windows-agent, v4.14.11). Kali shows as disconnected only because its VM was powered off at that moment to free memory for Windows.*

---

## 4. Analyzing the endpoints

For each agent the dashboard surfaces the **system inventory, alerts over time, MITRE ATT&CK tactics,
PCI DSS mapping, vulnerability detection**, and a **Security Configuration Assessment (SCA)** against a
CIS benchmark.

![Dashboard overview](./images/05-dashboard-overview-alerts.png)
*Figure 5 — Dashboard overview while the Kali agent was active: 259 medium and 281 low severity alerts in the last 24 hours, no critical or high.*

### Linux agent — Kali 2025.3

| Dimension | Finding |
|-----------|---------|
| **MITRE ATT&CK** | Defense Evasion, Initial Access, Persistence, Privilege Escalation (1 alert each) |
| **PCI DSS** | Most events map to requirement **2.2** (191 events) |
| **Vulnerabilities** | 0 critical · 4 high · 13 medium · 5 low — mostly in `pip` (14), `setuptools` (5), `capstone`, `mitmproxy`, `psutil` |
| **SCA (CIS Distribution Independent Linux v2.0.0)** | 86 passed · 95 failed · 9 N/A -> **score 47%** |

![Kali inventory, MITRE, PCI DSS](./images/06-kali-inventory-mitre-pcidss.png)
*Figure 6 — Kali agent: system inventory, MITRE ATT&CK tactics and PCI DSS compliance.*

![Kali vulnerabilities and SCA](./images/07-kali-vulnerabilities-sca.png)
*Figure 7 — Kali agent: vulnerability detection and SCA result (47%).*

### Windows agent — Windows 11 Pro (10.0.26100)

| Dimension | Finding |
|-----------|---------|
| **Events** | ~300 in the last 30-minute interval right after enrollment |
| **PCI DSS** | 494 alerts map to requirement **2.2** |
| **MITRE ATT&CK** | Defense Evasion detected once |
| **SCA (CIS Microsoft Windows 11 Enterprise v3.0.0)** | 122 passed · 345 failed · 15 N/A -> **score 26%** |

> The low Windows score is expected: a fresh Windows install keeps many defaults that CIS recommends
> hardening (password & lockout policy, audit policy, services). The vulnerability panel still showed
> 0 results in the screenshot — most likely the first scan of the newly registered agent had not
> finished yet.

![Windows inventory, MITRE, PCI DSS](./images/08-windows-inventory-mitre-pcidss.png)
*Figure 8 — Windows agent: status active, system inventory, events, MITRE ATT&CK and PCI DSS compliance.*

![Windows SCA and vulnerabilities](./images/09-windows-sca-vulnerabilities.png)
*Figure 9 — Windows agent: SCA with the CIS Windows 11 benchmark (26%) and vulnerability detection.*

### Comparison

Both endpoints have a low hardening score (**Kali 47%**, **Windows 26%**). Kali's issues are mostly
known vulnerabilities in Python packages, fixable by updating them. Windows needs configuration
hardening following the failed CIS checks. Crucially, Wazuh made it possible to see **both systems
from one central dashboard** — the whole point of a SIEM.

---

## Problems encountered & how I solved them

The part of the lab that taught me the most. Each of these was a real failure I had to diagnose:

| Problem | Solution |
|---------|----------|
| Host has only **8 GB RAM** — server + both agents can't run full-size at once. | Gave the server 4 GB and Kali ~1.4 GB; powered Kali off while installing/using Windows. |
| Kali used UTM **"Emulated VLAN"** mode (`10.0.2.15`) and couldn't reach the server. | Switched network to **"Shared Network"**; Kali received `192.168.64.11`. |
| The Wazuh installer **failed twice at the API password step** (HTTP 401, then HTTP 500) and auto-removed the whole installation. | Disabled the automatic rollback in the script and re-ran it; ran the remaining step (loading indexer users with `securityadmin.sh`) manually. All four services then came up active. |
| Ubuntu's default LVM layout used only **18 GB of the 40 GB** disk. | Extended the logical volume to the whole disk with `lvextend -r`. |
| Running server + Windows together, the Mac **ran out of memory**; after a restart the indexer failed with `AccessDenied: /etc/wazuh-indexer/backup` -> dashboard "server is not ready yet". | Closed other Mac apps, moved the installer's leftover backup folder out of `/etc/wazuh-indexer`, and restarted the indexer. Dashboard recovered. |
| In the UTM console, some keys (`.`, `=`, `_`) weren't sent to the guest. | Stored the characters in variables (e.g. `[char]46` in PowerShell) and used them inside the commands. |

---

## Skills demonstrated

- **SIEM deployment & operations** — Wazuh indexer/manager/dashboard, agent enrollment on Linux & Windows
- **Endpoint telemetry analysis** — MITRE ATT&CK mapping, PCI DSS, vulnerability detection
- **Security hardening** — CIS benchmark (SCA) interpretation and remediation planning
- **Virtualization & networking** — UTM/QEMU on Apple Silicon, bridged vs. NAT networking, LVM
- **Troubleshooting under constraints** — diagnosing failed installs, service recovery, resource budgeting

---

## References

1. Wazuh — [Quickstart](https://documentation.wazuh.com/current/quickstart.html)
2. Wazuh — [Deploying Wazuh agents on Linux endpoints](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html)
3. Wazuh — [Deploying Wazuh agents on Windows endpoints](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)
4. UTM — [Network documentation](https://docs.getutm.app/settings-qemu/devices/network/network/)

---

Built by **Ali AL-RIKABI** · Cybersecurity (Blue Team · SOC · SIEM) · 2026
