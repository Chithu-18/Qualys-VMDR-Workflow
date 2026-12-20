# Vulnerability Management Summary Report (Template)

**Reporting Period:** `<YYYY-MM-01>` to `<YYYY-MM-DD>`  
**Environment:** Corporate Infrastructure (`corp.example.com` — Sanitized Sample)  
**Prepared By:** Security Operations / Vulnerability Management Lead  
**Audience:** Executive Leadership, Infrastructure Team, Endpoint Ops  

---

## 1. Executive Summary

During this cycle, **Qualys VMDR** Cloud Agents and authenticated perimeter scanners maintained **98.2% inventory coverage** across corporate workstations (`10.10.0.0/24`), DMZ (`10.20.0.0/24`), internal servers (`10.30.0.0/24`), AD/Proxmox (`10.50.0.0/24`), and the isolated lab (`10.40.0.0/24`). Two synthetic **CISA KEV** findings were prioritized to **P1 – Critical** with active mitigation tracking.

### Key Performance Indicators (KPIs)

| Metric | Current Cycle | Previous Cycle | Target | Status |
| :--- | :---: | :---: | :---: | :---: |
| **Total Managed Assets Scanned** | 112 | 109 | ≥ 98% coverage | ON TRACK |
| **Authenticated / Agent Coverage** | 98.2% | 97.1% | ≥ 95% | PASS |
| **Active P1 – Critical Findings (incl. KEV)** | 2 | 1 | 0 overdue | ACTION REQUIRED |
| **Active P2 – High Findings** | 2 | 4 | < 5 | ON TRACK |
| **SLA Compliance (P1 & P2)** | 94.0% | 91.5% | ≥ 95% | WATCH |
| **Mean Time to Remediate (MTTR) — P1** | 2.6 days | 3.1 days | ≤ 3.0 days | PASS |
| **Overdue Exceptions (Expired)** | 0 | 1 | 0 | PASS |

---

## 2. SLA Aging Overview

| Risk Tier | Total Active | Within SLA | Overdue (1–7d) | Overdue (>7d) | Exceptions Active |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **P1 – Critical** | 2 | 2 | 0 | 0 | 0 |
| **P2 – High** | 2 | 2 | 0 | 0 | 0 |
| **P3 – Medium** | 1 | 1 | 0 | 0 | 0 |
| **P4 – Low** | 1 | 1 | 0 | 0 | 0 |

---

## 3. Top Priority Technical Findings

*(Populated from `data/sample-findings.csv` — synthetic data for template illustration)*

| CVE / QID | Asset (`IP`) | Zone | CVSS | EPSS | KEV | Tier (SLA) | Status | Recommended Action |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| `CVE-2026-99002` (`900002`) | `FW-HQ-01` (`203.0.113.10`) | Perimeter | 9.8 | 0.85 | **Yes** | **P1 (2d)** | In Progress | Upgrade firmware to fixed release; restrict management interface from WAN |
| `CVE-2026-99001` (`900001`) | `RDGW-01` (`10.20.0.10`) | DMZ | 8.8 | 0.91 | **Yes** | **P1 (3d)** | Mitigated | Apply out-of-band security update; verify HTTPS-only enforcement & IPS rule |
| `CVE-2026-99003` (`900003`) | `DC-01` (`10.50.0.10`) | AD/Proxmox | 8.1 | 0.42 | No | **P2 (7d)** | Scheduled | Stage cumulative update on `PVE-LAB-01`, deploy to `DC-01` during change window |
| `CVE-2026-99005` (`900005`) | `SRV-LNX-02` (`10.30.0.20`) | Servers | 9.1 | 0.03 | No | **P2 (15d)** | Scheduled | Patch OpenSSH package & restrict SSH source ACLs to admin jump host |

---

## 4. Risk Acceptance & Compensating Controls Register

| Exception ID | Host / CVE | Tier | Compensating Control Applied | Approver | Review / Expiry Date |
| :--- | :--- | :---: | :--- | :--- | :---: |
| `EXC-2026-001` | *Example: `SRV-WIN-01` / `CVE-2026-99004`* | P3 | ACL restricted to `10.30.0.0/24`; legacy module disabled pending vendor patch | `<APPROVER_ROLE>` | `<YYYY-MM-DD>` |

---

## 5. Next-Cycle Action Plan

1. Complete validation rescan on `FW-HQ-01` (`203.0.113.10`) and `RDGW-01` (`10.20.0.10`) within 24 hours post-patching to confirm QIDs transition to **Fixed**.
2. Investigate any endpoints in `10.10.0.0/24` missing Cloud Agent check-in (> 7 days stale).
3. Test `DC-01` cumulative patch rollback snapshot on isolated `PVE-LAB-01` (`10.40.0.10`) before production deployment.
4. Review EPSS deltas weekly and promote any newly added CISA KEV items immediately to P1.

---

## Sanitization Disclaimer

> **Notice:** This template uses synthetic CVE identifiers, Qualys QIDs, KPI figures, hostnames, and RFC 1918 / RFC 5737 placeholder IP addresses. Replace `<PLACEHOLDER>` fields with live cycle data in your internal reporting system.
