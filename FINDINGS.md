# Key Intelligence Findings

This document summarizes the core findings from the Threat Intelligence Platform project. Full methodology, threat records, and formal reports are detailed in the complete technical report.

## 1. Executive Summary

This project documents a structured threat intelligence exercise in which 24 threats were researched, 8 Indicators of Compromise (IOCs) were formally registered, five threats were subjected to in-depth analysis, three formal Threat Intelligence Reports (TIRs) were produced, and two threat hunting exercises were executed. The work simulated the core workflow of an entry-level threat intelligence analyst — progressing from raw OSINT collection through structured analysis, formal reporting, and proactive threat hunting — using only free public platforms: VirusTotal, AlienVault OTX, and the MITRE ATT&CK framework.

## 2. Key Findings

**Finding 1 — Phishing was the dominant threat category.**
Every AlienVault OTX pulse examined contained phishing-related IOCs, and four of the five threats selected for in-depth analysis were phishing campaigns, confirming social engineering as the most prevalent and consistently successful attack method observed.

**Finding 2 — Two Critical-severity threats were live and actively harvesting credentials.**
The Lloyds Bank coordinated phishing campaign and the Indian Income Tax government-impersonation site were both confirmed active at the time of research, not historical case studies.

**Finding 3 — Threat actors are systematically abusing trusted platforms to evade detection.**
Phishing infrastructure was found hosted on Vercel, Webflow, GitHub Pages, and IPFS — legitimate services with trusted reputations — making detection harder for tools that rely on domain reputation alone.

**Finding 4 — Coordinated, professional campaigns are operating at scale.**
The LTNA-Australia pulse revealed a single threat actor deploying five banking phishing domains simultaneously from an identical naming pattern, recognized across 57 related global threat intelligence pulses — evidence of organized criminal operations rather than opportunistic attacks.

**Finding 5 — Community-sourced intelligence filled critical gaps.**
Two of the most significant threats were discovered through X/Twitter threat-hunter posts published within hours of the infrastructure going live, demonstrating that community intelligence can surface threats faster than formal commercial feeds.

## 3. IOC Register Summary

Eight IOCs were formally registered and categorized:

| IOC Type | Count | Notes |
|---|---|---|
| Domain names | 3 | Most common type — nearly every phishing operation requires a domain |
| IP addresses | 2 | Includes bare-IP delivery used to resist domain takedown |
| URLs | 2 | Direct phishing/payment-fraud links |
| File hash | 1 | EICAR test file (VirusTotal validation case study) |

Domain names were the most frequent IOC type recorded, reflecting how quickly and cheaply malicious domains can be registered — reinforcing continuous domain-based monitoring as a core threat intelligence activity.

## 4. Threat Intelligence Reports (Summary)

Three formal Threat Intelligence Reports were produced for the highest-priority threats identified:

- **TIR-001 — LTNA-Australia: Lloyds Bank Coordinated Phishing Campaign** (Critical) — Five fraudulent banking domains deployed simultaneously by a single threat actor using a pre-built phishing kit; recognized across 57 related global intelligence pulses.
- **TIR-002 — Indian Income Tax Department Phishing Site** (Critical) — Government-impersonation portal designed to harvest PAN, Aadhaar, and banking credentials, with a companion bare-IP address ensuring resilience against takedown.
- **TIR-003 — CyberHunterAutoFeed: Payment Portal Phishing Campaign** (High) — Ten IOCs using a consistent `www-pay` naming convention to impersonate payment processors, deployed within a single hour.

## 5. MITRE ATT&CK Mapping

T1566 (Phishing) appeared, directly or in a closely related form, across four of the five threats analyzed — reflecting that human trust is consistently easier to exploit than technical defenses. The one exception, the PurpleSynapz infrastructure, relied on a different mechanism (application-layer command-and-control communication rather than direct deception). See [`MITRE-ATTACK-MAPPING.md`](./MITRE-ATTACK-MAPPING.md) for the full technique breakdown.

## 6. Threat Hunting Outcomes

Two threats were selected for proactive hunting based on their Critical severity: the Lloyds Bank campaign (TIR-001) and the Indian Income Tax phishing site (TIR-002). For both, five layers were checked for evidence of compromise: email gateway logs, endpoint browser history, firewall/DNS logs, identity/access logs, and antivirus/EDR alerts.

The most significant outcome was an outbound DNS query identified pointing to the Indian Income Tax phishing domain — demonstrating that a threat can reach an internal network before defenses are updated, and that a structured, multi-layer hunt (rather than reliance on automated alerting alone) is what surfaced it.

## 7. Conclusion & Recommendations

The threat landscape facing individuals and organizations is active, diverse, and continuously evolving, with new phishing domains and fraud infrastructure appearing hourly. Using only free, publicly available tools, this project identified two Critical-severity threats, mapped attack techniques to MITRE ATT&CK, produced formal intelligence reports, and conducted proactive threat hunting. The majority of threats encountered did not require sophisticated technical capability — they succeeded by exploiting human trust and urgency, confirming that human awareness is as important a defensive layer as any technical control.

**Recommendations:**

1. Implement continuous phishing awareness training for all staff — the single highest-return security investment given phishing's dominance across the threats identified, regardless of organization size or budget.
2. Subscribe to free threat intelligence feeds (e.g., AlienVault OTX) and act on them promptly — assign clear ownership for adding newly identified malicious domains and IPs to firewall and DNS blocklists within hours of publication.
3. Establish a clear incident reporting and escalation process — the suspicious DNS query identified during the TIR-002 threat hunt showed that threats can reach internal systems before defenses are updated, so staff need a simple, well-communicated way to report suspicious activity immediately.

---

*All threat data referenced was sourced from publicly available threat intelligence feeds (VirusTotal, AlienVault OTX) for research and educational purposes. No proprietary or client data is included.*
