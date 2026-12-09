# Technical Memo: Zscaler PCAP 3.0 Workload Presets & Sizing Funnel Architecture

**To:** Abhishek Gupta, Product Management (PCAP / NDR)  
**From:** James McCabe, Federal Solutions Architect, Zscaler Government Solutions (jmccabe@zscaler.com)  
**Date:** December 9, 2026  
**Subject:** Technical Explanation: PCAP 3.0 Workload Presets, Policy Scoping, and 64 MB Flow Truncation Mechanics  

---

### Executive Summary

To accurately model tenant ingestion and determine CPQ Bill of Materials (BOM) SKU requirements for Zscaler Traffic Capture for NDR (PCAP 3.0), the calculator employs a **two-stage reduction funnel**. 

This document clarifies why both the **Capture Policy Scope %** and the **64 MB Flow Truncation %** knobs exist, their mathematical foundation, and why pre-calibrated **Workload Presets** are utilized during customer discovery.

---

### 1. The Two Distinct Reduction Stages

Network traffic does not enter PCAP storage as a 1:1 replica of raw wire egress. Bandwidth is reduced through two fundamentally distinct filters:

```
[ Gross Authenticated ZCC Egress ]
               │
               ▼  (Stage 1: Policy Scope % - Administrative Selection)
[ Policy-Matched Wire Traffic ]
               │
               ▼  (Stage 2: 64 MB Flow Truncation % - Service Edge Engine Behavior)
[ Net Billable PCAPNG Ingest Stored in S3 / Azure Blob ]
```

---

#### Stage 1: Capture Policy Scope (`scope` %) — Administrative Selection
* **What it is:** The percentage of authenticated ZCC traffic that matches the customer's ZIA Traffic Capture policies.
* **Why it exists:** Organizations almost never record 100% of network traffic. SecOps teams intentionally exclude trusted, high-bandwidth domains from capture (e.g., Microsoft 365, Zoom video, Windows Updates, corporate CDN traffic, and sanctioned backup streams).
* **Field Baselines:**
  * **Standard Enterprise (50%):** Targeted security policies capturing web, DNS, API calls, and suspicious categories while bypassing trusted enterprise SaaS.
  * **High-Risk / Crown Jewels (15%):** Strictly taps high-value target subnets, finance enclaves, DMZs, or executive data paths.
  * **Full Wire (100%):** Captures all egress across the tenant with zero policy bypass.

---

#### Stage 2: 64 MB Flow Truncation Ceiling (`discount` %) — Service Edge Engine Behavior
* **What it is:** The percentage of scoped bytes that are automatically dropped because single connections exceed the hard 64 MB Service Edge capture ceiling.
* **Why it exists:** Standard packet capture systems suffer catastrophic storage bloat from multi-gigabyte ISO downloads, streaming media, and bulk file transfers. PCAP 3.0 implements an immutable architectural rule: **once an individual TCP or UDP session transfers 64 MB of data, the Service Edge tap closes for that session.**
* **Forensic Integrity:** The initial 64 MB captures 100% of forensic security artifacts (TCP 3-way handshakes, TLS Client/Server Hello negotiation, X.509 certificates, HTTP request headers, and early payload behavioral telemetry). Only trailing, repetitive data payload bytes are discarded.
* **Mathematical Basis (The Pareto Principle):** Per empirical enterprise traffic studies (and Pareto 80/20 distributions), **65% to 80% of total network bytes** reside within the top 5% to 10% of large stream connections (>64 MB). Discarding bytes beyond the 64 MB cutoff eliminates bulk data while retaining complete security metadata.

---

### 2. Sizing Formula & Mathematical Derivation

The net PCAPNG volume written to customer object storage and measured against the tenant quota pool is derived deterministically:

$$\text{Net Billable Ingest (GB/mo)} = \text{Gross Monthly Egress} \times \left(\frac{\text{Policy Scope \%}}{100}\right) \times \left(1 - \frac{\text{64MB Truncation \%}}{100}\right)$$

$$\text{Tenant Base Pool (GB/mo)} = \text{Licensed Seats} \times 8\text{ GB/seat/month}$$

$$\text{Required Add-on SKU (GB)} = \max\left(0, \lceil \text{Net Ingest} - \text{Tenant Base Pool} \rceil\right)$$

---

### 3. Worked Sizing Example

**Customer Baseline:**
* **Licensed ZIA Seats:** 5,000 users
* **Daily Authenticated ZCC Egress:** 2,000 GB/day (400 MB/user/day)
* **Traffic Profile:** Standard Enterprise (`scope: 50%`, `discount: 65%`)
* **Included Base Pool:** $5,000 \times 8\text{ GB} = \mathbf{40,000\text{ GB/month}}$ (39.1 TB)

**Calculation Steps:**
1. **Gross Monthly Egress:** $2,000\text{ GB/day} \times 30\text{ days} = \mathbf{60,000\text{ GB/month}}$
2. **Policy-Scoped Wire (50%):** $60,000 \times 0.50 = \mathbf{30,000\text{ GB/month}}$
3. **Net PCAPNG Ingest (65% 64MB Haircut):** $30,000 \times (1 - 0.65) = \mathbf{10,500\text{ GB/month}}$ (350 GB/day)
4. **Tenant Base Pool Utilization:** $\frac{10,500}{40,000} = \mathbf{26.25\%}$
5. **CPQ BOM Output:**
   * **Base SKU:** `ZIA_TRAFFIC_CAPTURE_ADVANCE` &times; 5,000 seats ($0 overage)
   * **Add-On SKU:** `ZIA-TRAFFIC-CAP-EXTRAGB-PRE` = 0 GB required.

---

### 4. Why Presets Are Configured in the Sizing Tool

During live customer scoping calls, Sales Engineers cannot expect customer network directors to produce instant flow-depth histogram analyses. 

The pre-calibrated **Workload Presets** map real-world enterprise environments directly to defensible baseline values:

| Preset Profile | Policy Scope (`scope`) | 64MB Cutoff (`discount`) | Use Case Description |
| :--- | :---: | :---: | :--- |
| **Standard Enterprise** | **50%** | **65%** | General enterprise workforce with typical web, SaaS, and collaboration traffic. |
| **High-Risk / Crown Jewels** | **15%** | **65%** | Targeted inspection on financial, HR, DMZ, or executive data paths. |
| **Full Wire Inspection** | **100%** | **65%** | Comprehensive Zero Trust recording across all authenticated user egress. |
| **SaaS / Developer Enclave** | **50%** | **20%** | API-dense, microservice, and high-entropy web calls with minimal bulk video streaming. |
| **Heavy Media / Data Center** | **50%** | **80%** | High volume of large file transfers, ISO distribution, and backup replication. |
| **Custom (Advanced)** | *Manual* | *Manual* | Granular sliders for custom policy scoping and tailored flow depth models. |

---

### Conclusion & Recommendation

The two-knob architecture maintains absolute technical fidelity: **Policy Scope** reflects the customer's business intent, while **64 MB Flow Truncation** reflects the physical operational characteristics of the Zscaler Service Edge capture tap. Combining these parameters prevents massive over-quoting of customer storage and delivers accurate, audit-ready CPQ Bill of Materials.
