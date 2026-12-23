
<div align="center">

# 🎬 SQ2 — Box Office

### *A quiet little video hides a part of what you need. Look deep within.*

![Platform](https://img.shields.io/badge/Platform-TryHackMe-C11111?style=for-the-badge&logo=tryhackme&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-ffb300?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Forensics_%2B_Steganography-8B0000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Investigation_Documented-2E7D32?style=for-the-badge)

</div>

---

## 📌 Overview

**SQ2: Box Office** is a forensic investigation into a suspicious **MP4 file** that hides more than it plays.

> 🎯 **Objective:** Inspect the video file → identify embedded information → extract the hidden payload → investigate the recovered artifacts.

### 🔗 Investigation Flow

```mermaid
flowchart TD
    A["🎞️ File Triage<br/>file · exiftool · ffprobe"] --> B["📦 MP4 Atom Inspection"]
    B --> C["🚩 Suspicious Trailing 'free' Atom"]
    C --> D["✂️ Payload Extraction (dd)"]
    D --> E["🔬 Binary & Strings Analysis"]
    E --> F["📨 Embedded Message + ELF Binary"]
    F --> G["🧩 Candidate Codes + Windows Process Artifacts"]

    classDef node fill:#1a1a1a,stroke:#ff2e2e,stroke-width:2px,color:#ffffff
    class A,B,C,D,E,F,G node
```

---

## 1️⃣ Initial Investigation

List the available evidence:

```bash
ls -lah
```

Identify the file type:

```bash
file challenge-1794812965658.mp4
```

Inspect metadata and container structure:

```bash
exiftool challenge-1794812965658.mp4
ffprobe challenge-1794812965658.mp4
```

---

## 2️⃣ Inspecting the MP4 Structure

An MP4 file is built from **atoms** (a.k.a. *boxes*). Walking the box structure turned up an **unusual trailing `free` atom** — space that's normally unused, but makes a convenient hiding spot.

<div align="center">

### 🎯 Confirmed Findings

| Property | Value |
|:--|:--:|
| Atom offset | `9845895` |
| Atom size | `7487` bytes |
| Payload offset | `9845903` |
| Payload length | `7479` bytes |

</div>

> ⚠️ A `free` atom is supposed to be empty padding — not a payload delivery mechanism.

---

## 3️⃣ Extracting the Hidden Payload

Carve the payload out of the container with `dd`:

```bash
dd if=challenge-1794812965658.mp4 \
   of=hidden_payload.bin \
   bs=1 skip=9845903 count=7479 status=none
```

Verify and triage the carved file:

```bash
ls -lah hidden_payload.bin
file hidden_payload.bin
xxd -l 128 hidden_payload.bin
sha256sum hidden_payload.bin      # integrity / IOC
```

---

## 4️⃣ Investigating the Extracted Payload

```bash
# Pull printable strings
strings -a hidden_payload.bin

# Hunt for anything interesting
strings -a hidden_payload.bin | grep -iE 'flag|code|password|secret|yeti'

# Identify embedded file signatures
binwalk hidden_payload.bin
```

If an **ELF executable** turns up inside, inspect it directly:

```bash
readelf -h hidden_payload.bin
strings -a hidden_payload.bin
```

<div align="center">

### 🎯 Key Findings

**An embedded message** &nbsp;•&nbsp; **an ELF binary** &nbsp;•&nbsp; **candidate codes**

</div>

---

## 5️⃣ Candidate Code Investigation

Two candidate codes surfaced during analysis:

<details>
<summary><b>Click to reveal candidates</b></summary>
<br/>

```
BCD-FGHIJ
ADB-FCIDJ
```

</details>

The second candidate was submitted to TryHackMe and **rejected**.

> ⚠️ **Note:** Neither candidate has been confirmed as the final answer — treat both as leads, not conclusions.

---

## 6️⃣ Additional Forensic Investigation

A second artifact extended the trail:

```
TDHADEBUG.log
```

This log pointed the investigation toward Windows execution internals:

| Area examined | Why it matters |
|---|---|
| Process relationships | Reveals who spawned what |
| Inherited process handles | Can leak access across process boundaries |
| Parent-process spoofing | A common evasion / disguise technique |
| Process execution artifacts | Shows *how* a program actually ran |

---

## 📚 Lessons Learned

| # | Lesson |
|:-:|---|
| 1 | 🔍 Inspect media file structures — not everything is a normal video |
| 2 | 📦 Understand MP4 atoms/boxes and their expected layout |
| 3 | 🚨 Watch for suspicious trailing data (e.g. unusual `free` atoms) |
| 4 | ✂️ Extract embedded payloads safely with `dd` |
| 5 | 🧪 Triage binaries with `file`, `xxd`, `strings`, `binwalk`, `readelf` |
| 6 | 💻 Investigate ELF executables for embedded content |
| 7 | 🪟 Examine Windows process relationships and execution artifacts |

---

## 🧾 Conclusion

**SQ2: Box Office** is a reminder that media files aren't automatically trustworthy. A closer look at the MP4 container surfaced an extra payload tucked inside a trailing `free` atom — and unpacking it opened a second stage of investigation spanning **embedded messages, binary analysis, and process execution artifacts**.

<div align="center">

> **🎥 Payload extracted. Investigation documented — candidate codes still unconfirmed.**

---

**Author:** Tofazzel Hossen Topu (`Mr z3ro` / `xpl01t_z3r0`)
**Role:** Co-Founder & COO, CFO — [SecCrown](https://seccrown.com/)
**Platform:** TryHackMe · **Category:** Digital Forensics · Steganography · Binary Analysis

</div>
