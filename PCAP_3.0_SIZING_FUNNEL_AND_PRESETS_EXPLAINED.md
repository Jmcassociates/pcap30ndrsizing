# Technical Memo: Zscaler PCAP 3.0 Sizing Model & Topology Reduction Architecture

**To:** Abhishek Gupta, Product Management (PCAP / NDR)  
**From:** James McCabe, Federal Solutions Architect, Zscaler Government Solutions (jmccabe@zscaler.com)  
**Date:** December 17, 2026  
**Subject:** Technical Explanation: PCAP 3.0 Sizing Formula, Streaming Deductions, and Deployment Topologies  

---

### Executive Summary

To accurately model tenant ingestion and determine CPQ BOM SKU requirements for Zscaler Traffic Capture for NDR (PCAP 3.0), the calculator employs the official Product Management sizing derivation funnel.

This document clarifies the four-step calculation process, the mathematical rationale behind deployment topology reduction factors (50%, 30%, and 0%), and the field procedure for Sales Engineers extracting discovery metrics from production telemetry.

---

### 1. Telemetry Sourcing and Scope Boundary

Sizing applies exclusively to authenticated user traffic forwarded from managed endpoints running Zscaler Client Connector (ZCC).

1. **Gross Authenticated Bandwidth**: Extracted strictly from `Maestro -> Account Explorer -> Traffic -> ZIA Auth`. The monthly total is divided by active licensed seats to determine Gross Auth GB/user/month (or input directly via the Maestro Ingest Mode). *Note: ZIA Analytics / Web Insights cannot be used for ZCC auth traffic as it only measures location/datacenter aggregate traffic.*
2. **Streaming Media Volume**: Extracted from `ZIA Web Insights -> Bandwidth` filtered by `Network Application Category = Streaming Media` over a 30-day window (standard baseline: 2 GB/user/month).
3. **Unauthenticated / Tunnel Egress**: Unauthenticated traffic and raw GRE/IPsec tunnel flows are explicitly excluded from standard sizing. All unauthenticated capture opportunities must be routed to Product Management for scoping review.

---

### 2. The Four-Step Sizing Derivation Funnel

The sizing engine calculates billable Extra GB add-on SKUs through four sequential operations:

```
[ Step 1: Net Baseline Calculation ]
Net Baseline = max(0, Gross Auth GB/user/mo - 8 GB Base SLA)

[ Step 2: Streaming Protocol Deduction ]
Eligible Extra GB = max(0, Net Baseline - Streaming Media GB/user/mo)

[ Step 3: Deployment Topology Multiplier ]
Extra GB/user/mo = Eligible Extra GB * Topology Multiplier
  - Cloud DC Only (50% Multiplier)
  - Cloud DC + PZEN / Hybrid (30% Multiplier)
  - Only PZEN / 100% On-Prem (0% Multiplier)

[ Step 4: CPQ BOM Quantity Derivation ]
Base SKU Qty = Licensed User Seats (1:1 match)
Extra GB SKU Qty = Extra GB/user/mo * Licensed User Seats
```

---

### 3. Deployment Topologies and Reduction Multipliers

#### 3.1 Cloud DC Only (50% Multiplier)
* **Architecture:** 100% of authenticated traffic is inspected and captured within public Zscaler Cloud Data Centers.
* **Reduction Factor:** 50% ($0.50$).
* **Technical Rationale:** Zscaler enforces an architectural ceiling of 64 MB per individual TCP/UDP flow. While initial connection handshakes, TLS certificates, and protocol metadata are fully captured for NDR forensics, bulk data transfer streams beyond 64 MB are truncated. This flow truncation cuts remaining eligible overage volume in half.

#### 3.2 Cloud DC + PZEN / Hybrid (30% Multiplier)
* **Architecture:** Branch offices and campus traffic process locally through customer-owned Private ZIA Service Edges (PZEN), while roaming endpoints utilize public Zscaler Cloud DCs.
* **Reduction Factor:** 30% ($0.30$).
* **Technical Rationale:** Traffic processed locally on customer PZEN hardware does not consume cloud capture infrastructure. Combined with the 64 MB flow cutoff for cloud-directed traffic, the effective billable cloud overage multiplier drops to 30%.

