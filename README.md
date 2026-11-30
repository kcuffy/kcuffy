

# 🛡️ Kashawn Cuffy | SOC Analyst & Blue Team Defender

🔍 **Focus:** Threat Detection • Incident Response • SIEM Engineering • Malware Analysis  
📍 **Location:** Gastonia, North Carolina / Open to Remote  
📫 **Connect:** [LinkedIn](https://linkedin.com/in/kashawncuffy) | [Email](mailto:kcuffy1@outlook.com)

---

### 👨‍💻 About Me
I am a detail-oriented Security Operations Center (SOC) Analyst skilled in monitoring, triaging, and investigating security alerts across enterprise environments. Passionate about reducing alert fatigue through custom detection rules, automating incident response playbooks, and mapping adversary behaviors to the **MITRE ATT&CK** framework.

---

### 🛠️ Technical Stack & Security Tooling

| Category | Tools & Technologies |
| :--- | :--- |
| **SIEM & Log Management** | Splunk, Microsoft Sentinel, Elastic Stack (ELK), Wazuh |
| **EDR & Network Analysis** | CrowdStrike Falcon, Wireshark, Zeek, Suricata, Sysmon |
| **Threat Intelligence & OSINT** | VirusTotal, AbuseIPDB, MISP, Shodan, URLScan.io |
| **Incident Response & Forensics** | Velociraptor, Volatility, Autopsy, KAPE, CyberChef |
| **Scripting & Automation** | Python, PowerShell, Bash, KQL (Kusto), SPL, YARA, Sigma |

---

### 🚨 Featured SOC Labs & Detection Projects

### 1. [Network Security Hardening & Vulnerability Assessment Lab](https://github.com/kcuffy/network-hardening-and-vuln-assessment)
* **Scenario:** Assessed and hardened a simulated enterprise Linux network (`192.168.105.0/24`) against unauthorized network access, service vulnerabilities, and cleartext credential exposure.
* **Actions Taken:** Enumerated 23 open services with **Nmap** and **Netcat**, captured plaintext Telnet authentication traffic in **Wireshark**, and triaged **6 Critical / 3 High** vulnerabilities using **Nessus Essentials**.
* **Outcome:** Enforced default-deny **`iptables`** firewall rules (`INPUT DROP`), configured **GnuPG (RSA-3072 / AES-256)** encryption, drafted a corporate **BYOD** security policy, and deployed **Google Authenticator TOTP MFA** on Ubuntu Server.
* 🔗 **[View Lab Report & Presentation Slides →](https://github.com/kcuffy/network-hardening-and-vuln-assessment)**

* ### 2. [Infrastructure Security, IDS Monitoring & Host Forensics Lab](https://github.com/kcuffy/infrastructure-security-ids-and-forensics)
* **Scenario:** Evaluated vulnerabilities, network traffic, IDS alerts, host processes, and routing across a multi-VM test environment to strengthen infrastructure security and CIA triad resilience[cite: 4].
* **Actions Taken:** Identified `MS08-067` (`CVE-2008-4250`) via **Nmap**, inspected HTTP/TLS traffic in **Wireshark**, tested **Snort** IDS alerts (`192.168.177.100` → `192.168.177.7:445`), examined endpoint processes in **Process Hacker**, and configured static routing (`192.168.177.0/24` via `172.16.0.10`)[cite: 4].
* **Outcome:** Connected hands-on vulnerability triage, packet/IDS monitoring, and host forensics with incident response phases, risk prioritization, and security policy governance[cite: 4].
* 🔗 **[View Lab Report & Presentation Slides →](https://github.com/kcuffy/infrastructure-security-ids-and-forensics)**

* ### 3. [Adversary Simulation, Vulnerability Scanning & Post-Exploitation Lab](https://github.com/kcuffy/adversary-simulation-and-vulnerability-validation)
* **Scenario:** Simulated end-to-end reconnaissance, vulnerability triage, exploitation, and post-exploitation across a segmented multi-VM lab (`192.168.57.0/24`) to map attacker TTPs to blue-team detections.
* **Actions Taken:** Enumerated network hosts with **Nmap**, triaged **CVSS 10.0 / 8.1** SMB vulnerabilities in **Greenbone Security Manager**, exploited Samba (`usermap_script`) for a root shell via **Metasploit**, transferred files over **Netcat**, and evaluated Windows **UAC bypass** modules.
* **Outcome:** Documented full attack-chain telemetry and mapped each phase to **MITRE ATT&CK** (`T1046`, `T1190`, `T1105`, `T1548.002`) with actionable hardening and egress-filtering recommendations.
* 🔗 **[View Full Attack Chain & Lab Evidence →](https://github.com/kcuffy/adversary-simulation-and-vulnerability-validation)**

---

## 🎓 Education

- **Bachelor of Science in Computer Information Systems (Honors)** | *Graduated: March 2026*
  - **DeVry University** — Chicago, IL
  - *Key Projects:* Designed an enterprise network topology incorporating segmented VLANs, redundant firewalls, OSPF routing, and centralized syslog logging.

## 📜 Certifications & Training

- **CompTIA Security+** – *Expected Completion March, 2027*
- **[Active Platforms]** – *TryHackMe (SOC Level 1 Path) | LetsDefend | Hack The Box (Sherlocks)*

### 🎓 Certifications & Training
* **CompTIA Security+** – *Expected Completion March, 2027*
* **[Active Platforms]** – *TryHackMe (SOC Level 1 Path) | LetsDefend | Hack The Box (Sherlocks)*

---

### 📊 GitHub Activity
![GitHub Stats](https://github-readme-stats.vercel.app/api?username=kcuffy&show_icons=true&theme=tokyonight&hide_border=true)
<!--
**kcuffy/kcuffy** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
