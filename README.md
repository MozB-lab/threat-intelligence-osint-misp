# Threat Intelligence Platform — OSINT & MISP-Aligned IOC Aggregation

A hands-on threat intelligence project simulating the core workflow of an entry-level threat intelligence analyst — from raw OSINT collection through structured analysis, formal reporting, and proactive threat hunting.

## Overview

This project used only free, publicly available platforms — VirusTotal, AlienVault OTX, and the MITRE ATT&CK framework — to research, register, and analyze real-world cyber threats. Over the course of the project, 24 threats were researched, 8 Indicators of Compromise (IOCs) were formally registered, five threats were subjected to in-depth analysis, three formal Threat Intelligence Reports (TIRs) were produced, and two threat hunting exercises were executed against live infrastructure.

All threat data referenced was sourced from publicly available threat intelligence feeds for research and educational purposes. No proprietary or client data is included.

## Why This Matters

Organizations cannot defend against threats they do not know exist — by the time an attack becomes visible, it has often already succeeded. This project demonstrates that actionable threat intelligence is not the exclusive domain of large security teams or expensive tooling: within a single research session, live Critical-severity threats affecting real organizations and individuals were identified using only free public platforms.

## Project Workflow

The project was structured across five sequential phases:

1. **Threat Data Collection** — OSINT gathering from VirusTotal and AlienVault OTX
2. **Data Organization & IOC Management** — structured IOC register with type/severity classification
3. **Threat Analysis & Risk Assessment** — MITRE ATT&CK technique mapping and risk prioritization
4. **Threat Intelligence Report Writing** — three formal TIRs for the highest-priority threats
5. **Threat Hunting** — proactive, multi-layer investigation for signs of compromise

## Key Results

- **24 threats researched** across five AlienVault OTX pulses (banking phishing, government impersonation, payment fraud, crypto scams, and malicious IP infrastructure)
- **8 IOCs formally registered** — spanning domains, IP addresses, URLs, and a file hash
- **2 Critical-severity threats confirmed live**, including a coordinated five-domain Lloyds Bank phishing campaign and an Indian Income Tax Department impersonation site
- **3 formal Threat Intelligence Reports (TIR-001 to TIR-003)** with full attack-vector breakdowns, severity assessments, and remediation recommendations
- **MITRE ATT&CK mapping** applied across all analyzed threats, with T1566 (Phishing) as the dominant technique
- **2 threat hunts conducted**, including one that surfaced an outbound DNS query to a live phishing domain — evidence that a threat had already reached a monitored environment before defenses caught up

## Tools & Platforms

| Category | Tool/Platform |
|---|---|
| Threat intelligence feeds | VirusTotal, AlienVault OTX |
| Technique mapping | MITRE ATT&CK Framework |
| IOC & data management | Microsoft Excel |
| Reporting | Microsoft Word |

## Repository Contents

- [`FINDINGS.md`](./FINDINGS.md) — Summary of key intelligence findings, IOC breakdown, and threat hunt outcomes
- [`MITRE-ATTACK-MAPPING.md`](./MITRE-ATTACK-MAPPING.md) — Technique-level mapping of analyzed threats to the MITRE ATT&CK framework
- Full technical report *(available on request / linked separately)* — complete methodology, threat records, TIRs, risk matrix, and screenshot evidence

## Recommendations Arising From This Project

1. Implement continuous phishing awareness training — the highest-return security investment given phishing's dominance across all threats identified.
2. Subscribe to free threat intelligence feeds (e.g., AlienVault OTX) and act on them promptly — assign clear ownership for blocklisting newly identified malicious infrastructure within hours of publication.
3. Establish a clear incident reporting and escalation process — proactive threat hunting showed that threats can reach internal systems before defenses are updated.

## About

This project was completed as part of an ongoing SOC/Threat Intelligence portfolio by Moses Isemin (MozB-lab), an aspiring SOC Tier 1 / Cybersecurity Analyst.

**Connect:** (https://github.com/MozB-lab) | (https://www.linkedin.com/in/moses-isemin/)
