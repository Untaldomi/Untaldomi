# `@untaldomi` — AI Automation, Multimedia Pipelines & Blue Team IT Portfolio

[![GitHub](https://img.shields.io/badge/GitHub-untaldomi-181717?style=flat&logo=github)](https://github.com/untaldomi)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![PowerShell](https://img.shields.io/badge/PowerShell-Blue_Team-5391FE?style=flat)](https://learn.microsoft.com/powershell/)
[![T-SQL](https://img.shields.io/badge/T--SQL-Data_Querying-CC2927?style=flat)](https://learn.microsoft.com/)

Practical engineering portfolio focused on **automated multimedia production pipelines**, **AI quality evaluation**, **Windows Blue Team defensive tooling**, and **IT/network infrastructure operations**.

> **🧭 Philosophy — Learning in Public (With IP Boundaries):**  
> This portfolio documents what I am actively building and learning using practical tools. To protect intellectual property and operational security, I intentionally share **architectural blueprints, starter guides, and defensive utilities** rather than exposing 100% of my private production codebase or secret sauce.  
> **Constructive feedback is always welcome:** if you are an experienced engineer or security practitioner and spot a better pattern, edge case, or best practice I can improve, please open an Issue — I'm here to sharpen my craft.

---

## 🎯 Core Areas of Work

* **Automated Multimedia Production Systems:** Designing modular Python pipelines for multi-format video assembly (`9:16` vertical visual essays and `4:5` community visuals), temporal subtitle synchronization, loudness mastering, stateful handoffs, and multi-platform API publishing.
* **AI Evaluation & Quality Assurance:** Auditing AI model outputs against negative constraints, formatting rules, and factual grounding under structured Side-by-Side (SxS) evaluation workflows.
* **Blue Team Endpoint Security & IT Systems:** Building lightweight Windows defensive auditing and hardening utilities, alongside hands-on administration of Windows Server (`AD DS`, `GPO`, `DNS/DHCP`), Microsoft Defender, Transact-SQL (`T-SQL`), and Cisco LAN/VLAN structured cabling (`Cat6` / Fiber).

---

## 📺 Live Production Showcase: *Mundo Triste y Loco*

My private automation architecture powers the continuous production and multi-platform distribution of **Mundo Triste y Loco** *(a Spanish-language visual essay & micro-documentary media brand)* — verifiable directly across all four public channels (**153 unique video assets rendered** and **325 deduplicated cross-platform dispatches logged**, Oct–Dec 2026):

* **YouTube:** [@MundoTristeyLoco](https://www.youtube.com/@MundoTristeyLoco) — Visual essays, Shorts, and narrated micro-documentaries.
* **TikTok:** [@mundotristeyloco](https://www.tiktok.com/@mundotristeyloco) — Vertical `9:16` visual stories with synchronized subtitles.
* **Instagram:** [@mundotristeyloco](https://www.instagram.com/mundotristeyloco) — Automated Reels dispatches with synchronized captions.
* **Facebook:** [Mundo Triste y Loco](https://www.facebook.com/1148021338400401) — Video dispatches and `4:5` community discussion visuals.

### Production Architecture (High-Level Stage Overview)

> *Engine selection, model routing, editorial rules, and credentials remain private by design to protect intellectual property and operational security.*

```text
[1. Editorial Topic Selection & Verified Source Ingestion]
                          │
                          ▼
[2. Model-Agnostic Multi-AI Orchestration Layer]
                          │
                          ▼
[3. Voice Synthesis, Visual Pacing & Temporal Subtitle Alignment]
                          │
                          ▼
[4. Deterministic Multi-Format Media Compilation (9:16 & 4:5)]
                          │
                          ▼
[5. Resilient Multi-Platform API Dispatch + State & Audit Logging]
```

**Latest Pipeline Enhancements (V2 — Dec 2026):**
* Multi-format batch production (`9:16` vertical videos + `4:5` community visuals) with dynamic multi-line title layouts.
* Verified public-domain archival imagery blended with original visual storytelling.
* Stateful handoff persistence, automatic upload failover paths, and OAuth token health detection across platforms.

---

## 📌 Featured Public Repositories

| Repository | Scope & Deliverables | Status |
| :--- | :--- | :---: |
| [**`mundo-triste-y-loco-showcase`**](https://github.com/untaldomi/mundo-triste-y-loco-showcase) | Public architecture showcase, pipeline stage overview, operational milestones, and live channel links for *Mundo Triste y Loco* (sanitized, IP-safe). | `Live Production` |
| [**`pc-sentinel`**](https://github.com/untaldomi/pc-sentinel) | Lightweight Windows 10 Blue Team endpoint auditor (`sentinel_audit.py`), Red Team/C2 port & LOLBin radar, baseline drift engine, offline SOC HTML dashboard (`dashboard.py`), and dry-run hardening script. | `Active CLI / v1.0` |
| [**`llm-evaluation-toolkit`**](https://github.com/untaldomi/llm-evaluation-toolkit) | Lightweight Python evaluation utility for testing AI outputs against negative constraints, formatting rules, and factual checks. | `Active Prototype / v0.1` |

---

## 🛠️ Technical Stack

| Category | Core Technologies |
| :--- | :--- |
| **Automation & Scripting** | `Python 3.11+` (`subprocess`, `argparse`, `pathlib`, `requests`, `winreg`), `PowerShell`, `Bash` |
| **Media Compilation** | CLI video/audio compositing, loudness normalization, `.ass` / `.srt` temporal subtitle alignment, `9:16` & `4:5` layouts |
| **AI Workflows** | Model-agnostic multi-engine orchestration, structured JSON schema validation, Side-by-Side (SxS) QA & safety auditing |
| **Blue Team & Endpoint Security** | Windows Defender hardening, Kernel Vulnerable Driver Blocklist, Firewall inbound port lockdown, baseline drift & LOLBin monitoring |
| **IT, Data & Networking** | `Transact-SQL (T-SQL)`, `SQLite`, `Windows Server` (`AD DS`, `GPO`, `DNS/DHCP`), `Linux`, `Cisco CCNA` (`VLANs`, `Cat6`/Fiber), `IP CCTV` |

---

## 🔒 Security & IP Protection Practices Applied

* **Local-First Compilation & State:** Media rendering, subtitle timing, and execution state run locally; external APIs are used selectively for generation and platform publishing.
* **Strict Secret & IP Isolation:** API keys, OAuth tokens, proprietary prompts, and model configurations stay strictly local and excluded via `.gitignore`.
* **Safe Subprocess Execution:** External CLI tools are invoked using structured argument lists (`shell=False`) rather than raw shell strings.
* **Continuous Workstation Auditing:** Endpoint ports, scheduled tasks, `hosts` integrity, and security posture are audited locally via `pc-sentinel`.
