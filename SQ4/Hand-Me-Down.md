
<div align="center">

# 🖥️ SQ4 — Hand-Me-Down

### *A licence key in a crash dump, a debug switch, and a handle that was never meant to be shared.*

![Platform](https://img.shields.io/badge/Platform-TryHackMe-C11111?style=for-the-badge&logo=tryhackme&logoColor=white)
![Category](https://img.shields.io/badge/Category-Windows_Internals_%2B_PrivEsc-8B0000?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-Windows_Jump_Box_(RDP)-2D2D2D?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Investigation_Documented_⏳-ffb300?style=for-the-badge)

</div>

> ⚠️ **Honesty note:** This write-up documents a strong, identified privilege-escalation path. The final PoC execution, SYSTEM shell, and root flag were **not preserved** in the original session notes and are marked **pending** rather than presented as confirmed. Nothing below is guessed or backfilled — see the [Completion Checklist](#-completion-checklist).

---

## 📌 Overview

**Hand-Me-Down** is a Windows privilege-escalation challenge built around **crash-dump analysis**, **service/application investigation**, **process handles**, and **parent-process manipulation**.

The investigation traces a value exposed in a crash dump to a debugging feature that reveals a process handle inherited from a privileged parent — a reminder that **Windows handles can carry more power than the process holding them appears to have.**

### 🔗 Investigation Path

```mermaid
flowchart TD
    A["🔑 RDP — Standard User"] --> B["💥 Crash Dump Analysis"]
    B --> C["🏷️ Licence-Key Indicator Identified"]
    C --> D["⚙️ Windows Service Investigation<br/>TimberlineDHS"]
    D --> E["📂 Writable Logs Directory"]
    E --> F["🐞 Debug Mode:<br/>TimberlineHealthTray.exe /debug"]
    F --> G["🔗 Inherited Handle Identified"]
    G --> H["🧬 Handle Duplication /<br/>Parent-Process Investigation"]
    H --> I["👑 SYSTEM Verification<br/>(pending)"]

    classDef node fill:#1a1a1a,stroke:#ff2e2e,stroke-width:2px,color:#ffffff
    classDef pending fill:#2a1a00,stroke:#ffb300,stroke-width:2px,color:#ffb300,stroke-dasharray: 5 5
    class A,B,C,D,E,F,G,H node
    class I pending
```

---

## 1️⃣ Initial Environment Enumeration

Access is a standard-user RDP session on an isolated Windows jump box, pre-loaded with **WinDbg**, **Sysinternals**, **System Informer**, and the usual Windows CLI debugging/admin tools.

Establish the baseline security context first:

```cmd
whoami
whoami /priv
hostname
```

---

## 2️⃣ Crash Dump Analysis — Licence Key Recovery

Crash dumps can retain strings from application memory — including configuration values that were never meant to leave RAM. Sysinternals `strings64.exe` pulls them out for offline review.

```cmd
strings64.exe -n 6 -u memory.dmp > dump_strings.txt
findstr /i "TDHA LICENCE KEY" dump_strings.txt
```

<div align="center">

### 🎯 Indicator Identified

```
TDHA_LICENCE_KEY
```

</div>

> ⏳ **Pending:** The identifier was recovered, but the exact licence-key *value* wasn't preserved in the original notes. Re-extracting the dump strings and copying the verified value is the one thing left to close out this stage.

---

## 3️⃣ Windows Service Investigation

Enumerate installed services, then zero in on the Timberline Health application:

```cmd
sc query state= all
sc qc TimberlineDHS
```

<div align="center">

| Property | Finding |
|---|:--:|
| Service name | `TimberlineDHS` |
| Associated DLL | `TimberlineHealthCore.dll` |

</div>

This narrowed the investigation to the Timberline Health components and their on-disk architecture.

---

## 4️⃣ Writable Logs Directory

Further poking around surfaced a **writable logs directory** — and creating a file inside it changed how the application behaved:

```
TDHADEBUG.log
```

Its presence toggled the tray application's debug behavior, which became the next thread to pull.

> ⏳ **Pending:** Full path and exact file-creation command weren't captured in the session notes — worth recording if the dump is revisited.

---

## 5️⃣ Debug Mode and Process Investigation

Launching the tray app with the debug flag:

```
TimberlineHealthTray.exe /debug
```

...and inspecting it live in **System Informer** turned up a telling parent-child relationship:

<div align="center">

| Property | Observed value |
|---|:--:|
| Process | `TimberlineHealthTray.exe` |
| PID | `4064` |
| Parent PID | `2420` |
| Parent process | `svchost.exe` |
| Argument | `/debug` |

</div>

> 🧠 A parent PID is useful context, but on its own it's not proof the child runs with the parent's token — that distinction matters for what follows.

---

## 6️⃣ Inherited Handle Analysis

A **Windows handle** is a reference to a kernel-managed object — process, thread, file, or other resource. A child process can inherit handles from its parent when they're marked inheritable, and what it can *do* with that handle depends entirely on the access rights attached to it.

**Via System Informer:**

1. Locate `TimberlineHealthTray.exe`
2. Open its process properties → **Handles** tab
3. Find the handle referencing parent `svchost.exe`
4. Inspect its type and granted access rights

<div align="center">

### 🎯 Central Finding

```
Parent PID:      2420
Parent process:  svchost.exe
Handle value:    0x300
Recorded access: Full Control
```

</div>

> ⚠️ **Why this matters:** An inherited handle can outclass the holding process's own privilege level. A low-privileged process holding a powerful handle to a high-privileged process may be able to act far outside its apparent scope — the real impact hinges on the exact rights, object type, and Windows protections in play. *(The precise access mask behind "Full Control" should be re-confirmed from the original tool output before being treated as gospel.)*

---

## 7️⃣ Handle Duplication & Parent-Process Manipulation

The identified next stage, at a high level:

1. Identify a usable handle to the privileged parent process
2. Duplicate or otherwise reuse it where permitted
3. Supply a parent-process handle during process creation
4. Determine which security token the newly spawned process actually receives

> 🧠 **Important distinction:** Parent-process manipulation does **not** automatically hand over SYSTEM. A process's *displayed* parent and its *security token* are separate things — the real outcome depends on the creation mechanism, token selection, access rights, and Windows's own security checks.

> ⏳ **Pending:** The original PoC source and execution output weren't preserved. This stage is recorded as the **identified exploitation path**, not a confirmed SYSTEM compromise.

---

## 8️⃣ SYSTEM Verification

Once the exploitation stage runs, the effective context should be confirmed directly from the resulting shell:

```cmd
whoami
whoami /all
```

Expected identity for a successful result:

```
nt authority\system
```

Final objective — the root flag:

```
C:\Users\Administrator\Desktop\root.txt
```

### ✅ Completion Checklist

- [x] Initial RDP environment inspected
- [x] Crash dump strings extracted, licence-key indicator identified
- [x] `TimberlineDHS` service investigated
- [x] Writable logs behavior investigated
- [x] Tray application debug process identified
- [x] Inherited handle to the parent process identified
- [ ] Exact recovered licence-key value recorded
- [ ] Handle-duplication / process-creation PoC execution verified
- [ ] SYSTEM identity confirmed with `whoami`
- [ ] Root flag retrieved and recorded

<div align="center">

**Final status: SYSTEM access and root-flag retrieval pending verification.**

</div>

---

## 📚 Key Takeaways

| # | Lesson |
|:-:|---|
| 1 | 💥 Crash dumps can expose sensitive data left behind in process memory |
| 2 | ⚙️ Service enumeration reveals an application's underlying architecture |
| 3 | 📂 Writable application directories can quietly open new attack paths |
| 4 | 🔗 Processes can inherit handles — sometimes to far more privileged objects |
| 5 | 🔑 A handle's access rights, not its existence, determine its real impact |
| 6 | 👤 Parent-process identity ≠ token identity — don't conflate the two |
| 7 | ✅ Verify privilege escalation with `whoami` / `whoami /all`, never by process-tree appearance alone |

---

## 🧾 Conclusion

**SQ4: Hand-Me-Down** shows how application debug behavior and Windows handle inheritance can combine into a serious privilege-escalation path. The trail ran from crash-dump inspection and service enumeration, through writable-log behavior and tray-process analysis, to an inherited handle with recorded `Full Control` access over a privileged `svchost.exe` process.

The most important discipline here isn't the exploit chain — it's **not overstating it**. An identified path is not a verified compromise until a SYSTEM shell and the root flag are actually in hand.

<div align="center">

> **⏳ Exploitation path identified. SYSTEM shell and root flag: pending verification.**

---

**Author:** Tofazzel Hossen Topu (`Mr z3ro` / `xpl01t_z3r0`)
**Role:** Co-Founder & COO, CFO — [SecCrown](https://seccrown.com/)
**Platform:** TryHackMe · **Category:** Windows Privilege Escalation

</div>
