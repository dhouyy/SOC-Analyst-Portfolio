# 01 - SOC Home Lab Architecture & Sysmon Deployment

## 🎯 Objective
Build an isolated virtualized SOC lab environment to simulate attacks, capture host-level telemetry, and practice threat detection.

## 🖥️ Lab Specifications
- **Hypervisor:** Oracle VirtualBox
- **Network Mode:** Isolated NAT Network (`SOC-Lab-Net`)

| Machine | OS | Role | IP Address | Specs |
| :--- | :--- | :--- | :--- | :--- |
| **Target VM** | Windows 11 Enterprise | Endpoint / Victim | `10.0.2.15` | 2 vCPU, 4GB RAM |
| **Attacker/Server VM** | Ubuntu 26.04.1 LTS | Attacker / Log Server | `10.0.2.3` | 2 vCPU, 4GB RAM |

## 🔗 Network Connectivity Proof
Verified bidirectional communication between the Windows endpoint and Ubuntu VM via ICMP (`ping`).

![Ping Test Screenshot](https://github.com/dhouyy/SOC-Analyst-Portfolio/blob/main/ping-test.PNG?raw=true)

## 🛡️ Sysmon Deployment
Installed Microsoft Sysinternals **Sysmon** on the Windows endpoint using the industry-standard **SwiftOnSecurity** configuration (`sysmonconfig-export.xml`).

### Why Sysmon?
Default Windows Event Logs lack the granular visibility needed for effective threat hunting. Sysmon bridges this gap by logging detailed system activity—such as process creations with full command-line arguments (Event ID 1), network connections (Event ID 3), and file creations (Event ID 11)—which are critical for detecting living-off-the-land (LotL) and post-exploitation techniques.

### Verification (Event ID 1 - Process Create)
Confirmed Sysmon is actively capturing process creation telemetry in Windows Event Viewer (`Applications and Services Logs > Microsoft > Windows > Sysmon > Operational`).

![Sysmon Event Viewer Screenshot](https://github.com/dhouyy/SOC-Analyst-Portfolio/blob/main/sysmon-active.png?raw=true)
