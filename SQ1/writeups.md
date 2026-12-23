
# SQ1 — The Unwinnable Game

> **Platform:** TryHackMe  
> **Room:** SQ1 – The Unwinnable Game  
> **Difficulty:** Hard  
> **Category:** Web Exploitation · Linux Privilege Escalation  
> **Status:** ✅ Completed

---

## 📌 Overview

**SQ1: The Unwinnable Game** is a multi-stage security challenge that covers:

- Client-side trust issues
- Cryptographic verification weaknesses
- OS command injection
- Credential discovery
- Lateral movement
- Linux privilege escalation

**Objective:** Exploit the application → gain an initial foothold → move laterally to another user → escalate to `root`.

### 🔗 Attack Chain

```
Client-side JavaScript Analysis
        │
        ▼
HMAC Secret Disclosure
        │
        ▼
Score Forgery
        │
        ▼
Vault Access
        │
        ▼
OS Command Injection
        │
        ▼
Reverse Shell
        │
        ▼
Credential Discovery
        │
        ▼
Operator Account
        │
        ▼
Maintenance Runner Abuse
        │
        ▼
Root Access
```

---

## 1️⃣ Initial Reconnaissance

Set up the target variables:

```bash
export TARGET="10.81.168.32"
export PORT="31337"
```

Verify the web application is reachable:

```bash
curl -i http://$TARGET:$PORT/
```

Inspect the application source and available resources.

---

## 2️⃣ Client-Side JavaScript Analysis

The application exposes its game logic on the client side.

Download the JavaScript file:

```bash
curl -sS http://$TARGET:$PORT/static/game.js -o game.js
```

Inspect the contents:

```bash
cat game.js
```

Search for cryptographic functions and scoring logic:

```bash
grep -niE 'hmac|secret|score|signature|vault|api' game.js
```

### 🎯 Key Finding — Exposed HMAC Secret

```
yeti-loves-round-numbers
```

### 🧠 Why is this a vulnerability?

Client-side code is fully accessible to any user. Secrets embedded in JavaScript **cannot** be treated as confidential.

If the server trusts a signature generated using that exposed secret, an attacker can forge a valid signature for manipulated data.

---

## 3️⃣ Forging the Game Score

The goal here is to abuse the leaked HMAC secret and manipulate the score verification mechanism.

**Relevant endpoint:**

```
/api/score
```

**Attack:** Generate a valid HMAC signature for a forged score and submit it to the server.

> ⚠️ **Security Lesson:** Server-side authorization must **never** depend on secrets distributed to client-side JavaScript.

✅ Successful score forgery → access to the protected vault.

---

## 4️⃣ Accessing the Vault

After bypassing the score verification, access the vault:

```
/vault
```

The vault exposes functionality that leads to another vulnerability.

**Relevant API endpoint:**

```
/api/recover
```

---

## 5️⃣ OS Command Injection

The recovery functionality contains an **OS command injection** vulnerability.

User-controlled input is processed in an unsafe manner, allowing arbitrary OS commands to be executed through the web application.

### 🎧 Prepare the listener (attacker machine)

```bash
nc -lvnp 4444
```

Callback address used:

```
192.168.135.2
```

✅ Reverse shell connection established — initial foothold obtained.

### 🔧 Upgrade the shell

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

### 🔍 Enumerate the system

```bash
whoami
id
hostname
uname -a
```

---

## 6️⃣ Credential Discovery

Goal: identify credentials and investigate available files.

**Key file discovered:**

```
notes/keygen.py
```

This script contained the **deterministic password-generation logic**.

### 🎯 Key Finding

Passwords are predictable because the **same generation recipe** is reused every time.

---

## 7️⃣ Lateral Movement — `operator`

Using the discovered password-generation logic, the `operator` account becomes accessible.

Verify the new context:

```bash
whoami
id
```

> ⚠️ **Security Lesson:** Predictable credential-generation mechanisms are dangerous.

---

## 8️⃣ Privilege Escalation — Root

The final stage involves investigating the **maintenance runner**.

This runner provides the privilege-escalation opportunity — abusing its execution behavior yields elevated privileges.

After successful exploitation, verify root access:

```bash
whoami
# root

id
# uid=0(root) ...
```

---

## 🏁 Flags

```
THM{never_trust_a_}
THM{the_stream_gives}
THM{the_key_was_}
THM{same_recipe}
THM{the_yeti_tr}
```

---

## 📚 Lessons Learned

1. ❌ Never store sensitive secrets in client-side JavaScript.
2. ❌ Never trust client-controlled scores or authorization data.
3. ✅ Always perform cryptographic verification **server-side**.
4. ❌ Never pass untrusted input directly into OS commands.
5. ❌ Never use predictable password-generation mechanisms.
6. 🔒 Protect privileged automation and maintenance scripts.
7. 🛡️ Apply **least-privilege** to service accounts.

---

## 🧾 Conclusion

**SQ1: The Unwinnable Game** was an excellent multi-stage challenge combining **web exploitation** and **Linux privilege escalation**.

The most interesting part: a seemingly simple client-side game mechanic led all the way to **server compromise → credential discovery → lateral movement → root access**.

> **Root access achieved. All five flags recovered.**

---

**Author:** —  Tofazzel Hossen Topu
**Role:** Co-Founder, Security Crown (SecCrown)  
**Platform:** TryHackMe  
**Category:** CTF · Web Exploitation · Privilege Escalation
