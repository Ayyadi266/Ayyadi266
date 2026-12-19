<h1 align="center">Mohammed Ayyadi</h1>

<h3 align="center">Cybersecurity Engineering Student @ EMSI Rabat</h3>
<p align="center"><b>SOC · Blue Team · Detection Engineering · Cloud Security · Offensive Security</b></p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohammed-ayyadi-2a0561420">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:ayyadimohammed01@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://github.com/Ayyadi266?tab=repositories">
    <img src="https://img.shields.io/badge/16_Projects-View_all-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/🎯_Open_to-PFE_Internship-2ea44f?style=flat-square"/>
  <img src="https://img.shields.io/badge/📍-Rabat,_Morocco-555?style=flat-square"/>
</p>

---

## 🛡️ About

I build **defensive security tooling**, not tutorials. My work covers the full SOC lifecycle, **endpoint telemetry → detection → correlation → threat intel → response**, and also the attacker's side that this defense has to stop: cloud attack simulation, Linux privilege escalation and adversarial ML.

- 🔭 Final-year Cybersecurity & Networks engineering, **EMSI Rabat**
- 🎯 Seeking a **PFE internship** in SOC / Detection Engineering / Defensive Security
- 🧠 *You only understand a threat once you've built the thing that detects it*
- ✅ Projects ship with tests, a validation model and a stated limitations section

---

## ⭐ Featured

