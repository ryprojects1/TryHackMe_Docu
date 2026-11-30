# Unified Kill Chain (UKC) Notes

Notes on kill chains, threat modelling, and the phases of the Unified Kill Chain, mapped to MITRE ATT&CK tactics.

## Table of Contents

- [What is a Kill Chain?](#what-is-a-kill-chain)
- [Threat Modelling](#threat-modelling)
- [Why the UKC?](#why-the-ukc)
- [UKC Overview](#ukc-overview)
- [Phase 1: In (Initial Foothold)](#phase-1-in-initial-foothold)
- [Phase 2: Through (Network Propagation)](#phase-2-through-network-propagation)
- [Phase 3: Out (Action on Objectives)](#phase-3-out-action-on-objectives)

---

## What is a Kill Chain?

A **"Kill Chain"** describes the methodology/path attackers (hackers, APTs) use to approach and intrude on a target.

## Threat Modelling

Threat modelling is about **identifying risk**. It boils down to:

1. **Identify** what systems and applications need securing and what function they serve.
   - Is the system critical to normal operations?
   - Does it hold sensitive info like payment details or addresses?
2. **Assess** what vulnerabilities and weaknesses they may have and how they could be exploited.
3. **Plan** actions to secure them against the vulnerabilities found.
4. **Put policies in place** to stop these vulnerabilities happening again where possible (e.g. an SDLC for an application, or phishing awareness training for employees).

---

## Why the UKC?

| Benefits of the UKC | How other frameworks compare |
|---|---|
| **Modern**: released in 2017, updated in 2022 | Some, like MITRE's, were released in 2013 when the landscape was very different |
| **Extremely detailed**: 18 phases | Others often have only a handful of phases |
| **Covers an entire attack**: recon, exploitation, post-exploitation, and the attacker's motivation | Others cover a limited set of phases |
| **Realistic**: stages often re-occur (e.g. after exploiting a machine, the attacker does recon again to pivot) | Others don't account for attackers going back and forth between phases |

---

## UKC Overview

The UKC groups its phases into three big stages. Attackers loop back through phases as they move deeper into a network.

```mermaid
flowchart LR
    A[IN<br/>Initial Foothold] --> B[THROUGH<br/>Network Propagation]
    B --> C[OUT<br/>Action on Objectives]
    B -. new system, repeat .-> A
```

| Stage | Phases (MITRE tactic) |
|---|---|
| **In** | Reconnaissance (TA0043), Weaponization, Social Engineering (TA0001), Exploitation (TA0002), Persistence (TA0003), Defence Evasion (TA0005), Command & Control (TA0011), Pivoting (TA0008) |
| **Through** | Pivoting (TA0008), Discovery (TA0007), Privilege Escalation (TA0004), Execution (TA0002), Credential Access (TA0006), Lateral Movement (TA0008) |
| **Out** | Collection (TA0009), Exfiltration (TA0010), Impact (TA0040), Objectives |

---

## Phase 1: In (Initial Foothold)

### Reconnaissance (MITRE Tactic TA0043)

Techniques an adversary uses to **gather information** about their target, through **passive and active** recon. This info is used all through the later stages (e.g. initial foothold).

Info gathered can include:

- **Systems and services** running on the target (useful for weaponisation and exploitation)
- **Contact/employee lists** for impersonation, social engineering, or phishing
- **Potential credentials** for later stages like pivoting or initial access
- **Network topology** and other networked systems that could be pivoted to

### Weaponization (MITRE Tactic TA0001)

The adversary **sets up the infrastructure** needed for the attack. For example:

- A **command and control (C2) server**
- A system that can **catch reverse shells** and **deliver payloads**

> [!NOTE]
> In the current MITRE ATT&CK framework, TA0001 is *Initial Access*. Setting up attack infrastructure lines up more closely with **Resource Development (TA0042)**. I've kept TA0001 here as it was in the original material.

### Social Engineering (MITRE Tactic TA0001)

Techniques to **manipulate employees** into doing things that help the attack. For example:

- Getting a user to **open a malicious attachment** in a phishing email
- **Impersonating a web page** so the user enters their credentials
- **Calling or visiting** the target and impersonating someone:
  - Pretending to be a user to request a password reset
  - Pretending to be a utility engineer to get into areas of a site they couldn't before

### Exploitation (MITRE Tactic TA0002)

How an attacker **takes advantage of weaknesses or vulnerabilities**. The UKC defines Exploitation as **abuse of vulnerabilities to perform code execution**. For example:

- Uploading and executing a **reverse shell** to a web application
- **Interfering with an automated script** on the system to execute code
- Abusing a **web application vulnerability** to execute code on the system it runs on

### Persistence (MITRE Tactic TA0003)

Short and simple: techniques used to **maintain access** to a system after the initial foothold. For example:

- Creating a **service** on the target that lets the attacker regain access
- Adding the target to a **C2 server** so commands can be run remotely at any time
- Leaving **backdoors** that trigger on certain actions (e.g. a reverse shell that runs when a sysadmin logs in)

### Defence Evasion (MITRE Tactic TA0005)

One of the **more valuable** phases. It covers how an adversary **evades defensive measures**, such as:

- Web application firewalls (WAFs)
- Network firewalls
- Anti-virus on the target machine
- Intrusion detection systems (IDS)

This phase is valuable when analysing an attack because it helps form a **response** and, even better, shows the defensive team **how to improve their defences** in future.

### Command & Control (MITRE Tactic TA0011)

Builds on the **Weaponization** stage to **establish communications** between the adversary and the target system, so they can carry out their objectives. With C2, the adversary can:

- **Execute commands**
- **Steal** data, credentials, and other information
- Use the controlled server to **pivot** to other systems on the network

### Pivoting (MITRE Tactic TA0008)

The technique an adversary uses to **reach other systems in a network that aren't otherwise accessible** (e.g. not exposed to the internet). Many internal systems aren't directly reachable, and they often hold valuable data or have weaker security.

**Example:** an adversary compromises a **publicly accessible web server**, then uses it to attack other systems on the same internal network that aren't reachable from the internet.

---

## Phase 2: Through (Network Propagation)

### Pivoting (MITRE Tactic TA0008)

Once the attacker has access to the system, they use it as:

- Their **staging site**
- A **tunnel** between their command operations and the victim's network
- The **distribution point** for malware and backdoors in later stages

### Discovery (MITRE Tactic TA0007)

The adversary **uncovers information about the system and its network**, building a knowledge base from:

- Active user accounts and the permissions granted
- Applications and software in use
- Web browser activity
- Files, directories, and network shares
- System configurations

### Privilege Escalation (MITRE Tactic TA0004)

After gathering knowledge, the adversary tries to **gain higher permissions** on the pivot system, using vulnerable accounts and misconfigurations. Target levels:

- **SYSTEM / ROOT**
- **Local Administrator**
- A user account with **admin-like access**
- A user account with **specific access or functions**

### Execution (MITRE Tactic TA0002)

The adversary **deploys malicious code** using the pivot system as the host. Things like:

- Remote trojans
- C2 scripts
- Malicious links
- Scheduled tasks

These keep a **recurring presence** on the system and maintain persistence.

### Credential Access (MITRE Tactic TA0006)

Works hand in hand with Privilege Escalation. The adversary tries to **steal account names and passwords** through methods like:

- **Keylogging**
- **Credential dumping**

Using legitimate credentials makes them **harder to detect**.

### Lateral Movement (MITRE Tactic TA0008)

With credentials and elevated privileges, the adversary **moves through the network**, jumping onto other targeted systems to reach their primary objective. **The stealthier the technique, the better.**

---

## Phase 3: Out (Action on Objectives)

The **"Out"** stage wraps up the attack. The adversary now has access to **critical assets** and can carry out their goals, usually aimed at compromising the **CIA triad** (Confidentiality, Integrity, Availability).

### Collection (MITRE Tactic TA0009)

The adversary **gathers all the valuable data** they've been hunting for. This compromises **confidentiality** and leads into Exfiltration.

Main target sources: **drives, browsers, audio, video, and email**.

### Exfiltration (MITRE Tactic TA0010)

The adversary **steals the data**, packaging it with **encryption and compression** to avoid detection. The **C2 channel and tunnel** set up earlier come in handy here.

### Impact (MITRE Tactic TA0040)

If the goal is to compromise **integrity and availability**, the adversary will **manipulate, interrupt, or destroy** assets to disrupt business and operations. This may involve:

- Removing account access
- Disk wipes
- Data encryption (e.g. **ransomware**)
- Defacement
- Denial of Service (**DoS**) attacks

### Objectives

With full power and access, the adversary goes for their **strategic goal**. For example:

| Motivation | What they might do |
|---|---|
| **Financial** | Encrypt files and systems with ransomware and demand payment |
| **Reputational damage** | Leak private and confidential information to the public |
