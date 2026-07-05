# MITRE ATT&CK Framework Mapping: Threat Intelligence Project

This document maps all threats identified during the Threat Intelligence Platform project to the MITRE ATT&CK framework, providing standardized adversary behavior classification.

---

## Overview: Why MITRE ATT&CK Matters

The **MITRE ATT&CK framework** is the industry-standard adversary tactics and techniques knowledge base. It provides:

- **Standardized language** for discussing threats across organizations
- **Tactical organization** — breaking attacks into phases
- **Historical context** — documented real-world threat actor usage
- **Detection/mitigation guidance** — how to defend against each technique
- **Career foundation** — essential knowledge for threat intelligence and SOC roles

---

## Techniques Identified: Summary

| Technique | ID | Tactics | Threats Observed | Severity |
|-----------|----|---------|--------------------|----------|
| Phishing | T1566 | Initial Access | TIR-001, TIR-002, TIR-003 | CRITICAL |
| Phishing: Spearphishing Link | T1566.001 | Initial Access | Lloyds Bank campaign (TIR-001) | CRITICAL |
| Phishing: Spearphishing Link | T1566.002 | Initial Access | Payment portal phishing (TIR-003) | HIGH |
| Phishing for Information | T1598 | Reconnaissance | Indian Income Tax phishing (TIR-002) | CRITICAL |
| Valid Accounts | T1078 | Defense Evasion, Persistence | Lloyds Bank (post-compromise account access) | CRITICAL |
| Application Layer Protocol | T1071 | Command & Control | PurpleSynapz C2 infrastructure | HIGH |
| Input Capture | T1056 | Collection | Payment portal form harvesting | HIGH |

---

## Detailed Technique Analysis

---

## T1566: Phishing

**Tactic:** Initial Access  
**Definition:** Adversary sends phishing communications to elicit user actions that aid initial access.

---

### T1566 — Observed in This Project

**Threats:**
- TIR-001: Lloyds Bank coordinated phishing campaign
- TIR-002: Indian Income Tax government-impersonation phishing
- TIR-003: Payment portal phishing campaign

**Attack Pattern:**
```
Attacker → Crafts deceptive message (email/SMS)
        → Targets specific organization/individual
        → Includes malicious link or attachment
        → User clicks link or opens attachment
        → Compromise or credential harvest occurs
```

**Frequency in Project:** 4 of 5 threats analyzed featured phishing as primary vector

**Key Finding:** **Phishing remains the most cost-effective and successful attack vector** because it exploits human trust rather than technical vulnerabilities.

---

### T1566.001: Spearphishing Link

**Sub-technique of:** T1566 (Phishing)  
**Definition:** Adversary sends link targeting specific organization/individual designed to trick recipient into compromise.

---

#### TIR-001: Lloyds Bank Campaign (T1566.001)

| Aspect | Details |
|--------|---------|
| **Attack Vector** | Phishing email/SMS with link to fake Lloyds login page |
| **Target Profile** | Lloyds Bank customers, particularly those making regular transfers |
| **Link Format** | `security.hs-securebanking-authorisation.com/reg` (appears legitimate) |
| **Social Engineering** | "Suspicious activity on your account — verify now" |
| **MITRE Coverage** | T1566.001 + T1078 (Valid Accounts post-compromise) |
| **Evasion** | Domain impersonation, legitimate-sounding security terminology |

**Attack Flow:**
```
Step 1: Email/SMS arrives appearing from Lloyds Bank
        └─ "Your account has suspicious activity. Verify now."
        
Step 2: User clicks link
        └─ Lands on fake Lloyds login page (hosted on attacker domain)
        
Step 3: User enters credentials
        └─ Credentials captured by attacker
        
Step 4: Attacker accesses real Lloyds account
        └─ Transfers funds or adds fraudulent payees
        └─ Victim discovers compromise after financial loss
```

**Defensive Approach:**
- Train users to **never click links in banking emails** — always type URL directly
- Implement **URL rewriting** in email gateway (show actual URL before clicking)
- Deploy **browser extensions** that warn on suspicious domains
- Monitor for **domain lookalikes** (typosquatting variations)

