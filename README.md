# Qualys VMDR Vulnerability Management Workflow

![Qualys VMDR](https://img.shields.io/badge/Qualys-VMDR%20Certified%202026-ED1C24?style=for-the-badge)
![CVSS v3.1](https://img.shields.io/badge/Scoring-CVSS%20v3.1%20%7C%20EPSS-0F172A?style=for-the-badge)
![CISA KEV](https://img.shields.io/badge/Threat%20Intel-CISA%20KEV-B91C1C?style=for-the-badge)
![SLA Driven](https://img.shields.io/badge/Operations-Risk--Based%20SLA-1B5E20?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

An end-to-end, risk-based **Vulnerability Management, Detection, and Response (VMDR)** operational workflow built around **Qualys VMDR**. Moves beyond raw CVSS sorting by combining **CVSS v3.1**, **EPSS exploit probability**, **CISA KEV active exploitation status**, and **asset exposure/criticality** to drive measurable remediation SLAs and executive reporting.

---

## VMDR Lifecycle Diagram

```mermaid
flowchart LR
    D["1. Discover<br/>Asset Inventory & Tagging<br/>(LAN • DMZ • Servers • AD • Lab)"]
    S["2. Scan<br/>Cloud Agent • Authenticated<br/>External Perimeter Scans"]
    P["3. Prioritize<br/>CVSS v3.1 + EPSS +<br/>CISA KEV + Exposure Tier"]
    R["4. Remediate<br/>Patch • Hardening •<br/>Compensating Controls"]
    V["5. Rescan & Validate<br/>Verify QID = Fixed<br/>False Positive / Exception Review"]
    REP["6. Report<br/>Executive KPIs • MTTR<br/>SLA Aging & Audit Trail"]

    D --> S --> P --> R --> V --> REP
    V -. "Re-Opened / Unpatched" .-> P
    REP -. "Scope Drift & New Assets" .-> D

    style P fill:#7f1d1d,color:#ffffff,stroke:#ef4444,stroke-width:2px
    style R fill:#1e3a8a,color:#ffffff,stroke:#60a5fa,stroke-width:2px
    style V fill:#14532d,color:#ffffff,stroke:#22c55e,stroke-width:2px
```

---

## Risk-Based Remediation SLA Matrix

| Risk Tier | Prioritization Criteria | Internet-Exposed / DMZ (`10.20.0.0/24`) | Internal / Tier-0 (`10.30.0.0/24`, `10.50.0.0/24`) | Isolated Lab (`10.40.0.0/24`) | Escalation Owner | Exception Approval |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P1 – Critical** | **CISA KEV = True**, OR (CVSS ≥ 9.0 AND EPSS ≥ 0.70), OR Emergency Zero-Day | **48 – 72 Hours** (Emergency Change) | **5 Days** (Tier-0 `DC-01`: 72h) | **14 Days** | Security Team Lead + Infra Lead | CISO / IT Director (max 7d w/ compensating control) |
| **P2 – High** | CVSS ≥ 9.0 w/ low EPSS, OR (CVSS 7.0–8.9 AND EPSS ≥ 0.30), OR Tier-0 High | **7 Days** | **15 Days** (`DC-01`: 7d) | **30 Days** | Infrastructure / Endpoint Team Lead | Security Team Lead (max 30d) |
| **P3 – Medium** | CVSS 4.0–6.9 w/ EPSS < 0.30, OR Internal CVSS 7.0–8.9 w/ EPSS < 0.10 | **30 Days** | **45 – 60 Days** | **60 Days** | System Owner | Security Team Lead (max 60d) |
| **P4 – Low** | CVSS < 4.0, Informational, OR low-EPSS isolated lab findings | **90 Days** | **90 Days** (Next Patch Cycle) | **90 Days / Best Effort** | System Owner | Standard Tracking |

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [`docs/prioritization-framework.md`](docs/prioritization-framework.md) | Methodology combining CVSS v3.1, EPSS thresholds, CISA KEV overrides, asset context weighting, and exception governance. |
| [`templates/sample-vm-report.md`](templates/sample-vm-report.md) | Ready-to-use Executive & Technical Vulnerability Management report template with KPIs, aging tables, and action items. |
| [`data/sample-findings.csv`](data/sample-findings.csv) | 6 synthetic CVE findings across `FW-HQ-01`, `RDGW-01`, `DC-01`, `SRV-WIN-01`, `SRV-LNX-02`, and `PVE-LAB-01` demonstrating tier calculation. |
| [`LICENSE`](LICENSE) | MIT License. |

---

## Sample Prioritization Snapshot

See [`data/sample-findings.csv`](data/sample-findings.csv) for full fields:

| Finding | Asset (`IP`) | CVSS | EPSS | CISA KEV | Final Tier | Key Takeaway |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `CVE-2026-99001` | `RDGW-01` (`10.20.0.10`) | `8.8` | `0.91` | **Yes** | **P1 – Critical (3d)** | KEV + DMZ exposure escalates High CVSS to P1 |
| `CVE-2026-99002` | `FW-HQ-01` (`203.0.113.10`) | `9.8` | `0.85` | **Yes** | **P1 – Critical (2d)** | Perimeter Critical KEV triggers 48h emergency SLA |
| `CVE-2026-99003` | `DC-01` (`10.50.0.10`) | `8.1` | `0.42` | No | **P2 – High (7d)** | Tier-0 identity criticality compresses SLA to 7 days |
| `CVE-2026-99004` | `SRV-WIN-01` (`10.30.0.10`) | `7.8` | `0.08` | No | **P3 – Medium (30d)** | Non-exposed host + low EPSS prevents alert fatigue |
| `CVE-2026-99005` | `SRV-LNX-02` (`10.30.0.20`) | `9.1` | `0.03` | No | **P2 – High (15d)** | High CVSS tempered by low EPSS & internal placement |
| `CVE-2026-99006` | `PVE-LAB-01` (`10.40.0.10`) | `6.5` | `0.01` | No | **P4 – Low (90d)** | Isolated lab segment receives scheduled hygiene SLA |

---

## Sanitization Disclaimer

> **Notice:** All CVEs (`CVE-2026-99001` through `CVE-2026-99006`), Qualys QIDs (`900001`–`900006`), asset hostnames, metrics, subnets (`10.x.0.0/24`), and RFC 5737 IPs (`203.0.113.10`, `198.51.100.20`) are synthetic demonstration data. No real scan output or client telemetry is included.
