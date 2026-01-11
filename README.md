# 🛡️ Deploying pfSense: Mitigating DoS Attacks

![pfSense](https://img.shields.io/badge/Firewall-pfSense-blue?style=for-the-badge&logo=pfsense)
![Kali Linux](https://img.shields.io/badge/Attacker-Kali_Linux-557C94?style=for-the-badge&logo=kalilinux)
![Ubuntu](https://img.shields.io/badge/Victim-Ubuntu_22.04-E95420?style=for-the-badge&logo=ubuntu)
![VirtualBox](https://img.shields.io/badge/Virtualization-VirtualBox-183A61?style=for-the-badge&logo=virtualbox)

## 1. Project Overview
This project focuses on designing and securing a virtualized network environment using **pfSense**. The primary objective was to deploy a stateful firewall to segment network traffic, simulate a Denial of Service (DoS) attack from an external source, and implement firewall rules to effectively mitigate the threat.

---

## 2. Architecture & Technologies

I deployed a lab environment using **VirtualBox** with the following network topology:

* **WAN Zone (External):** Simulates the unsecured internet. Hosts the attacking machine (Kali Linux) using a Bridged Adapter.
* **LAN Zone (Internal):** An isolated private network ("LabNet", `192.168.1.0/24`). Hosts the victim workstation (Ubuntu) behind the firewall.
* **Edge Firewall:** pfSense CE 2.7 configured as the default gateway, DHCP server, and DNS forwarder.

<div align="center">
  <img width="800" alt="Network Topology" src="https://github.com/user-attachments/assets/4dcdb3da-833d-44ba-b665-e33919b36dac" />
  <p><em>Figure 1: Network Topology Diagram</em></p>
</div>

### Tools & Environment
| Role | Tool / OS | Note |
| :--- | :--- | :--- |
| **Firewall** | pfSense Community Edition | Version 2.7 |
| **Attack Tools** | Kali Linux | hping3 (TCP SYN Flood) |
| **Analysis** | Wireshark, pfSense Logs | Packet inspection |
| **Victim** | Ubuntu Desktop | Version 22.04.5 |
| **Hypervisor** | Oracle VirtualBox | Lab virtualization |

---

## 3. Implementation Process

### Step 1: Network Configuration
1.  Configured pfSense with dual interfaces: `vtnet0` (WAN) and `vtnet1` (LAN).
2.  Established a DHCP server on the LAN interface to manage dynamic IP assignment for internal clients.
3.  Verified routing between the WAN and LAN segments to ensure controlled connectivity.

### Step 2: Attack Simulation (Red Team) 🔴
Acting as an external threat actor, I used Kali Linux to test the firewall's default behavior.

**Action:** Executed a TCP SYN Flood attack targeting the internal Ubuntu machine.
**Command:**
```bash
sudo hping3 --flood -S -p 80 192.168.1.100
```

<div align="center">
  <img width="610" height="99" alt="image" src="https://github.com/user-attachments/assets/2822d71a-391e-4a30-a9d2-375391105c67" />
  <p><em>Fig 2: hping3 command on kali terminal</em></p>
</div>

<br>


### Step 3: Traffic Analysis & Detection (Blue Team) 🔵
Deployed **Wireshark** on the victim machine to inspect incoming packets.
* **Result:** The Wireshark analysis confirmed a high-velocity **SYN Flood attack**. The capture reveals the attacker (`192.168.0.22`) continuously flooding the victim (`192.168.1.100`) on port 80 with SYN packets, triggering "TCP Port numbers reused" warnings due to the sheer volume of traffic.
<div align="center">
  <img width="1206" height="678" alt="image" src="https://github.com/user-attachments/assets/fe6881bc-7d5c-4903-a892-5e158606450c" />
  <p><em>Fig 3: Evidence of the active SYN Flood. The filter isolates thousands of malicious SYN packets targeting the victim's web server.</em></p>
</div>

### Step 4: Mitigation Strategy 🛡️
To block the attack, I implemented a strict firewall rule on the **pfSense WAN interface**:

| Setting | Value |
| :--- | :--- |
| **Rule Type** | 🚫 Block |
| **Protocol** | IPv4 TCP |
| **Source** | Attacker IP (Kali Linux) |
| **Destination** | Victim IP (Ubuntu Desktop) |
| **Logging** | Enabled (for audit purposes) |

---

## 4. Results

* ✅ **Immediate Mitigation:** Wireshark capture on the victim machine confirmed that malicious traffic ceased instantly upon applying the rule.
<div align="center">
  <img width="1918" height="968" alt="image" src="https://github.com/user-attachments/assets/4ac096de-1f01-40de-ab17-487bfb2ea871" />
  <p><em>Fig 4: Status logs on pfSense</em></p>
</div>

  
* ✅ **Logging Verification:** The pfSense firewall logs recorded the blocked packets, verifying that the *Stateful Packet Inspection (SPI)* was functioning correctly.
<div align="center">
  <img width="1178" height="670" alt="image" src="https://github.com/user-attachments/assets/c72557e8-92be-4f88-817e-1edfe5961856" />
  <p><em>Fig 4: Status logs on pfSense</em></p>
</div>
  
* ✅ **System Stability:** The internal network remained operational and protected from the external flood.

---

## 5. Key Learnings

* **Firewall Management:** Practical experience in configuring interfaces, aliases, and firewall rules in pfSense.
* **Network Security:** Understanding the importance of network segmentation and the "Default Deny" principle.
* **Packet Analysis:** Enhanced skills in reading packet captures to diagnose network attacks.
* **Defense Validation:** Learned the workflow of simulating attacks to validate security controls (Purple Teaming).
* **Incident Response:** Practiced the full lifecycle of identifying a live security incident and applying remediation.
