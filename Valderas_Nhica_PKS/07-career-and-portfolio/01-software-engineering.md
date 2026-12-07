# 01 · Software Engineering Best Practices & Cybersecurity Careers

> **Module path:** `07-career-and-portfolio/01-software-engineering.md`

---

## Table of Contents

1. [Industry Best Practices & Clean Code](#industry-best-practices--clean-code)
2. [Module 7 — Career Opportunities & Information Security Foundations](#module-7--career-opportunities--information-security-foundations)
3. [External References](#external-references)

---

## Industry Best Practices & Clean Code

### Core Principles

| Principle | Description |
|-----------|-------------|
| **DRY** | *Don't Repeat Yourself* — Every piece of knowledge should have a single, unambiguous representation in the system. |
| **SOLID** | Five object-oriented design principles promoting maintainable, scalable code. |
| **Separation of Concerns** | Different aspects of a system should be handled by separate, focused modules. |
| **Least Privilege** | Every component should have only the minimum permissions required to function. |
| **Defense in Depth** | Apply multiple layers of security controls so no single failure compromises the system. |

### SOLID Principles

| Letter | Principle | Description |
|--------|-----------|-------------|
| **S** | Single Responsibility | A class/function should have only one reason to change. |
| **O** | Open/Closed | Open for extension, closed for modification. |
| **L** | Liskov Substitution | Subtypes must be substitutable for their base types. |
| **I** | Interface Segregation | No client should depend on methods it doesn't use. |
| **D** | Dependency Inversion | Depend on abstractions, not concrete implementations. |

---

## Module 7 — Career Opportunities & Information Security Foundations

### Key Definitions

| Term | Definition |
|------|-----------|
| **Cybersecurity** | The practice of protecting computer systems, networks, and sensitive data from theft, damage, or unauthorized access. |
| **Red Team (Offensive)** | Professionals who simulate real-world cyberattacks to breach defenses and identify vulnerabilities before malicious actors do. |
| **Blue Team (Defensive)** | Professionals who monitor network traffic, implement firewalls, and secure infrastructure to prevent unauthorized access. |
| **SOC** | *Security Operations Center* — A centralized team and facility dedicated to monitoring security events, detecting threats, and maintaining an organization's security posture. |
| **Vulnerability Assessment** | A systematic, automated review and scan of security weaknesses in an information system. |
| **Penetration Testing** | A simulated cyberattack actively exploiting vulnerabilities to test defenses, system requirements, and staff incident response. |
| **MaaS** | *Malware-as-a-Service* — A criminal business model where cybercriminals rent or sell readymade malware toolkits to affiliates. |

---

### Red Team vs. Blue Team

```
┌─────────────────────────────────────────────────────────────┐
│                    SECURITY OPERATIONS                       │
├──────────────────────────┬──────────────────────────────────┤
│       RED TEAM           │          BLUE TEAM               │
│   (Offensive Security)   │       (Defensive Security)       │
├──────────────────────────┼──────────────────────────────────┤
│ • Penetration testing    │ • Network monitoring              │
│ • Social engineering     │ • Firewall management            │
│ • Exploit development    │ • Incident response              │
│ • Physical intrusion     │ • Log analysis (SIEM)            │
│ • Adversary simulation   │ • Threat hunting                 │
│                          │ • Patch management               │
└──────────────────────────┴──────────────────────────────────┘
         Purple Team = Red + Blue collaboration
```

---

### Three Pillars of Cybersecurity

```
        ┌──────────────────────────────────┐
        │        CYBERSECURITY             │
        └──────────────┬───────────────────┘
                       │
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
    ┌─────────┐   ┌─────────┐  ┌──────────┐
    │ PEOPLE  │   │ PROCESS │  │TECHNOLOGY│
    │         │   │         │  │          │
    │Training │   │Procedures│  │  Tools   │
    │Experience│  │Incident │  │ Controls │
    │Culture  │   │Lifecycle│  │  SIEM    │
    └─────────┘   └─────────┘  └──────────┘
```

---

### Penetration Testing Phases

```
1. RECONNAISSANCE
   └── Passive (OSINT) and active information gathering
       Tools: Maltego, Shodan, theHarvester, Google Dorking

2. ENUMERATION / SCANNING
   └── Identify open ports, services, OS versions
       Tools: Nmap, Nessus, Nikto

3. GAINING ACCESS
   └── Exploit vulnerabilities to breach the target
       Tools: Metasploit, Burp Suite, SQLmap

4. MAINTAINING ACCESS
   └── Establish persistence for continued access
       Tools: Meterpreter, web shells, backdoors

5. COVERING TRACKS
   └── Clear logs and evidence of intrusion
       Techniques: Log deletion, timestomping

6. REPORTING
   └── Document findings, impact, and remediation steps
       Output: Executive summary + technical report
```

---

### Security Career Pathways

| Role | Focus | Key Tools/Skills |
|------|-------|-----------------|
| **SOC Analyst (L1/L2/L3)** | Monitoring, triage, incident response | SIEM (Splunk, QRadar), Wireshark |
| **Penetration Tester** | Ethical hacking, vulnerability exploitation | Metasploit, Burp Suite, Nmap |
| **Threat Intelligence Analyst** | Tracking threat actors and TTPs | MITRE ATT&CK, OSINT tools |
| **Security Engineer** | Building and maintaining security systems | Firewalls, IDS/IPS, SIEM deployment |
| **GRC Analyst** | Governance, Risk & Compliance | ISO 27001, NIST CSF, SOC 2 |
| **Bug Bounty Hunter** | Finding vulnerabilities in public programs | Burp Suite, custom scripts |

---

### Relevant Certifications Roadmap

```
ENTRY LEVEL
  ├── CompTIA Security+
  ├── CompTIA Network+
  └── Google Cybersecurity Certificate

INTERMEDIATE
  ├── CompTIA CySA+ (Blue Team)
  ├── eJPT (eLearnSecurity — Offensive)
  └── CompTIA PenTest+

ADVANCED
  ├── CEH (Certified Ethical Hacker)
  ├── OSCP (Offensive Security Certified Professional)
  └── CISSP (Management/Architecture)
```

---

### Malware-as-a-Service (MaaS) — Threat Awareness

| Component | Description |
|-----------|-------------|
| **Infostealer** | Malware that harvests credentials, cookies, and financial data (e.g., RedLine, Raccoon) |
| **Ransomware-as-a-Service** | Affiliates deploy ransomware, splitting ransom payments with developers |
| **Botnet Rentals** | DDoS-for-hire services using networks of compromised machines |
| **Exploit Kits** | Pre-packaged attack frameworks targeting browser/plugin vulnerabilities |

---

## External References

1. [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — Industry-standard security framework
2. [MITRE ATT&CK](https://attack.mitre.org/) — Adversary tactics and techniques
3. [TryHackMe](https://tryhackme.com/) / [HackTheBox](https://www.hackthebox.com/) — Hands-on cybersecurity learning platforms

---

*← Back to [README](../README.md) · Next: [Project Showcase](02-project-showcase.md) →*
