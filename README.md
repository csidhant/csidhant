<img src="assets/header.svg" width="100%" alt="Sidhant Kumar Chaurasiya. Vulnerability Researcher and SOC Analyst in training. 2 published CVEs, top 1% on TryHackMe, level 38 on Hack The Box, 291st of 5,637 teams in Holmes CTF 2026.">

<p align="center">
  <a href="https://www.linkedin.com/in/sidhant-chaurasiya-9b0a96299/"><img src="https://img.shields.io/badge/LinkedIn-Connect-1f6feb?style=flat-square" alt="LinkedIn"></a>
  <a href="https://csidhant.github.io/Portfolio/"><img src="https://img.shields.io/badge/Portfolio-Visit-1f6feb?style=flat-square" alt="Portfolio"></a>
  <a href="https://medium.com/@sidhantchaurasiya12"><img src="https://img.shields.io/badge/Medium-Read-1f6feb?style=flat-square" alt="Medium"></a>
  <a href="https://tryhackme.com/p/forensicscat"><img src="https://img.shields.io/badge/TryHackMe-Profile-1f6feb?style=flat-square" alt="TryHackMe"></a>
  <a href="https://profile.hackthebox.com/profile/019c404a-8548-717e-8bbc-85d06be3582a"><img src="https://img.shields.io/badge/Hack%20The%20Box-Profile-1f6feb?style=flat-square" alt="Hack The Box"></a>
  <a href="mailto:sidhantchaurasiya12@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-1f6feb?style=flat-square" alt="Email"></a>
</p>

I find security flaws in real software and build tools that help defend against them. I'm studying BSc (Hons) Computer Science & IT, specialising in Cyber Security and Digital Forensics, at The British College, Kathmandu (UWE Bristol).

**Open to:** cybersecurity internships and junior SOC analyst roles in Kathmandu, Lalitpur or remote.

## Vulnerability research

| Finding | Details |
|---|---|
| [**CVE-2026-100681**](https://www.cve.org/CVERecord?id=CVE-2026-100681)<br>Budibase | Unauthenticated server-side request forgery in the Teams webhook that could leak OAuth tokens.<br>**Credited reporter.** Fixed in 3.45.0. [Advisory](https://github.com/Budibase/budibase/security/advisories/GHSA-942w-fccr-8r3c) |
| [**CVE-2026-112887**](https://www.cve.org/CVERecord?id=CVE-2026-112887)<br>Gitea | Missing authorization that let workflow job tokens list every private repository on an instance.<br>**Credited reporter.** Fixed in 28.3.0. [Advisory](https://github.com/go-gitea/gitea/security/advisories/GHSA-8r36-6j2c-3gmv) |
| **VULN-219264**<br>Microsoft PowerShell | Path traversal in Windows CAB extraction.<br>**Confirmed and fixed by Microsoft.** Closed as a duplicate of an earlier report. [Write-up](https://medium.com/@sidhantchaurasiya12/when-a-security-fix-misses-an-extraction-path-investigating-a-powershell-windows-cab-path-02369e81239a) |

## Featured projects

| Project | What it does |
|---|---|
| [**ForenSOC**](https://github.com/csidhant/ForenSOC) | SOC and digital forensics platform, in active development: Sigma detection, PCAP analysis, YARA scanning, Volatility 3 memory analysis, and case and evidence management.<br><sub>Python, FastAPI, React, TypeScript, PostgreSQL</sub> |
| [**SOC Dashboard**](https://github.com/csidhant/SOC_project) | Captures live traffic or replays PCAPs, detects threats with rules and Isolation Forest, and maps alerts to MITRE ATT&CK.<br><sub>Python, Streamlit, Scapy, scikit-learn, Docker</sub> |
| [**TriageLens**](https://github.com/csidhant/The-TriageLens) | University research on AI-assisted vulnerability triage. Grounding answers in evidence cut unsupported AI claims from 46.9% to 17.4% across 50 hand-labelled findings.<br><sub>Python, Flask, OWASP ZAP, local LLM</sub> |
| [**Sentinel Login Guard**](https://github.com/csidhant/sentinel-login-guard) | Team prototype that scores login risk and recommends Allow, Challenge or Block. Built for the eSewa x WWF Hackathon 2026.<br><sub>Node.js, Express, React, MongoDB</sub> |

<details>
<summary><b>Earlier projects</b></summary>

- **SOC incident investigation:** analysed a simulated breach with ELK and Wazuh, mapped it to MITRE ATT&CK, and wrote the incident report.
- **Secure IoT fire and gas detection:** ESP8266 and MQ-2 sensors with HTTPS, MQTT over TLS and Blynk alerts.
- **User management system:** Python application with secure authentication and role-based access control.
- [**Security Footage**](https://github.com/csidhant/Security-Footage)**:** a forensics challenge on recovering footage from destroyed drives.

</details>

## Skills and tools

| Area | Skills and tools |
|---|---|
| **Security operations** | Wazuh, Splunk, ELK, Suricata, Zeek, Sigma, alert triage, log analysis, incident response, MITRE ATT&CK |
| **Vulnerability assessment** | Burp Suite, OWASP ZAP, Nmap, Metasploit, OWASP Top 10, source code review, responsible disclosure |
| **Digital forensics** | Autopsy, FTK Imager, Volatility 3, Belkasoft, Windows Event Logs, Wireshark, YARA |
| **Development** | Python, JavaScript, TypeScript, C++, React, Node.js, FastAPI, Docker, Git, Linux |

## Writing

- [When a Security Fix Misses an Extraction Path: PowerShell CAB path traversal](https://medium.com/@sidhantchaurasiya12/when-a-security-fix-misses-an-extraction-path-investigating-a-powershell-windows-cab-path-02369e81239a)
- [Building an Enterprise-Style Blue Team SOC Dashboard with Python and Streamlit](https://medium.com/@sidhantchaurasiya12/building-a-powerful-blue-team-soc-dashboard-with-python-streamlit-6441bbea80ff)
- [Mastering Windows Event Logs: A SOC Analyst's Complete Guide](https://medium.com/@sidhantchaurasiya12/mastering-windows-event-logs-a-soc-analysts-complete-guide-ca29ae46d48a)
- [Memory Forensics for Beginners: A Practical Guide Using Volatility 3](https://medium.com/@sidhantchaurasiya12/memory-forensics-for-beginners-a-practical-guide-using-volatility-3-windows-133758bd92ee)

[All articles on Medium](https://medium.com/@sidhantchaurasiya12)

## Achievements and training

- **Hack The Box:** level 38, Skilled rank. My team placed 291st of 5,637 in Holmes CTF 2026.
- **TryHackMe:** top 1% globally. Completed SOC Level 1, Cyber Defense and Junior Penetration Tester paths.
- **LetsDefend:** ranked 7th in Nepal.
- **Community:** organised TBC Hack & Hunt 2026, a CTF with 21 challenges.

<details>
<summary><b>Certifications and courses</b></summary>

- **LetsDefend:** SOC Analyst Learning Path, SIEM Operations, Incident Responder Learning Path
- **Cisco:** Junior Cybersecurity Analyst, Network Defense, Data Analysis Essentials
- **EC-Council:** Ethical Hacking
- **Belkasoft:** Windows Forensics
- **APIsec University:** API Security Fundamentals, Securing API Servers
- **Microsoft / LinkedIn:** Microsoft Security Essentials

</details>
