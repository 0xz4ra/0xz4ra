<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:161b22,100:00ff88&height=190&section=header&text=Alexis%20Zarate&fontSize=46&fontColor=00ff88&fontAlignY=35&desc=SNOC%20%26amp%3B%20CTI%20Analyst%20%7C%20CSIRT%20%2F%20DFIR%20%7C%20Detection%20Engineering&descSize=17&descColor=00ff88&descAlignY=58&animation=fadeIn"/>

<p align="center">
  <img alt="Buenos Aires, Argentina" src="https://img.shields.io/badge/Location-Buenos%20Aires%2C%20AR-1c2128?style=flat&logo=googlemaps&logoColor=00ff88" />
  <img alt="Blue Team / CTI" src="https://img.shields.io/badge/Focus-Blue%20Team%20%7C%20CTI%20%7C%20DFIR-1c2128?style=flat&logo=hackthebox&logoColor=00ff88" />
  <a href="https://github.com/terosec"><img alt="TeroSec" src="https://img.shields.io/badge/TeroSec-Software%20Architect%20%26%20CTI-1c2128?style=flat&logo=github&logoColor=00ff88" /></a>
  <a href="https://cyberdefenders.org/p/ignoranzasolare/"><img alt="CyberDefenders #1 AR" src="https://img.shields.io/badge/CyberDefenders-%231%20Argentina-1c2128?style=flat&logoColor=00ff88" /></a>
</p>

## About

Cybersecurity analyst (**Ssr. / L2**) focused on **SOC/CSIRT operations**, **Detection Engineering**, **DFIR**, and **Cyber Threat Intelligence** in multi-client MSSP environments.

I turn investigations, threat intelligence, and incident response playbooks into repeatable detections and automated workflows — with a growing focus on **AI/Agentic Security** and **OT/ICS**.