| Project | What it proves |
|---|---|
| **[☁️ Cloud Threat Detection on AWS](https://github.com/Ayyadi266/cloud-threat-detection-aws)** | Attack → detect → respond, end to end: **13/13** attack scenarios detected, **19** Sigma rules, a compromised IAM key **disabled automatically in ~6 min** |
| **[🖥️ LightEDR](https://github.com/Ayyadi266/LightEDR)** | A working Windows EDR: ETW agent, mTLS, detection engine, response actions |
| **[🌐 Threat Intel Platform](https://github.com/Ayyadi266/threat-intel-platform)** | IOC pipeline with explainable confidence scoring, **555 tests**, 0 runtime deps |
| **[⚔️ Linux Pentest Lab](https://github.com/Ayyadi266/linux-pentest-lab)** | **5/5** privilege escalation vectors exploited, then **5/5** blocked after hardening, proved by one script |

---

## 🔧 Projects by domain

### ☁️ Cloud Security, SIEM & Automation
**[Cloud Threat Detection on AWS](https://github.com/Ayyadi266/cloud-threat-detection-aws)** — Detection platform on AWS: CloudTrail, host and container logs into Wazuh + Falco, 19 Sigma rules mapped to MITRE ATT&CK (24/24 rule tests pass), 13 simulated attack scenarios, and a Shuffle SOAR playbook that disables a compromised access key on its own. Infrastructure as code.
`AWS` `Wazuh` `Falco` `Sigma` `Shuffle` `Terraform` `Ansible` `k3s`

**[Sentinel Cloud SIEM](https://github.com/Ayyadi266/sentinel-cloud-siem)** — 9 KQL detections, SOC workbook, Logic App playbook, Bicep IaC, all on the free tier.
`KQL` `Azure` `Bicep`

**[SOAR Playbook](https://github.com/Ayyadi266/soar-playbook)** — Auditable enrichment & triage automation; fail-safe by design, MTTR measured, not estimated. **478 tests.**
`Python` `Threat Intel APIs`

### 🖥️ Endpoint Security
**[LightEDR](https://github.com/Ayyadi266/LightEDR)** — Lightweight Windows EDR: ETW telemetry agent → mTLS transport → detection engine → response actions (kill / isolate / quarantine).
`C#` `.NET` `ETW` `FastAPI` `React` `YARA`

### 🧪 Detection Engineering
**[Detection-as-Code](https://github.com/Ayyadi266/Detection-as-code)** — Sigma rules validated with a tiered-evidence model; nothing claimed without a passing test. Mapped to MITRE ATT&CK.
`Python` `Sigma` `MITRE ATT&CK` `CI/CD`

**[Log & Threat Detection Engine](https://github.com/Ayyadi266/log-threat-detection-engine)** — Normalizes Linux/Windows/CloudTrail logs, runs 6 detections + correlation, scores risk, reports in HTML/JSON. **247 tests.**
`Python` `MITRE ATT&CK`

**[SOC/SIEM Detection Lab](https://github.com/Ayyadi266/soc-siem-detection-lab)** — Wazuh + Sysmon home lab: 17 ATT&CK-mapped rules with attack-simulation triggers and a full evidence/validation model.
`Wazuh` `Sysmon` `Atomic Red Team`

### 🌐 Threat Intelligence
**[Threat Intel Platform](https://github.com/Ayyadi266/threat-intel-platform)** — Aggregates free IOC feeds, dedupes across sources, scores confidence with time decay, exports Sigma/STIX. **555 tests, 0 runtime deps.**
`Python` `STIX 2.1` `Sigma`

### ⚔️ Offensive Security
**[Linux Pentest Lab](https://github.com/Ayyadi266/linux-pentest-lab)** — Isolated 3-container Docker lab: recon, command injection and brute force for initial access, 5 privilege escalation vectors (SUID, sudo, cron, capabilities, systemd) scored with CVSS v3.1, post-exploitation trace analysis, a custom PrivEsc audit script and idempotent hardening.
`Kali` `Docker` `Bash` `Python` `Hydra` `Nmap`

### 🤖 AI for Security
**[AI Red Team & Blue Team](https://github.com/Ayyadi266/ai-red-blue-team)** — ML detection pipeline (LogReg, Random Forest, K-Means, Isolation Forest, MLP) with leakage controls, a simulated SOAR with human validation, constrained adversarial attacks against the detector, then adversarial training and re-attack.
`Python` `PyTorch` `scikit-learn` `TensorFlow`

### 🔐 Application Security & Secrets
**[Bousana Cars — Secure Platform](https://github.com/Ayyadi266/bousana-cars-secure-platform)** — Secure-by-design car rental platform: Argon2id + pepper, JWT rotation with reuse detection, immutable hash-chain audit log, AES-256-GCM KYC, anti-BOLA. **207 tests.**
`TypeScript` `NestJS` `Next.js` `PostgreSQL` `OWASP`

**[Vault Dynamic Secrets](https://github.com/Ayyadi266/vault-dynamic-secrets)** — Replaces hard-coded DB passwords with HashiCorp Vault: per-request PostgreSQL accounts that expire after 120 s, read-only least privilege, instant revocation, hashed audit trail. 15 automated checks.
`HashiCorp Vault` `PostgreSQL` `Docker` `PowerShell`

### 🔢 Cryptography
**[Discrete Log: BSGS vs Pollard Rho](https://github.com/Ayyadi266/discrete-log-bsgs-pollard)** — Solves `g^x = h (mod p)` in prime-order subgroups and benchmarks Baby-step Giant-step against Pollard Rho (time vs memory), with tests and reproducible runs.
`Python` `Cryptanalysis`

### 📋 Risk Management (GRC)
**[Médina Nova Santé — Cyber Risk Assessment](https://github.com/Ayyadi266/medina-nova-sante-cyber-risk)** — ISO/IEC 27005 and NIST SP 800-30 risk assessment for a fictional 4-clinic hospital group, Monte-Carlo loss estimates and a costed 12-month plan. *Team project. My part: assets, threat scenarios and risk scoring.*
`ISO 27005` `NIST 800-30` `Monte-Carlo`

### 🏆 Hackathons
**[TrustCampaign AI](https://github.com/Ayyadi266/trustcampaign-ai)** — AI marketing campaigns with consent checks, response scoring and content safety gates; nothing is sent without human approval. *Team project. My part: platform security (JWT auth and roles, tenant isolation, personal-data protection).*
`Python` `LLM` `Salesforce`

**[HackShield — VeriClaim](https://github.com/Ayyadi266/HackShield-Graduate-Hackathon-2026-Data-AI-Challenge)** — Insurance-claim triage and fraud-scoring challenge: multimodal evidence store, traceable decisions, evaluation grid.
`AI` `Fraud Detection`

---

## 🛠️ Tech & Tools

**Security Operations**  
![Wazuh](https://img.shields.io/badge/Wazuh-005C99?style=flat-square&logo=wazuh&logoColor=white)
![Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Falco](https://img.shields.io/badge/Falco-00AEC7?style=flat-square&logo=falco&logoColor=white)
![Shuffle](https://img.shields.io/badge/Shuffle_SOAR-F86A3E?style=flat-square)
![Sigma](https://img.shields.io/badge/Sigma-E34F26?style=flat-square)
![YARA](https://img.shields.io/badge/YARA-4B275F?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C41E3A?style=flat-square)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D6?style=flat-square&logo=windows&logoColor=white)
![Vault](https://img.shields.io/badge/HashiCorp_Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black)

**Offensive**  
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square)
![Hydra](https://img.shields.io/badge/Hydra-8B0000?style=flat-square)
![LinPEAS](https://img.shields.io/badge/LinPEAS-333?style=flat-square)

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![KQL](https://img.shields.io/badge/KQL-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)

**Cloud & Infra**  
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes_(k3s)-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**AI / ML**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)

---

## 📊 GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Ayyadi266&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ayyadi266&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" height="165"/>
</p>

---

<p align="center">
  <b>Looking for a PFE internship in SOC / Blue Team.</b><br>
  <a href="https://www.linkedin.com/in/mohammed-ayyadi-2a0561420">LinkedIn</a> ·
  <a href="mailto:ayyadimohammed01@gmail.com">ayyadimohammed01@gmail.com</a> ·
  Rabat, Morocco
</p>
