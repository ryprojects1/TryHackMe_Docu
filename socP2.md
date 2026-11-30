# SIEM & SOAR Notes

Notes on Splunk, the Elastic Stack (ELK), and SOAR: what each component does and how they fit together in a SOC.

## Table of Contents

- [Splunk](#splunk)
  - [Forwarder](#1-splunk-forwarder)
  - [Indexer](#2-splunk-indexer)
  - [Search Head](#3-search-head)
- [Elastic Stack (ELK)](#elastic-stack-elk)
  - [Elasticsearch](#1-elasticsearch)
  - [Logstash](#2-logstash)
  - [Beats](#3-beats)
  - [Kibana](#4-kibana)
  - [How ELK Fits Together](#how-elk-fits-together)
- [Challenges Faced by SOCs](#challenges-faced-by-socs)
- [SOAR](#soar)
  - [Orchestration](#1-orchestration)
  - [Automation](#2-automation)
  - [Response](#3-response)
- [Playbooks](#playbooks)
  - [Phishing Playbook](#phishing-playbook)
  - [CVE Patching Playbook](#cve-patching-playbook)

---

## Splunk

Splunk has three main components: **Forwarder**, **Indexer**, and **Search Head**. These work together to help us search and analyse data.

```mermaid
flowchart LR
    A[Endpoints<br/>+ Forwarders] -->|send data| B[Indexer]
    B -->|field-value events| C[Search Head]
    C -->|SPL search request| B
```

### 1. Splunk Forwarder

A lightweight agent installed on the endpoint you want to monitor. Its main job is to **collect data and send it to the Splunk instance**. It uses very few resources, so it doesn't affect the endpoint's performance.

Some key data sources:

| Source | Data generated |
|---|---|
| Web server | Web traffic |
| Windows machine | Windows Event Logs, PowerShell, Sysmon |
| Linux host | Host-centric logs |
| Database | DB connection requests, responses, and errors |

### 2. Splunk Indexer

The Indexer does the **main processing** of the data it receives from forwarders. It:

- Parses and normalises the data into **field-value pairs**
- Categorises it
- Stores the results as **events**

This makes the processed data easy to search and analyse.

### 3. Search Head

The Search Head is the place within the **Search & Reporting App** where users search the indexed logs.

- Searches are written in **SPL (Search Processing Language)**, a powerful query language for indexed data.
- When a user runs a search, the request goes to the **indexer**, and the relevant events come back as field-value pairs.

#### The Splunk Bar

| Option | What it does |
|---|---|
| **Messages** | View system-level notifications and messages |
| **Settings** | Configure Splunk instance settings |
| **Activity** | Review the progress of search jobs and processes |
| **Help** | View tutorials and documentation |
| **Find** | Search across the App |

---

## Elastic Stack (ELK)

ELK was originally built to **store, search, and visualise large amounts of data**. Organisations used it to monitor application performance and search large datasets. Over time its features made it popular in security operations too, and now many SOC teams use ELK almost as a SIEM.

### 1. Elasticsearch

A **full-text search and analytics engine** for JSON-formatted documents.

- Stores, analyses, and correlates data
- Supports a **RESTful API** for interacting with it

### 2. Logstash

A **data processing engine**. It takes data from different sources, filters or normalises it, then sends it to a destination (Kibana, a listening port, etc.).

A Logstash config file has three parts:

| Part | Purpose |
|---|---|
| **Input** | Where the data is ingested from (the source) |
| **Filter** | Filter options to normalise the ingested logs |
| **Output** | Where the filtered data is sent: a listening port, Kibana, Elasticsearch, or a file |

Example skeleton:

```conf
input {
  # where the data comes from
}

filter {
  # how to parse / normalise it
}

output {
  # where to send it
}
```

### 3. Beats

**Host-based agents** (data shippers) that ship data from endpoints to Elasticsearch. Each Beat is **single-purpose** and sends one specific type of data.

Examples:
- **Winlogbeat** collects Windows event logs
- **Packetbeat** collects network traffic flows

### 4. Kibana

A **web-based data visualisation tool** that works with Elasticsearch to analyse, investigate, and visualise data streams in real time. You can build multiple visualisations and dashboards for better visibility.

### How ELK Fits Together

```mermaid
flowchart LR
    A[Beats<br/>Winlogbeat, Packetbeat...] --> B[Logstash<br/>parse / normalise]
    P[Ports / Files] --> B
    B --> C[Elasticsearch<br/>store & search]
    C --> D[Kibana<br/>visualise]
```

| Component | Role |
|---|---|
| **Beats** | Collect data from multiple agents |
| **Logstash** | Collects data from Beats, ports, or files, parses it into field-value pairs, and stores it in Elasticsearch |
| **Elasticsearch** | Acts as the database used to search and analyse data |
| **Kibana** | Displays and visualises the data (visualisations, time charts, infographics, etc.) |

---

## Challenges Faced by SOCs

| Challenge | Description |
|---|---|
| **Alert Fatigue** | Lots of security tools trigger lots of alerts. Many are false positives or not enough to investigate, so analysts get overwhelmed and can miss serious events. |
| **Too Many Disconnected Tools** | Tools are often deployed without integration. E.g. firewall logs and rules are handled separately from endpoint security logs, leading to tool overload. |
| **Manual Processes** | Investigation procedures often aren't documented and rely on "tribal knowledge" from experienced analysts. This slows investigations and increases response times. |
| **Talent Shortage** | Hard to recruit and grow teams fast enough for the threat landscape. Combined with alert overload, analysts get stretched thin, work less efficiently, and response times grow, giving attackers more time. |

---

## SOAR

**Security Orchestration, Automation, and Response (SOAR)** is a tool that **unifies all the security tools used in a SOC**.

- Analysts don't need to jump between SIEM, EDR, firewall, and other tools. They can operate all of them from a **single SOAR interface**.
- It also provides **ticketing and case management**, so incidents can be documented, tracked, and resolved in a structured way.

### 1. Orchestration

Traditionally, an analyst switches between multiple tools during an investigation. For example, during a **VPN brute force** alert:

1. **SIEM** to check if the user normally logs in from that IP
2. **Threat Intelligence (TI)** platforms to check the IP's reputation
3. **IAM** tool to disable the user if any attempt succeeded
4. **Ticketing system** to open and track the incident

All that switching slows things down. **Orchestration** fixes this by connecting tools from different vendors inside the SOAR. It defines workflows for investigating different alert types, called **Playbooks**: predefined steps telling the SOAR how to investigate an alert.

### 2. Automation

The playbooks from Orchestration can be **automated**, meaning no more manual clicks. SOAR follows the playbook itself.

VPN brute force playbook, automated:

```mermaid
flowchart TD
    A[SOAR receives alert from SIEM] --> B[Query SIEM for user's historical logins]
    B --> C[Check IP reputation via TI platforms]
    C --> D{IP malicious?}
    D -- Yes --> E[Disable user in IAM]
    D -- No --> F[Open ticket with all details]
    E --> F
```

This saves a huge amount of time. Analysts can handle hundreds of alerts without burning out.

### 3. Response

SOAR lets you **take actions across different tools from one interface**, and can automate those responses too. E.g. for VPN brute force it can:

- Block the IP on the **firewall**
- Disable the user in **IAM**
- Open a **ticket** with all the details

> [!NOTE]
> Together, Orchestration, Automation, and Response tackle the major SOC challenges: less alert fatigue, most processes automated, and all tools connected for coordination.

---

## Playbooks

### Phishing Playbook

Phishing is still the **most common attack vector** in breaches. Investigating phishing emails is time-consuming and manual (analysing attachments and URLs, checking TI platforms). SOAR can run these tasks in the background via a playbook while other investigations continue, and can perform **remediation** when a phishing email is confirmed.

**How to think about building it:** imagine you're training a junior analyst and drawing them a flow diagram. Starting from the alert *"Suspicious email received"*:

- Create a ticket
- Check if the email contains a URL or an attachment
  - If **neither**, just notify the users
  - If it **does**, the next steps depend on whether it's a URL or an attachment

That's a lot of *"if this happens, do this; else, do that"*, which is exactly how a playbook is made.

```mermaid
flowchart TD
    A[Alert: Suspicious email received] --> B[Create ticket]
    B --> C{Contains URL or attachment?}
    C -- No --> D[Notify users]
    C -- URL --> E[Check URL reputation via TI]
    C -- Attachment --> F[Analyse attachment / check hash via TI]
    E --> G{Malicious?}
    F --> G
    G -- Yes --> H[Remediate: block, quarantine, notify]
    G -- No --> D
    H --> I[Update & close ticket]
    D --> I
```

> [!TIP]
> The branches after "URL" and "Attachment" above are an example of how the flow could continue. Real playbooks vary by organisation.

### CVE Patching Playbook

A **CVE (Common Vulnerabilities and Exposures)** is a publicly disclosed vulnerability that's been assigned a CVE number. As part of vulnerability management, the SOC needs to:

1. Check whether newly released CVEs exist in their network
2. Patch them if they do

The problem: CVEs are released frequently, analysts have to constantly watch for new ones and remediation plans, and the backlog grows. Unapplied patches leave the environment more vulnerable and eat SOC time and resources.

The fix is a **CVE playbook inside the SOAR** (same idea as the phishing one). It:

- Analyses the CVE details
- Assesses its risk threshold
- Creates a patching ticket
- Tests the patch before it's pushed to production

```mermaid
flowchart TD
    A[New CVE published] --> B[Analyse CVE details]
    B --> C{Affects our environment?}
    C -- No --> Z[Log & close]
    C -- Yes --> D{Above risk threshold?}
    D -- No --> E[Schedule for routine patching]
    D -- Yes --> F[Create patching ticket]
    E --> F
    F --> G[Test patch in staging]
    G --> H{Test passed?}
    H -- Yes --> I[Deploy to production]
    H -- No --> J[Escalate / find workaround]
    I --> K[Close ticket]
```
