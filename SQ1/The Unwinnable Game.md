
<div align="center">

# ❄️ SQ1 — The Unwinnable Game

### *Cypher Creek has been held to ransom for five years. The game was never meant to be won — fairly.*

![Platform](https://img.shields.io/badge/Platform-TryHackMe-C11111?style=for-the-badge&logo=tryhackme&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Hard-ff2e2e?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Web_%2B_Linux_PrivEsc-8B0000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed_✓-2E7D32?style=for-the-badge)

</div>

---

## 📌 Overview

**SQ1: The Unwinnable Game** is a multi-stage box that chains a client-side trust bug all the way to `root`:

| # | Skill tested |
|:-:|---|
| 1 | Client-side trust issues |
| 2 | Cryptographic (HMAC) verification weaknesses |
| 3 | OS command injection |
| 4 | Credential discovery |
| 5 | Lateral movement |
| 6 | Linux privilege escalation |

> 🎯 **Objective:** Exploit the application → gain an initial foothold → move laterally to another user → escalate to `root`.

### 🔗 Attack Chain

```mermaid
flowchart TD
    A["🔍 Client-side JS Analysis"] --> B["🔑 HMAC Secret Disclosure"]
    B --> C["🎮 Score Forgery"]
    C --> D["🗄️ Vault Access"]
    D --> E["💉 OS Command Injection"]
    E --> F["🐚 Reverse Shell"]
    F --> G["🔐 Credential Discovery"]
    G --> H["👤 Operator Account"]
    H --> I["⚙️ Maintenance Runner Abuse"]
    I --> J["👑 Root Access"]

    classDef node fill:#1a1a1a,stroke:#ff2e2e,stroke-width:2px,color:#ffffff
    class A,B,C,D,E,F,G,H,I,J node
```

---

## 1️⃣ Initial Reconnaissance

Set the target variables:

```bash
export TARGET="10.81.168.32"
export PORT="31337"
```

Confirm the web application is reachable, then inspect the response:

```bash
curl -i http://$TARGET:$PORT/
```

---

## 2️⃣ Client-Side JavaScript Analysis

The application ships its game logic to the browser — including, as it turns out, more than it should.

```bash
curl -sS http://$TARGET:$PORT/static/game.js -o game.js
cat game.js
grep -niE 'hmac|secret|score|signature|vault|api' game.js
```

<div align="center">

### 🎯 Key Finding — Exposed HMAC Secret

```
yeti-loves-round-numbers
```

</div>

> 🧠 **Why it matters:** Client-side code is visible to every user. A secret embedded in JavaScript is not a secret — if the server trusts a signature built from it, anyone can forge that signature for their own data.

---

## 3️⃣ Forging the Game Score

| Detail | Value |
|---|---|
| Endpoint | `/api/score` |
| Weakness | HMAC signed with a client-exposed secret |
| Attack | Compute a valid signature for a forged score, submit it |

> ⚠️ **Security Lesson:** Server-side authorization must never depend on a secret distributed to client-side JavaScript.

✅ **Result:** Score forgery succeeds → the protected vault opens up.

---

## 4️⃣ Accessing the Vault

```
/vault
```

The vault exposes a recovery feature — and with it, the next vulnerability:

```
/api/recover
```

---

## 5️⃣ OS Command Injection → Foothold

The recovery feature feeds user input into a system command without sanitizing it first.

**Attacker-side listener:**

```bash
nc -lvnp 4444
```

**Callback address:**

```
192.168.135.2
```

✅ Reverse shell lands — initial foothold obtained.

```bash
# Stabilize the shell
python3 -c 'import pty; pty.spawn("/bin/bash")'

# Enumerate
whoami
id
hostname
uname -a
```

---

## 6️⃣ Credential Discovery

A file on disk gives away the game:

```
notes/keygen.py
```

<div align="center">

### 🎯 Key Finding — Deterministic Password Generation

*Every credential is produced by the same reusable recipe — meaning it can be reproduced, not just read.*

</div>

---

## 7️⃣ Lateral Movement → `operator`

Reproducing the keygen's logic hands over the `operator` account:

```bash
whoami
id
```

> ⚠️ **Security Lesson:** A deterministic credential-generation scheme is only as strong as its secrecy — once the algorithm leaks, every password it ever produced is compromised.

---

## 8️⃣ Privilege Escalation → `root`

The final piece: a **maintenance runner** executing with elevated rights. Abusing how it resolves or executes its target hands over full control.

```bash
whoami
# root

id
# uid=0(root) ...
```

<div align="center">

### 👑 Root access achieved.

</div>

---

## 🏁 Flags

<details>
<summary><b>Click to reveal</b> — solve it yourself first! 🙂</summary>
<br/>

```
THM{never_trust_a_}
THM{the_stream_gives}
THM{the_key_was_}
THM{same_recipe}
THM{the_yeti_tr}
```

</details>

---

## 📚 Lessons Learned

| # | Lesson |
|:-:|---|
| 1 | ❌ Never store sensitive secrets in client-side JavaScript |
| 2 | ❌ Never trust client-controlled scores or authorization data |
| 3 | ✅ Always perform cryptographic verification **server-side** |
| 4 | ❌ Never pass untrusted input directly into OS commands |
| 5 | ❌ Never use predictable/deterministic password generation |
| 6 | 🔒 Lock down privileged automation and maintenance scripts |
| 7 | 🛡️ Apply **least privilege** to every service account |

---

## 🧾 Conclusion

**SQ1: The Unwinnable Game** turned a small client-side scoring quirk into a full chain: **vault bypass → command injection → credential discovery → lateral movement → root.**

A reminder that the smallest trust assumption on the client can be the first domino.

<div align="center">

> **🏔️ Root access achieved. All five flags recovered.**

---

**Author:** Tofazzel Hossen Topu (`Mr z3ro` / `xpl01t_z3r0`)
**Role:** Co-Founder & COO, CFO — [SecCrown](https://seccrown.com/)
**Platform:** TryHackMe · **Category:** CTF · Web Exploitation · Privilege Escalation

</div>
