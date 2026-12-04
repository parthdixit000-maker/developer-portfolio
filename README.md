<div align="center">

# DeveloperPortfolio — Engineering Capstone

**Foundations of Linux Systems, Shell Automation, REST API Telemetry & Web Engineering**

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-GitHub_Pages-0f172a?style=for-the-badge&logo=githubpages&logoColor=e5c98b)](https://parthdixit123.github.io/DeveloperPortfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-ParthDixit123-111827?style=for-the-badge&logo=github&logoColor=ffffff)](https://github.com/ParthDixit123)
[![Email](https://img.shields.io/badge/Email-parthdixit0410%40gmail.com-1e293b?style=for-the-badge&logo=gmail&logoColor=e5c98b)](mailto:parthdixit0410@gmail.com)

</div>

---

## Candidate Profile

| Field | Details |
| :--- | :--- |
| **Student Name** | **Parth Dixit** |
| **Roll Number** | `2601730123` |
| **Program & Batch** | AI\ML Section A &bull; Batch 2026–2030 |
| **Institution** | K.R. Mangalam University, Gurugram |
| **Specialisation Track** | AI\ML Section A |
| **Live Deployment** | [parthdixit123.github.io/DeveloperPortfolio](https://parthdixit123.github.io/DeveloperPortfolio/) |
| **Source Repository** | [github.com/ParthDixit123/DeveloperPortfolio](https://github.com/ParthDixit123/DeveloperPortfolio) |

---

## Executive Overview

This repository serves as an end-to-end **Developer Ecosystem Capstone**, built to establish core systems engineering hygiene from the ground up—combining Linux diagnostics, idempotent Bash automation, RESTful API inspection, structured Git workflows, and a custom **Apple Liquid Glass** static portfolio hosted on GitHub Pages.

### Core Engineering Pillars
- **Systems Diagnostics & Binary Foundations:** Workstation hardware/OS profiling alongside step-by-step binary arithmetic and resource inspection.
- **Automation & Reliability:** Repeatable Bash utilities for real-time host telemetry (`sysinfo.sh`) and timestamped, logged `.tar.gz` archival (`backup.sh`).
- **API & Data Interoperability:** Live HTTP/REST integration using `curl`, `jq`, and Python (`fetch_api.py`) with documented status semantics (`200 OK`, `404 Not Found`).
- **Presentation & Career Architecture:** Technical resume, 6-semester AI\ML Section A learning roadmap, and a zero-dependency responsive web portfolio (`index.html`).

---

## Repository Architecture

```text
DeveloperPortfolio/
├── index.html                  # Liquid Glass portfolio deployed on GitHub Pages
├── README.md                   # Capstone documentation & verification index
├── Linux/
│   ├── system_profile.md       # Hardware/OS specification & binary conversions
│   └── commands_output.txt     # Captured system, process, disk & memory telemetry
├── ShellScripts/
│   ├── sysinfo.sh              # Automated CPU, memory & top-process health report
│   ├── sysinfo_output.txt      # Recorded execution output of sysinfo.sh
│   └── backup.sh               # Timestamped .tar.gz archival script with logging
├── API/
│   ├── fetch_api.py            # Python script to fetch & parse GitHub profile data
│   ├── api_summary.md          # REST concepts, HTTP 200/404 analysis & jq filters
│   ├── github_profile.json     # Live GitHub REST API payload
│   └── sample_posts.json       # JSONPlaceholder sample dataset
├── Portfolio/
│   ├── resume.pdf              # One-page technical resume
│   └── learning_roadmap.md     # 6-semester structured AI\ML Section A learning roadmap
└── Screenshots/
    ├── backup_demo.png         # Automated backup archive verification
    ├── terminal_verification.jpg # Git history & sysinfo.sh execution proof
    ├── github_repo.png         # Repository structure verification
    └── github_profile.png      # GitHub profile verification
```

---

## Project Deliverables

### 1. Linux Systems & Hardware Diagnostics (`Linux/`)
| Deliverable | Scope & Technical Summary |
| :--- | :--- |
| [system_profile.md](Linux/system_profile.md) | Structured workstation hardware & OS specification table paired with step-by-step binary number system conversions. |
| [commands_output.txt](Linux/commands_output.txt) | Captured diagnostic snapshots from `ls -la ~`, `ps aux \| head -10`, `df -h`, and `free -h`. |

### 2. Shell Scripts & Automation (`ShellScripts/`)
| Deliverable | Scope & Technical Summary |
| :--- | :--- |
| [sysinfo.sh](ShellScripts/sysinfo.sh) | Automated system health reporting script capturing CPU metrics, memory utilization, and the top 3 resource-consuming processes. |
| [sysinfo_output.txt](ShellScripts/sysinfo_output.txt) | Verified terminal output snapshot from executing `sysinfo.sh`. |
| [backup.sh](ShellScripts/backup.sh) | Automated directory backup utility generating timestamped `.tar.gz` archives inside `~/DeveloperPortfolio_Backups/` with execution logging. |

### 3. GitHub Repository & API Interaction (`API/`)
| Deliverable | Scope & Technical Summary |
| :--- | :--- |
| [fetch_api.py](API/fetch_api.py) | Python client that queries the GitHub REST API and parses structured user profile metadata. |
| [api_summary.md](API/api_summary.md) | Technical write-up covering REST architecture, HTTP status codes (`200` and `404`), and `jq` JSON filtering expressions. |
| [github_profile.json](API/github_profile.json) | Live JSON response captured from the GitHub REST API. |
| [sample_posts.json](API/sample_posts.json) | Sample REST payload retrieved from JSONPlaceholder for parsing and inspection. |

### 4. Developer Portfolio & Career Roadmap (`Portfolio/`)
| Deliverable | Scope & Technical Summary |
| :--- | :--- |
| [index.html](index.html) | Self-contained, responsive GitHub Pages portfolio engineered with Apple Liquid Glass aesthetics, SF Pro typography, and Genie scroll physics. |
| [resume.pdf](Portfolio/resume.pdf) | Concise one-page technical resume formatted for engineering internships and academic review. |
| [learning_roadmap.md](Portfolio/learning_roadmap.md) | Structured semester-wise progression across core computer science, systems, and the **AI\ML Section A** specialisation track. |

---

## Reproducibility & Verification

```bash
# 1. Clone the repository
git clone https://github.com/ParthDixit123/DeveloperPortfolio.git
cd DeveloperPortfolio

# 2. Run automated system telemetry & backup utilities
bash ShellScripts/sysinfo.sh
bash ShellScripts/backup.sh

# 3. Execute Python REST API client
python3 API/fetch_api.py

# 4. Inspect Conventional Commits history
git log --oneline
```

---

## Evidence & Verification Screenshots (`Screenshots/`)

### Automated Folder Backup Demo
![Backup Demo](Screenshots/backup_demo.png)

### Terminal Verification (`git log --oneline` & `sysinfo.sh`)
![Terminal Verification](Screenshots/terminal_verification.jpg)

### GitHub Repository (`DeveloperPortfolio`)
![GitHub Repository](Screenshots/github_repo.png)

### GitHub Profile
![GitHub Profile](Screenshots/github_profile.png)

---

## Contact

- **GitHub:** [github.com/ParthDixit123](https://github.com/ParthDixit123)
- **Email:** [parthdixit0410@gmail.com](mailto:parthdixit0410@gmail.com)
