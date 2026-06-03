# 🔍 Network Security Audit Report

> A mock security audit report based on real-world system and network administration experience.
> Documenting vulnerabilities, risk assessment, and recommendations for a simulated organisation.

---

## 📋 Audit Overview

| Field | Details |
|-------|---------|
| **Auditor** | Daniel Theodore Akinkeji |
| **Audit Type** | Internal Network Security Audit |
| **Scope** | LAN Infrastructure, User Accounts, System Configuration |
| **Risk Framework** | Low / Medium / High / Critical |

---

## 🏢 Simulated Organisation Profile

- **Organisation:** TechCorp Nigeria (Simulated)
- **Size:** ~50 staff across 3 departments
- **Infrastructure:** Windows Server, LAN, 30+ workstations, basic firewall

---

## 🔎 Findings & Risk Assessment

| # | Finding | Risk Level | Description |
|---|---------|-----------|-------------|
| 1 | Weak Password Policy | 🔴 High | Several user accounts using default or simple passwords with no expiry policy |
| 2 | Unpatched Systems | 🔴 High | Multiple workstations running outdated OS versions without recent security patches |
| 3 | No Network Segmentation | 🟠 Medium | All departments on the same network with no VLAN separation |
| 4 | Excessive User Privileges | 🟠 Medium | Non-admin staff have local admin rights on their machines |
| 5 | No Intrusion Detection System | 🟠 Medium | No IDS/IPS solution in place to monitor for malicious traffic |
| 6 | Unencrypted Data Transfer | 🟠 Medium | Some internal file transfers occurring over unencrypted protocols (FTP instead of SFTP) |
| 7 | Lack of Security Awareness Training | 🟡 Low | Staff not regularly trained on phishing and social engineering awareness |
| 8 | No Formal Backup Schedule | 🟡 Low | Backups are performed irregularly without a documented schedule |

---

## ✅ Recommendations

### 🔴 High Priority (Immediate Action Required)
- **Enforce strong password policy** — minimum 12 characters, complexity requirements, 90-day expiry
- **Patch all systems immediately** — implement a monthly patch management schedule
- **Enable Windows Defender / antivirus** on all unprotected machines

### 🟠 Medium Priority (Within 30 Days)
- **Implement VLAN segmentation** to isolate departments and reduce lateral movement risk
- **Review and restrict user privileges** — apply the principle of least privilege
- **Deploy a basic IDS solution** (e.g. Snort or Suricata) to monitor network traffic
- **Migrate file transfers to SFTP** — disable FTP across the network

### 🟡 Low Priority (Within 60–90 Days)
- **Schedule quarterly security awareness training** for all staff
- **Document and automate backup schedule** — daily incremental, weekly full backups

---

## 📊 Risk Summary

```
Critical  : 0  ██░░░░░░░░
High      : 2  ████░░░░░░
Medium    : 4  ████████░░
Low       : 2  ████░░░░░░
```

---

## 🛠️ Tools & Methods Used

- Manual inspection of network topology
- User account review via Active Directory
- System patch status review
- Network traffic observation
- Staff interview and observation

---

## 📁 Report Status

- [x] Audit Scope Defined
- [x] Findings Documented
- [x] Risk Levels Assigned
- [x] Recommendations Provided
- [ ] Remediation Follow-up (Scheduled)

---

*Prepared by: Daniel Theodore Akinkeji | Cybersecurity Analyst*