- 🛡️ End-to-end handling of critical incidents (ransomware, AD compromise, phishing campaigns, cloud exfiltration)
- 🔎 Proactive threat hunting & detection engineering across **Google SecOps**, **QRadar**, **Splunk**, **Sentinel**, **Wazuh**, and **EDR/XDR**
- 🤖 Building **human-in-the-loop multi-agent pipelines** with least-privilege MCP tooling for CTI, phishing triage, and SOC automation
- 🌐 Co-founder of **CSIRT.com.ar** (SOC, CTI & IR workshops) · Software Architect at **TeroSec** · Team **Ignoranza Solare** (**#1 Argentina** on CyberDefenders)
- ℹ️ *New GitHub account — previous projects remain archived at [@xzarate](https://github.com/xzarate).*

## Current Focus

- **Community CTI & IOC feeds**: curating clean, TLP:CLEAR feeds for SIEM/SOAR/firewall ingestion
- **Detection Engineering**: high-signal correlation rules (`YARA-L`, `AQL`, `KQL`, `SPL`, `Sigma`, `YARA`) mapped to **MITRE ATT&CK**
- **AI / Agentic Security**: **OWASP LLM & Agentic Top 10**, **MCP Top 10**, **MITRE ATLAS**, adversarial validation & guardrails (*AIGoat / PyRIT*)
- **OT / ICS Security** *(in development)*: exposed asset monitoring, OSINT-to-SIEM integration, and **MITRE ATT&CK for ICS**

## Featured Work & Projects

| Project | Description | Stack |
| --- | --- | --- |
| [**terosec/artex-iocs**](https://github.com/terosec/artex-iocs) | Public **TLP:CLEAR** community IOC repository for ARTEX activity: master CSV, 32 per-type CSVs, and deduplicated `no_bloquear`-safe flat feeds | `Python` · `CTI` · Active |
| [**Oculix**](https://github.com/xzarate/oculix) | Multi-source IP threat intelligence CLI with provider fallback, score normalization, and CSV/TXT/HTML/JSON reporting | `Python` · `VT` · `OTX` *(archived)* |
| [**VantaPulse**](https://github.com/xzarate/vanta-pulse) | Lightweight cybersecurity news aggregator with RSS deduplication and FastAPI UI/API | `FastAPI` · `SQLite` *(archived)* |

### Selected Engineering & Automation Builds

- **Multi-agent SOC/CTI workflow** — human-in-the-loop pipeline where one agent structures findings, a second audits accuracy, and an analyst approves before publishing; least-privilege MCP permissions and plan-mode controls.
- **Automated CVE & campaign intelligence** — monitors NVD, CISA KEV, and RSS advisories; blocks unverified citations and holds drafts for analyst sign-off.
- **Adversarial phishing triage** — parallel header, SPF/DKIM/DMARC, URL, and attachment analysis reviewed by adversarial evaluator agents for containment guidance.
- **OSINT collector with chain of custody** — headless capture via Tor with automatic **SHA-256** sealing per page, plus leak-site monitoring with RDAP enrichment.
- **SOC shift handover & reporting continuity** — automated shift digests, exit-IP health checks, and missed-deliverable alerting.

## Certifications

### Core & Practical

| Certification | Issuer | Issued |
| --- | --- | --- |
| **Claude Academy: AI Fluency — Framework & Foundations** | Anthropic | Dec 2026 |
| **Certified Junior Cybersecurity Associate** | Hack The Box | Nov 2026 |
| **Fortinet NSE 1–3 (FCF / FCA)** | Fortinet | Nov 2026 |
| **CRTA** — Certified Red Team Analyst | [CyberWarFare Labs](https://cyberwarfare.live/) | Apr 2026 |
| **Mastering Cyber Threat Intelligence for SOC Analysts** | SOCRadar | Mar 2026 |
| **Threat Intelligence Fundamentals for SOC Analysts** | SOCRadar | Mar 2026 |
| **Personalización de Linux** | Hack4u | Dec 2025 |
| **BTL1** — Blue Team Level 1 | [Security Blue Team](https://www.securityblue.team/) | Nov 2025 |
| **Cortex XSOAR Analyst** | Palo Alto Networks | — |
| **Foundation Threat Intelligence Analyst** | arcX | — |
| **Peritaje e Informática Forense** | HackerMentor | — |

### Additional Training

`CrowdStrike Falcon Essentials` · `Varonis SaaS` · `Qualys VMDR / Policy Compliance / EDR` · `ISO 27001` · `CompTIA Network+ Prep (Skillsoft)`

## Tech Stack

**SIEM / SOAR / EDR / XDR**
<br/>
![Google SecOps](https://img.shields.io/badge/Google%20SecOps-4285F4?style=flat&logo=googlecloud&logoColor=white)
![QRadar](https://img.shields.io/badge/QRadar-052FAD?style=flat&logo=ibm&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-1c2128?style=flat&logo=splunk&logoColor=00ff88)
![Microsoft Sentinel](https://img.shields.io/badge/Sentinel-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-3C99DC?style=flat&logoColor=white)
![ELK](https://img.shields.io/badge/ELK-005571?style=flat&logo=elasticstack&logoColor=white)
![DEVO](https://img.shields.io/badge/DEVO-1B2A4A?style=flat&logoColor=white)
![XSOAR](https://img.shields.io/badge/Cortex%20XSOAR-FA582D?style=flat&logoColor=white)
![XSIAM](https://img.shields.io/badge/Cortex%20XSIAM-FA582D?style=flat&logoColor=white)
![Falcon](https://img.shields.io/badge/CrowdStrike%20Falcon-E01F3D?style=flat&logoColor=white)
![Defender XDR](https://img.shields.io/badge/Defender%20XDR-0078D4?style=flat&logoColor=white)

**Detection, DFIR & Threat Intelligence**
<br/>
![YARA](https://img.shields.io/badge/YARA%20%2F%20YARA--L-333333?style=flat&logoColor=white)
![Sigma](https://img.shields.io/badge/Sigma-1c2128?style=flat&logoColor=00ff88)
![Volatility 3](https://img.shields.io/badge/Volatility%203-4B0082?style=flat&logoColor=white)
![Autopsy](https://img.shields.io/badge/Autopsy-333333?style=flat&logoColor=white)
![KAPE](https://img.shields.io/badge/KAPE-2F4F4F?style=flat&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)
![Zeek](https://img.shields.io/badge/Zeek-E34F26?style=flat&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-F28C28?style=flat&logoColor=white)
![MISP](https://img.shields.io/badge/MISP-2c2c54?style=flat&logoColor=white)
![OpenCTI](https://img.shields.io/badge/OpenCTI-0e4f6e?style=flat&logoColor=white)
![Shodan](https://img.shields.io/badge/Shodan-B51F1F?style=flat&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-C62828?style=flat&logoColor=white)
![MITRE ATLAS](https://img.shields.io/badge/MITRE%20ATLAS-8E24AA?style=flat&logoColor=white)

**Automation, Cloud & Scripting**
<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20%2F%20Kali-FCC624?style=flat&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat&logo=cloudflare&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logoColor=white)
![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Entra ID](https://img.shields.io/badge/Entra%20ID-0078D4?style=flat&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

> **Query languages:** `YARA-L` · `UDM` · `KQL` · `SPL` · `AQL` · `Sigma` · `YARA`  
> **Frameworks:** `MITRE ATT&CK (Enterprise & ICS)` · `NIST CSF` · `CIS` · `OWASP LLM / Agentic / MCP Top 10` · `ISO 27001` · `PCI DSS`

## Selected Writeups

[![Medium](https://img.shields.io/badge/Medium-Writeups%20%40IgnoranzaSolare-1c2128?style=flat&logo=medium&logoColor=00ff88)](https://medium.com/@IgnoranzaSolare)

| Writeup | Topics |
| --- | --- |
| [Análisis Forense de Phishing](https://medium.com/@IgnoranzaSolare/an%C3%A1lisis-forense-de-phishing-b392de2a0d74) | DFIR, phishing, blue team |
| [Follina (BlueTeamLabs)](https://medium.com/@IgnoranzaSolare/follina-blueteamlabs-76040074e8a0) | CVE-2022-30190, malware analysis |
| [Tomcat Takeover Lab (CyberDefenders)](https://medium.com/@IgnoranzaSolare/tomcat-takeover-lab-cyberdefenders-c35dece8a274) | Network forensics, PCAP |
| [YARA Trap Lab (CyberDefenders)](https://medium.com/@IgnoranzaSolare/yara-trap-lab-cyberdefenders-f24409e07f4e) | YARA rules, malware detection |
| [OxFUN OSINT](https://medium.com/@IgnoranzaSolare/oxfun-osint-d780fdf6c1ec) | OSINT, investigation workflow |

## Labs & Platforms

[![HackTheBox](https://img.shields.io/badge/HackTheBox-9FEF00?style=flat&logo=hackthebox&logoColor=black)](https://profile.hackthebox.com/profile/019cfebe-7562-73d9-a637-6dd41f804284)
[![CyberDefenders](https://img.shields.io/badge/CyberDefenders-1c2128?style=flat&logoColor=00ff88)](https://cyberdefenders.org/p/ignoranzasolare/)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=flat&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/xzarate)

## Activity

<p align="center">
  <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/0xz4ra/0xz4ra/output/github-snake-dark.svg" />
</p>

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alexiszarate/)
[![X](https://img.shields.io/badge/X-%400xz4ra-1c2128?style=flat&logo=x&logoColor=00ff88)](https://x.com/0xz4ra)
[![Medium](https://img.shields.io/badge/Medium-%40IgnoranzaSolare-1c2128?style=flat&logo=medium&logoColor=00ff88)](https://medium.com/@IgnoranzaSolare)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:161b22,100:00ff88&height=110&section=footer"/>
