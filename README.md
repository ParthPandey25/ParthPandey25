<div align="center">

# Parth Pandey
### SOC Analyst | VAPT | Network & Cloud Security

[![Portfolio](https://img.shields.io/badge/Live_Portfolio-070b12?style=for-the-badge&logo=vercel&logoColor=10b981&labelColor=0d131f&color=10b981)](https://portfolio-parthpandey.vercel.app/)
[![Resume](https://img.shields.io/badge/Resume_PDF-070b12?style=for-the-badge&logo=adobeacrobatreader&logoColor=22d3ee&labelColor=0d131f&color=22d3ee)](https://portfolio-parthpandey.vercel.app/Parth_Pandey_Resume.pdf)
[![CyberLab](https://img.shields.io/badge/CyberLab_Blog-070b12?style=for-the-badge&logo=jekyll&logoColor=38bdf8&labelColor=0d131f&color=38bdf8)](https://parthpandey25.github.io/parthpandey-cyberlab/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/parth-pandey-045709258/)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Top_1%25-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/parthrspandey25)

</div>

B.Tech CSE graduate (CGPA 8.3, GATE 2026 qualified) who transitioned from full-stack development into cybersecurity—building **Splunk SIEM detection pipelines**, **multi-zone enterprise firewalls**, and **OWASP-hardened applications**. Ranked **Top 1% on TryHackMe** (Level 13, 153 rooms) with hands-on virtual internships across Zscaler, Palo Alto Networks, Fortinet, Google Cloud, and AWS.

---

### Blue Team / SOC & Network Defense

| Project | Stack & Frameworks | Verified Outcomes |
| :--- | :--- | :--- |
| **[Cloud SOC Lab: Splunk + AWS CloudTrail](https://github.com/ParthPandey25/splunk-soc-aws-cloudtrail-lab)** | Splunk Enterprise, SPL, AWS CloudTrail, VPC Flow Logs, MITRE ATT&CK, NIST SP 800-61 | **12 custom SPL rules**; caught **18/20 simulated attacks (90%)**; cut false alerts **40%**; authored 3 NIST IR reports (`IR-001`–`003`) |
| **[Enterprise Firewall Topology & Rule Auditor](https://github.com/ParthPandey25/enterprise-firewall-topology)** | GNS3, Cisco ASA 5506-X, Check Point Gaia, Python | 3-zone segmentation (`Outside`, `DMZ`, `Internal`); tested **10 attack scenarios**; Python auditor flags `permit ip any any` & insecure mgmt |
| **[Cisco Packet Tracer: 3-Zone Enterprise Lab](https://parthpandey25.github.io/parthpandey-cyberlab/posts/2026-year-end-9-lab-security-engineering-portfolio-retrospective/)** | Cisco IOS (2811/2950T), 802.1Q VLANs, Static/PAT NAT, Extended ACLs | Converged 3-zone `.pkt` lab; `OUTSIDE_IN` permits Static NAT HTTP (`7 matches`); `DMZ_ISOLATION` blocks DMZ->Corp pivot (`4 matches`, **100% loss**) |
| **[SSH & HTTP Honeypot -> Splunk SIEM Pipeline](https://parthpandey25.github.io/parthpandey-cyberlab/posts/2026-year-end-9-lab-security-engineering-portfolio-retrospective/)** | Python 3, Splunk Enterprise 9.2, MITRE ATT&CK, JSON/HEC | Live deception sensor (`:2222` SSH, `:8888` `/admin`) attacked from Kali; **21 live events** (`T1190`, `T1110`, `T1110.001`, `T1046`) indexed in Splunk |
| **[Linux CIS Hardening & Persistence Auditor](https://parthpandey25.github.io/parthpandey-cyberlab/posts/devsecops-security-engineering-what-actually-matters/)** | Python 3, Ubuntu, Kali, RHEL, CIS Benchmarks | Audits SSH/`/etc/shadow`/firewall & hunts `systemd`, `cron`, and `authorized_keys` persistence with JSON output |
| **[High-Performance Packet Analyzer](https://github.com/ParthPandey25/cpp-packet-analyzer)** | C++17, `libpcap`, POSIX Threads, `std::atomic` | Decodes Ethernet, IPv4/IPv6, TCP, UDP, ICMP headers; benchmarked at **100,000+ packets/sec** with lock-free telemetry |

### Red Team / VAPT & Threat Research

| Project | Stack & Frameworks | Verified Outcomes |
| :--- | :--- | :--- |
| **[Secure Finance Web App: OWASP Top 10 VAPT](https://github.com/ParthPandey25/Finance-Management-WebApp)** | Java 21, Spring Boot 3, React, Burp Suite, Hashcat, Python | Audited & hardened against IDOR/BOLA, SQLi, mass assignment, XSS/JWT theft; **7/7 Python exploit tests verified** |
| **[Multi-OS Vulnerability Assessment](https://parthpandey25.github.io/parthpandey-cyberlab/posts/metasploitable-port-by-port-vulnerability-assessment-remediation/)** | Kali Linux, Nmap NSE, Metasploit, CVSS | Audited **23 open TCP ports** on Metasploitable & SMB/RPC on Win 7/10; verified `vsftpd 2.3.4`, `Samba`, & `MS17-010` with remediation |
| **[Cryptographic LSB Steganography v2.0 & Steganalysis](https://parthpandey25.github.io/parthpandey-cyberlab/posts/2026-year-end-9-lab-security-engineering-portfolio-retrospective/)** | Python 3, `AES-256-GCM`, `PBKDF2-SHA256`, OpenCV | Salt-seeded PRNG 1-bit LSB covert channel (**90.59 dB PSNR**) + Blue-Team Shannon entropy (`0.99995`) & `STG2` bit-plane steganalysis |
| **[CyberLab Technical Blog (40+ Write-ups)](https://github.com/ParthPandey25/parthpandey-cyberlab)** | Jekyll Chirpy, GitHub Pages | DevSecOps pipelines, GRC breach case studies, NIST IR reports, VAPT audits, and TryHackMe walkthroughs |

---

### Featured Technical Write-ups

- **[DevSecOps Security Engineering: What Actually Matters in Production](https://parthpandey25.github.io/parthpandey-cyberlab/posts/devsecops-security-engineering-what-actually-matters/)** — CI/CD security gates, AWS IAM, Docker hardening, Burp/Postman OWASP regression, and Linux CIS automation.
- **[GRC in Practice: Rules, Protocols & A Dual-Breach Case Study](https://parthpandey25.github.io/parthpandey-cyberlab/posts/grc-in-practice-nist-iso27001-cis-real-world-breach-scenario/)** — Mapping NIST CSF 2.0, ISO 27001, CIS v8, and NIST SP 800-61 to real-world incident containment.
- **[2026 Year-End Retrospective: 9 Production-Grade Security Labs](https://parthpandey25.github.io/parthpandey-cyberlab/posts/2026-year-end-9-lab-security-engineering-portfolio-retrospective/)** — Complete proof, metrics, and certification outcomes across all 9 verified labs.
- **[IR-001: AWS Root Console Login Without MFA (NIST SP 800-61)](https://parthpandey25.github.io/parthpandey-cyberlab/posts/ir-001-aws-root-login-without-mfa-nist-incident-report/)** — End-to-end SOC triage from Splunk alert `CR-02` (`T1078`) to Organizations SCP eradication.
- **[Metasploitable Port-by-Port Vulnerability Assessment & Remediation](https://parthpandey25.github.io/parthpandey-cyberlab/posts/metasploitable-port-by-port-vulnerability-assessment-remediation/)** — Service enumeration, CVE/CVSS mapping, and system hardening runbook.

---

### Skills Matrix

| Domain | Tools & Technologies |
| :--- | :--- |
| **SIEM & Monitoring** | Splunk (SPL), Wazuh, Elastic Security, Microsoft Sentinel, AWS CloudTrail, MITRE ATT&CK, NIST SP 800-61 |
| **VAPT & Web Security** | Burp Suite, OWASP ZAP, Nmap, Metasploit, SQLmap, Hydra, Hashcat, John the Ripper, OWASP Top 10, CVSS |
| **Network & Firewalls** | Cisco ASA, Check Point Gaia, FortiGate 7.4, Palo Alto NGFW, Zscaler (ZIA/ZPA), Wireshark, tcpdump, Suricata, Zeek, GNS3 |
| **Cloud, OS & Scripting** | AWS (IAM, EC2, S3, VPC), Google Cloud, Linux (Red Hat, Ubuntu), Windows Event Logs, Active Directory, Docker, Python, Bash, PowerShell, C++17 |

---

### Live Labs & Credentials

<div align="center">

| TryHackMe Standing | GitHub Activity |
| :---: | :---: |
| <a href="https://tryhackme.com/p/parthrspandey25"><img src="https://tryhackme-badges.s3.amazonaws.com/parthrspandey25.png" alt="TryHackMe Badge" width="290" /></a> | <img src="https://github-readme-stats.vercel.app/api?username=ParthPandey25&show_icons=true&theme=tokyonight&hide_border=false&border_color=10b981&bg_color=070b12&title_color=34d399&text_color=94a3b8&icon_color=22d3ee" alt="GitHub Stats" width="370" /> |

</div>

- **Certifications & Training:** Google Cybersecurity Professional · Google IT Support · OWASP Top 10 AppSec · Zscaler Zero Trust Associate (ZTCA, Grade 'O') · Fortinet FortiGate 7.4 Operator · CEH v13 & CCNA Training (Unisoft)
- **Contact:** [parthrspandey25@gmail.com](mailto:parthrspandey25@gmail.com) · [LinkedIn](https://www.linkedin.com/in/parth-pandey-045709258/) · [Portfolio](https://portfolio-parthpandey.vercel.app/)