---

#### TIR-003: Payment Portal Campaign (T1566.002)

| Aspect | Details |
|--------|---------|
| **Attack Vector** | Phishing email with link to fake payment processor page |
| **Target Profile** | Organizations making online payments, staff handling invoices |
| **Link Format** | `www-pay.uy5722.com` (mimics legitimate payment processor) |
| **Social Engineering** | Fake invoice, urgent payment request, system maintenance |
| **Evasion** | Randomized URL path strings, Chinese TLD hosting |
| **Collection Method** | Form-based card/banking detail capture |

**Attack Flow:**
```
Step 1: Email arrives with "Invoice Payment Needed"
        └─ Link to "company's payment processor"
        
Step 2: User clicks link
        └─ Lands on professional-looking payment page
        
Step 3: User enters card number, expiry, CVV, billing address
        └─ All details captured in real-time
        
Step 4: Attacker uses card for fraudulent purchases
        └─ Card details sold on criminal marketplaces
        └─ Victim discovers fraud weeks/months later
```

**Defensive Approach:**
- Implement **payment verification workflows** — require second-channel approval for transfers
- Deploy **browser-based URL reputation checking**
- Provide **payment link verification method** (call accounting department directly)
- Monitor for **www-pay or www2-pay domain registrations** (known phishing pattern)

---

### T1566.002: Spearphishing Link

**Sub-technique of:** T1566 (Phishing)  
**Definition:** Adversary sends link designed to trick recipient into clicking, leading to compromise.

**This is functionally identical to T1566.001 in the context of this project** — the distinction in MITRE ATT&CK is nuanced and both are present in our threat analysis.

---

## T1598: Phishing for Information

**Tactic:** Reconnaissance  
**Definition:** Adversary sends phishing communications to elicit sensitive information rather than direct system compromise.

---

### TIR-002: Indian Income Tax Phishing (T1598)

| Aspect | Details |
|--------|---------|
| **Information Target** | Personal & government identifiers: PAN, Aadhaar, banking details |
| **Attack Vector** | SMS/email impersonating government tax authority |
| **Social Engineering** | "Tax refund pending — verify identity" or "Outstanding tax payment due" |
| **Information Use** | Identity theft, fraudulent tax filings, account access |
| **Dual Delivery** | Domain + bare IP (ensures persistence) |

**Information Harvested:**
```
PAN (Permanent Account Number)
└─ National tax identifier
└─ Enables fraudulent tax filings

Aadhaar Number
└─ India's national biometric ID
└─ Enables identity theft and banking account access

Banking Details
└─ Account numbers, IFSC codes
└─ Direct financial account compromise

Login Credentials
└─ Username/password for government portal
└─ Account takeover capability
```

