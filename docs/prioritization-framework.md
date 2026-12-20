# Risk-Based Vulnerability Prioritization Framework

Traditional vulnerability programs sort strictly by **CVSS base score**, treating an isolated internal finding with zero active exploits identically to an internet-exposed Remote Code Execution vulnerability actively exploited by ransomware crews. This framework combines four signals inside **Qualys VMDR** to focus engineering effort where real risk lives.

---

## 1. The Four-Factor Prioritization Model

### Factor A: CVSS v3.1 Base Score (Severity Ceiling)
Measures theoretical technical impact (Confidentiality, Integrity, Availability) if successfully exploited:
- **Critical:** `9.0 – 10.0`
- **High:** `7.0 – 8.9`
- **Medium:** `4.0 – 6.9`
- **Low:** `0.1 – 3.9`

### Factor B: EPSS — Exploit Prediction Scoring System (Likelihood)
Published daily by FIRST (`www.first.org/epss`), estimating the probability (`0.00 – 1.00`) that a CVE will be exploited in the wild over the next **30 days**:
| EPSS Range | Likelihood Band | Operational Effect |
| :--- | :--- | :--- |
| `>= 0.70` | Very High | Escalate by +1 tier (minimum **P2** internal / **P1** exposed) |
| `0.30 – 0.69` | High | Maintain or elevate SLA for exposed and Tier-0 assets |
| `0.10 – 0.29` | Moderate | Standard CVSS + exposure tiering |
| `< 0.10` | Low | Prevents over-prioritizing unreachable/theoretical bugs |

### Factor C: CISA KEV — Known Exploited Vulnerabilities (Override Signal)
If a finding appears in the **CISA KEV Catalog** (`www.cisa.gov/known-exploited-vulnerabilities-catalog`):
- **Automatic Override → P1 – Critical** (unless an approved compensating control explicitly eliminates reachability and is signed off by Security Leadership).
- Exposed perimeter/DMZ assets (`FW-HQ-01`, `RDGW-01`): **48–72 hours** remediation or emergency mitigation.
- Internal assets (`SRV-WIN-01`, `SRV-LNX-02`): **5 days** remediation.

### Factor D: Asset Criticality & Network Exposure (Blast Radius)
Qualys asset tags classify every host by **zone** and **business tier**:

| Asset Tag | Subnet / Example Hosts | Business Tier | Exposure |
| :--- | :--- | :--- | :--- |
| `zone:perimeter` / `tier:0` | `FW-HQ-01` (`203.0.113.10`) | Tier 0 (Critical Edge) | Internet-Exposed |
| `zone:dmz` / `tier:1` | `RDGW-01` (`10.20.0.10`) | Tier 1 (External Access) | DMZ / Restricted Ingress |
| `zone:ad-mgmt` / `tier:0` | `DC-01` (`10.50.0.10`) | Tier 0 (Identity Crown Jewel) | Internal Only |
| `zone:servers` / `tier:2` | `SRV-WIN-01` (`10.30.0.10`), `SRV-LNX-02` (`10.30.0.20`) | Tier 2 (Production Workload) | Internal Only |
| `zone:lan` / `tier:2` | Corporate endpoints (`10.10.0.0/24`) | Tier 2 (User Workforce) | Internal / VPN |
| `zone:lab` / `tier:3` | `PVE-LAB-01` (`10.40.0.10`) | Tier 3 (Non-Prod / Sandbox) | Air-Gapped / Firewall Isolated |

---

## 2. Composite Decision Matrix

| CISA KEV | CVSS v3.1 | EPSS | Internet-Exposed / Tier 0 | Internal Prod (Tier 2) | Isolated Lab (Tier 3) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Yes** | Any | Any | **P1 (48–72h)** | **P1 (5d)** | **P2 (14d)** |
| No | `9.0 – 10.0` | `>= 0.70` | **P1 (72h)** | **P1 (5d)** | **P2 (14d)** |
| No | `9.0 – 10.0` | `< 0.70` | **P2 (7d)** | **P2 (15d)** | **P3 (30d)** |
| No | `7.0 – 8.9` | `>= 0.30` | **P2 (7d)** | **P2 (15d)** | **P3 (30d)** |
| No | `7.0 – 8.9` | `< 0.30` | **P2 (15d)** | **P3 (30d)** | **P4 (90d)** |
| No | `4.0 – 6.9` | `< 0.30` | **P3 (30d)** | **P3 (45–60d)** | **P4 (90d)** |
| No | `< 4.0` | Any | **P4 (90d)** | **P4 (90d)** | **P4 (90d)** |

---

## 3. Rescan, Verification & State Lifecycle

In Qualys VMDR, findings progress strictly through verified states:
1. **New:** First detected by authenticated scan or Qualys Cloud Agent.
2. **Active:** Persists across consecutive scans; SLA clock runs from initial detection date.
3. **Fixed:** Confirmed remediated **only after** a validation rescan returns clean (never closed solely based on a ticket comment).
4. **Re-Opened:** Previously fixed QID detected again (regression, unpatched snapshot restore, or incomplete fleet deployment) — triggers root-cause ticket review.

---

## 4. Compensating Controls & Risk Acceptance (Exceptions)

When immediate patching breaks a production dependency or vendor patch is unavailable:
- **Required Documentation:** Ticket ID, Asset Hostname/IP, QID/CVE, Technical Justification, Compensating Controls (e.g., ACL restriction to `10.10.0.0/24`, IPS virtual patch on `FW-HQ-01`, service disabled), Expiration Date, and Approver.
- **Maximum Exception Windows:** P1 = **7 days**, P2 = **30 days**, P3 = **60 days**. Expired exceptions automatically re-enter overdue SLA reporting.
- **False Positive Workflow:** Require packet/config evidence (`dpkg -l`, `Get-HotFix`, registry state, or version check) before tagging an Ignore rule in Qualys; review all false positive rules quarterly.

---

## Sanitization Disclaimer

> All IP examples (`10.x.0.0/24`, `203.0.113.10`, `198.51.100.20`) and hostnames (`FW-HQ-01`, `RDGW-01`, `DC-01`, `SRV-WIN-01`, `SRV-LNX-02`, `PVE-LAB-01`) are synthetic RFC 1918 / RFC 5737 placeholders.