#### 3.3 Only PZEN / 100% On-Prem (0% Multiplier)
* **Architecture:** Entire enterprise workforce egresses through customer-hosted Private ZIA Service Edges.
* **Reduction Factor:** 0% ($0.00$).
* **Technical Rationale:** Because all packet capture execution is handled by customer hardware, zero cloud ingestion overhead is incurred. The tenant requires only the base `ZIA_TRAFFIC_CAPTURE_ADVANCE` SKU, requiring 0 units of the add-on `ZIA-TRAFFIC-CAP-EXTRAGB-PRE` SKU.

---

### 4. Mathematical Sizing Formula

$$\text{Net Baseline (GB/user/mo)} = \max\left(0, \text{Gross Auth GB/user/mo} - 8\right)$$

$$\text{Eligible Extra (GB/user/mo)} = \max\left(0, \text{Net Baseline} - \text{Streaming Media GB/user/mo}\right)$$

$$\text{Extra GB/user/mo} = \text{Eligible Extra} \times \text{Topology Multiplier}$$

$$\text{Total Extra SKU Qty} = \text{Extra GB/user/mo} \times \text{Licensed User Seats}$$

---

### 5. Worked Validation Examples

**Baseline Parameters:**
* Licensed Seats: 5,000 users
* Gross Auth Usage: 20 GB/user/month
* Base SLA Quota: 8 GB/user/month
* Step 1 Net Baseline: $20 - 8 = 12\text{ GB/user/month}$
* Streaming Bypass: 2 GB/user/month
* Step 2 Eligible Extra: $12 - 2 = 10\text{ GB/user/month}$

#### Scenario A: Cloud DC Only
* Step 3 Extra GB/user/mo: $10 \times 0.50 = \mathbf{5\text{ GB/user/month}}$
* Step 4 CPQ BOM:
  * `ZIA_TRAFFIC_CAPTURE_ADVANCE`: 5,000 seats
  * `ZIA-TRAFFIC-CAP-EXTRAGB-PRE`: 25,000 GB

#### Scenario B: Cloud DC + PZEN (Hybrid)
* Step 3 Extra GB/user/mo: $10 \times 0.30 = \mathbf{3\text{ GB/user/month}}$
* Step 4 CPQ BOM:
  * `ZIA_TRAFFIC_CAPTURE_ADVANCE`: 5,000 seats
  * `ZIA-TRAFFIC-CAP-EXTRAGB-PRE`: 15,000 GB

#### Scenario C: Only PZEN (100% On-Prem)
* Step 3 Extra GB/user/mo: $10 \times 0.00 = \mathbf{0\text{ GB/user/month}}$
* Step 4 CPQ BOM:
  * `ZIA_TRAFFIC_CAPTURE_ADVANCE`: 5,000 seats
  * `ZIA-TRAFFIC-CAP-EXTRAGB-PRE`: 0 GB

---

### 6. Customer Storage and On-Premises (BYOS) Retention Boundary

* **Customer TCO Estimate Only:** All cloud object storage (AWS S3, Azure Blob, GCS) and on-premises retention costs (Splunk On-Prem, MinIO S3, SAN/NAS) represent third-party customer infrastructure expenses. They are calculated solely as an advisory courtesy for customer TCO forecasting and have zero impact on Zscaler commercial billing.
* **On-Premises / BYOS Ingest:** When customers direct captured PCAPNG chunks into on-premises SIEM/NDR storage (e.g., Splunk on-prem or local storage arrays), cloud storage overhead is **$0.00 / month**. ($0 Overage)

---

### 6. Official CPQ BOM

| Part Number | Description | Required Quantity | Licensing Metric |
| :--- | :--- | :--- | :--- |
| `ZIA_TRAFFIC_CAPTURE_ADVANCE` | Zscaler Traffic Capture for NDR (PCAP 3.0) Base Tier | Total Licensed User Count | Per User / Month (Includes 8 GB Base SLA) |
| `ZIA-TRAFFIC-CAP-EXTRAGB-PRE` | Extra Traffic Capture Storage & Ingestion | Extra GB/user/mo &times; Users | Per Extra GB / Month (Pooled Tenant Quota) |

*Note: Object storage infrastructure costs (AWS S3, Azure Blob, GCP Cloud Storage) and NDR sensor licensing costs are customer-managed and vary by NDR vendor.*