**Why This is Dangerous:**
Unlike typical phishing that harvests credentials to access *one* account, T1598 targets government identifiers that enable:
- Multi-account compromise (all banks recognize Aadhaar)
- Long-term fraud (PAN enables years of tax fraud)
- Identity theft (Aadhaar can open new accounts in victim's name)

**Defensive Approach:**
- Train all staff on **legitimate government domain formats** (.gov.in NOT .net/.com)
- Implement **multi-factor authentication** on all personal accounts
- Monitor for **government-lookalike domain registrations**
- Educate on **verification procedures** — legitimate government never requests credentials via email/SMS

---

## T1078: Valid Accounts

**Tactic:** Defense Evasion, Persistence  
**Definition:** Adversary uses legitimate user credentials (stolen via phishing or other means) to maintain access to victim's system.

---

### TIR-001: Lloyds Bank Campaign (T1078 Post-Compromise)

**Timeline:**
```
T1566.001 (Phishing Link) → Credential Capture → T1078 (Valid Accounts Use)

Step 1: Victim clicks phishing link, enters credentials
        └─ Attacker captures credentials

Step 2: Attacker uses stolen credentials to log into REAL Lloyds account
        └─ Legitimate credentials bypass all authentication
        └─ Attacker appears as authorized user
        └─ No security alert triggered (login appears normal)

Step 3: Attacker performs malicious actions using legitimate access
        └─ Transfers funds to external account
        └─ Adds fraudulent payees
        └─ Changes account settings
        └─ All actions audit-logged as legitimate user activity

Step 4: Victim discovers compromise
        └─ Funds missing from account
        └─ Unauthorized transactions recorded
        └─ Recovery difficult (appears as "authorized" fraud)
```

**Why Valid Accounts is Dangerous:**
- **No intrusion detection** — legitimate credentials bypass all IDS/IPS
- **Audit trail confusion** — attacks appear as authorized user activity
- **Rapid financial impact** — immediate account compromise and fund transfers
- **Recovery difficulty** — organization liable for "authorized" transactions

**MITRE Context:**
Valid Accounts (T1078) is one of the **most dangerous techniques** because it:
- Bypasses technical controls
- Exploits legitimate authentication infrastructure
- Creates audit trail ambiguity
- Enables rapid compromise

**Defensive Approach:**
- Implement **Conditional Access** policies (flag logins from unusual locations/devices)
- Deploy **behavioral analytics** (detect unusual transaction patterns)
- Require **additional verification** for high-value transactions
- Monitor for **credential compromise indicators** (multiple failed logins before success)

---

## T1071: Application Layer Protocol

**Tactic:** Command & Control  
**Definition:** Adversary uses OSI Layer 7 (application) protocols for command & control communication with compromised systems.

---

### PurpleSynapz Malicious IP Feed (T1071)

**Context:**
The PurpleSynapz OTX pulse contains 88,000+ malicious IPv4 addresses identified during security engagements. These IPs are typically used as:
- **C2 (Command & Control) servers** — where compromised systems contact for instructions
- **Application Layer Protocol** — uses HTTP/HTTPS, DNS, or other legitimate protocols to blend with normal traffic

**Attack Pattern:**
```
Compromised System → Connects to C2 Server (T1071)
                   → C2 Server issues commands
                   → Commands executed on compromised system
                   → Results exfiltrated back to C2

Example IPs from PurpleSynapz:
  94.26.106.206 — Active C2 infrastructure
  └─ Appears in 38 related threat intelligence pulses
  └─ Multi-national hosting infrastructure
  └─ Persistent botnet activity
```

**Why T1071 is Dangerous:**
- **Legitimate protocol abuse** — looks like normal HTTP/HTTPS traffic
- **Difficult to detect** — signature-based tools see normal protocols
- **Persistent access** — enables long-term attacker presence
- **Mass compromise** — single C2 can control thousands of compromised systems

**Defensive Approach:**
- Block known C2 IP addresses at **network egress**
- Implement **DNS sinkholing** for known C2 domains
- Monitor for **anomalous outbound connections** (behavioral analysis)
- Deploy **endpoint detection & response (EDR)** to catch C2 communication

---

## T1056: Input Capture

**Tactic:** Collection  
**Definition:** Adversary captures user input (keystrokes, form data, credentials) directly from compromised systems or phishing pages.

---

### TIR-003: Payment Portal Campaign (T1056)

**Attack Vector:**
```
Fake Payment Form (Phishing Page) → Input Capture

User enters payment details:
  ├─ Card number (16 digits)
  ├─ Expiry date (MM/YY)
  ├─ CVV (3 digits)
  ├─ Cardholder name
  ├─ Billing address
  └─ Phone number

All details captured in real-time on attacker server
└─ Used for fraudulent purchases
└─ Sold to other criminals
└─ Leads to financial fraud and identity theft
```

**Input Capture Methods:**
1. **Form-based capture** (phishing pages) — TIR-003 example
2. **Keystroke logging** (malware on endpoint)
3. **Clipboard hijacking** (malware monitoring clipboard)
4. **Screen capture** (malware taking screenshots)

**Why T1056 is Dangerous:**
- **Direct data theft** — captures sensitive information before encryption
- **Multiple use cases** — same card details used for many frauds
- **Resale market** — stolen data sold to other criminals
- **Long-term impact** — card compromises can take months to resolve

**Defensive Approach:**
- Use **secure payment gateways** (PCI DSS compliant)
- Implement **end-to-end encryption** for payment data
- Deploy **anti-phishing tools** (prevent users from reaching fake payment sites)
- Monitor for **payment fraud indicators** (unusual geographic transactions)
- Educate staff on **payment verification** (never enter details on unexpected URLs)

---

## Tactic Breakdown: All Techniques

```
Initial Access (Getting In)
  ├─ T1566: Phishing
  ├─ T1566.001: Spearphishing Link
  ├─ T1566.002: Spearphishing Link (variant)
  └─ T1598: Phishing for Information

Reconnaissance (Information Gathering)
  └─ T1598: Phishing for Information
  
Defense Evasion (Staying Hidden)
  └─ T1078: Valid Accounts (appears as legitimate)
  
Persistence (Long-term Access)
  └─ T1078: Valid Accounts (continued access)

Collection (Data Gathering)
  └─ T1056: Input Capture (form data, credentials)

Command & Control (Remote Access)
  └─ T1071: Application Layer Protocol (C2 communication)
```

---

## Attack Lifecycle Mapping

### Typical Phishing Attack Lifecycle

```
1. Reconnaissance (T1598)
   └─ Attacker gathers information about target
   
2. Initial Access (T1566.001 / T1566.002)
   └─ Attacker sends phishing email with link
   
3. Collection (T1056)
   └─ Attacker captures credentials from phishing form
   
4. Defense Evasion + Persistence (T1078)
   └─ Attacker uses stolen credentials to access legitimate account
   └─ Appears as authorized user (evades detection)
   
5. Command & Control (T1071)
   └─ If malware deployed, attacker uses C2 for remote access
```

---

## Project Summary: Techniques by Frequency

| Technique | Frequency | Threats | Criticality |
|-----------|-----------|---------|------------|
| **T1566 (Phishing)** | Very High | 4 of 5 | CRITICAL |
| **T1598 (Phishing for Info)** | High | 1 of 5 | CRITICAL |
| **T1078 (Valid Accounts)** | High | 1 of 5 | CRITICAL |
| **T1056 (Input Capture)** | Medium | 1 of 5 | HIGH |
| **T1071 (App Layer Protocol)** | Medium | 1 of 5 | HIGH |

---

## Career Development: Why MITRE ATT&CK Matters

Understanding MITRE ATT&CK is **essential for security careers** because:

1. **Universal Language**
   - All security professionals use ATT&CK terminology
   - Job descriptions reference ATT&CK techniques
   - Threat reports documented in ATT&CK language

2. **Career Requirements**
   - Security+ exam includes ATT&CK coverage
   - SOC analyst role requires ATT&CK mapping skills
   - Threat intelligence analyst role requires deep ATT&CK knowledge

3. **Professional Development**
   - MITRE ATT&CK Navigator (visualization tool)
   - Adversary profiles (documented APT tactics)
   - Defensive recommendations (mapped to techniques)

---

## Recommended Learning Path

1. **Learn the Framework**
   - Visit attack.mitre.org
   - Explore Enterprise tactics and techniques
   - Study APT profiles (Russia, China, Iran, North Korea groups)

2. **Apply to Real Threats**
   - Map your own threat analysis to techniques
   - Use MITRE ATT&CK Navigator to visualize threat coverage
   - Create heatmaps showing your organization's threat landscape

3. **Develop Defenses**
   - For each technique, identify defensive controls
   - Map your security tools to defensive capabilities
   - Create gaps analysis (where is your coverage weak?)

---

**Mapping Completed:** 25 April 2026  
**Techniques Identified:** 7 (6 unique techniques + variants)  
**Tactics Covered:** 6 (Reconnaissance, Initial Access, Defense Evasion, Persistence, Collection, Command & Control)  
**Project Focus:** Phishing (T1566) emerged as dominant technique across 4 of 5 threats  
**Key Insight:** Social engineering (phishing) remains more effective than technical exploitation
