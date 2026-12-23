# AoC-2026-SideQuest

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,50:8B0000,100:ff2e2e&height=230&section=header&text=Cypher%20Creek&fontSize=68&fontColor=ffffff&fontAlignY=36&desc=TryHackMe%20Advent%20of%20Cyber%202026%20%E2%80%A2%20Side%20Quest&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="Cypher Creek: TryHackMe Advent of Cyber 2026 Side Quest"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=FF2E2E&center=true&vCenter=true&width=620&lines=10+challenges.+One+impossible+climb.;Recon+%E2%86%92+Exploit+%E2%86%92+Escalate+%E2%86%92+Document;Climbing+Mt.+Ransommit..." alt="10 challenges. One impossible climb."/>

<br/>

![TryHackMe](https://img.shields.io/badge/TryHackMe-AoC_2026-C11111?style=for-the-badge&logo=tryhackme&logoColor=white)
![Side Quest](https://img.shields.io/badge/Side_Quest-10_Challenges-8B0000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Climbing-FF2E2E?style=for-the-badge)
![Flags](https://img.shields.io/badge/Flags-Not_Included-181717?style=for-the-badge)

<br/>

[**📖 Story**](#-the-story) &nbsp;•&nbsp; [**⚔️ Battlegrounds**](#%EF%B8%8F-battlegrounds) &nbsp;•&nbsp; [**🧭 Methodology**](#-methodology) &nbsp;•&nbsp; [**🛠️ Arsenal**](#%EF%B8%8F-arsenal) &nbsp;•&nbsp; [**👤 Author**](#-author)

</div>

---

## 📖 The Story

> ❄️ **Cypher Creek** has been held hostage by ransomware for **five years**.
> The culprit is hiding atop **Mt. Ransommit**, and the only way to reach him is to climb.

This repository is my **field journal** from that climb: notes and write-ups from the TryHackMe Advent of Cyber 2026 Side Quest. It records what I tried, what failed, what finally worked, and what I learned.

---

## ⚔️ Battlegrounds

<div align="center">

| 🌐 Web | 🔬 Forensics | ⚙️ Reversing |
|:---:|:---:|:---:|
| Client-side trust, SSTI, command injection | Memory, network and file analysis | ELF and Windows binaries |

| 🕵️ OSINT | 🚀 PrivEsc | 🔐 Crypto |
|:---:|:---:|:---:|
| Tracing the attacker's footprints | Linux root and Windows SYSTEM | Breaking weak implementations |

</div>

---

## 🧭 Methodology

```mermaid
flowchart LR
    A[🔍 Recon] --> B[🗂️ Enumeration]
    B --> C[💥 Exploitation]
    C --> D[🚀 Priv Esc]
    D --> E[📝 Document]
    C -. stuck? .-> B

    classDef step fill:#1a1a1a,stroke:#ff2e2e,stroke-width:2px,color:#ffffff
    class A,B,C,D,E step
```

<details>
<summary><b>📋 What every write-up contains</b></summary>
<br/>

| Section | What's inside |
|---|---|
| **Overview** | Challenge name, category, difficulty |
| **Recon** | Enumeration and first observations |
| **Exploitation / Analysis** | The path to the solution, dead ends included |
| **Privilege Escalation** | Where applicable |
| **Lessons Learned** | Takeaways and mitigations |

</details>

---

## 📂 Repository Structure

```text
📦 AoC-2026-SideQuest
 ┣ 📜 README.md
 ┣ 📂 SQ1-The-Unwinnable-Game
 ┃ ┣ 📜 README.md        → write-up
 ┃ ┣ 📂 scripts          → solvers and helpers
 ┃ ┗ 📂 screenshots      → evidence
 ┣ 📂 SQ2-Box-Office
 ┗ 📂 ...
```

---

## 🛠️ Arsenal

<div align="center">

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

![Nmap](https://img.shields.io/badge/Nmap-004170?style=for-the-badge)
![Ghidra](https://img.shields.io/badge/Ghidra-8B0000?style=for-the-badge)
![Volatility](https://img.shields.io/badge/Volatility_3-2D2D2D?style=for-the-badge)
![CyberChef](https://img.shields.io/badge/CyberChef-2E7D32?style=for-the-badge)

</div>

---

## ⚠️ Rules of Engagement

> [!IMPORTANT]
> **No flags or final answers** are published here. Go earn them yourself. 🙂

> [!WARNING]
> Everything was performed on **TryHackMe's authorized lab machines** for educational purposes only. Never use these techniques on systems you do not have explicit permission to test.

---

## 👤 Author

<div align="center">

### Tofazzel Hossen Topu
`Mr z3ro` • `xpl01t_z3r0`

*Cybersecurity Student • Offensive Security Enthusiast • Bangladesh 🇧🇩*

[![GitHub](https://img.shields.io/badge/GitHub-xpl01t--z3r0-181717?style=for-the-badge&logo=github)](https://github.com/xpl01t-z3r0)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Mr.z3ro-C11111?style=for-the-badge&logo=tryhackme)](https://tryhackme.com/p/Mr.z3ro)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/tofazzel-hossen-topu-862806424)
[![SecCrown](https://img.shields.io/badge/SecCrown-Co--founder-8B0000?style=for-the-badge)](https://seccrown.com/)

⭐ **If these notes help you, drop a star.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff2e2e,50:8B0000,100:0d0d0d&height=120&section=footer" width="100%" alt=""/>

</div>
