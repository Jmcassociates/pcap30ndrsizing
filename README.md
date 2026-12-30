# Zscaler PCAP 3.0 (Traffic Capture for NDR) BOM & Storage Sizing Calculator v2.3
**Official Product Management & Sales Engineering Sizing Model**

---

## 1. Overview and Purpose

The Zscaler PCAP 3.0 BOM & Storage Sizing Calculator v2.3 is a standalone, client-side architectural modeling tool designed for Federal and Enterprise Solutions Architects, SEs, Product Managers, and Account Executives. The application models network traffic capture volumes across ZIA Service Edges, applies official Product Management topology reduction factors, estimates customer cloud storage footprints, and generates exact BOM SKU quantities for CPQ and procurement pipelines.

The sizing engine incorporates the official PCAP 3.0 sizing formula defined by Product Management (Abhishek Gupta), sizing strictly against Authenticated ZCC traffic, deducting Streaming Media bypass, and applying customer deployment topology factors (Cloud DC Only 50%, Cloud DC + PZEN 30%, and Only PZEN 0%).

The application runs natively in any modern web browser without requiring backend servers, Node.js build pipelines, external databases, or network telemetry backchannels.

---

## 2. Hardcoded Architectural Constants

The calculation engine enforces immutable Zscaler Service Edge shared-memory capture constraints:

1. **Maximum Flow Capture Depth (`MAX_FLOW_DEPTH_MB = 64`)**: Packet capture taps automatically halt for an individual TCP or UDP flow once that connection reaches 64 MB. Handshakes, TLS negotiation certificates, protocol headers, and early payload behavioral data are fully preserved for NDR analysis while discarding trailing multi-gigabyte data streams (e.g., video streaming, OS image downloads, massive file backups).
2. **PCAPNG File Chunk Size (`MAX_FILE_CHUNK_MB = 32`)**: Flushed PCAPNG file chunks are capped at 32 MB in Service Edge shared memory before streaming to cloud storage.
3. **Buffer Idle Flush Timer (`MAX_BUFFER_TIMEOUT_MIN = 5`)**: Incomplete PCAPNG file chunks automatically flush to cloud storage after 5 minutes of idle inactivity.
4. **In-Memory FIFO Queue Ceiling (`MAX_FIFO_QUEUE_FILES = 3`)**: Service Edges utilize zero local disk storage. Up to 3 in-memory chunks (32 MB each) are buffered per tenant in shared memory before direct streaming to customer object storage.
5. **Tenant Base SLA Quota (`BASE_POOL_GB_PER_USER = 8`)**: Each licensed user seat under the Advanced NDR SKU contributes **8 GB per month** to a shared, enterprise-wide tenant capture pool (e.g., 5,000 seats = 40,000 GB / 39.1 TB/month). Sizing applies strictly to authenticated egress forwarded via Zscaler Client Connector (ZCC).
6. **Billing Cycle Standard (`BILLING_CYCLE_DAYS = 30`)**: Standard monthly calendar multiplier.

---

## 3. Telemetry Sourcing for SEs

To extract baseline discovery parameters from production tenant telemetry:

1. **Authenticated Monthly Egress per User**: Navigate strictly to `Maestro -> Account Explorer -> Traffic -> ZIA Auth`. Divide total monthly authenticated egress volume by active licensed user seats (or use the Maestro Total Ingest toggle in the calculator).
   *Critical SE Sourcing Rule: Do not use ZIA Analytics / Web Insights for ZCC authenticated user traffic. Web Insights reports aggregate datacenter and location egress only and cannot isolate individual ZCC authenticated user tokens.*
2. **Streaming Media Bandwidth**: In `ZIA Web Insights -> Bandwidth`, filter by `Network Application Category = Streaming Media` over the prior 30 days to determine streaming GB/user/month (recommended baseline: 2 GB/user/month).
3. **Unauthenticated / GRE Traffic Policy**: Do not size or quote PCAP 3.0 for unauthenticated traffic or raw GRE/IPsec tunnels. Route all unauthenticated capture requests directly to Product Management for architectural review.

---

## 4. The 4-Step PM Sizing Derivation Funnel

The sizing model applies a deterministic 4-step reduction process:

```
[ Step 1: Net Baseline ]
Net Baseline = max(0, Gross Auth GB/user/mo - 8 GB Base SLA)

[ Step 2: Streaming Deduction ]
Eligible Extra GB = max(0, Net Baseline - Streaming Media GB/user/mo)

[ Step 3: Topology Multiplier ]
Extra GB/user/mo = Eligible Extra GB * Topology Multiplier
  - Cloud DC Only: 50% Multiplier (64 MB cutoff drops trailing bulk flows)
  - Cloud DC + PZEN (Hybrid): 30% Multiplier (PZEN hardware offload + 64 MB cutoff)
  - Only PZEN (100% On-Prem): 0% Multiplier (0 Extra GB SKU needed)

[ Step 4: CPQ BOM Generation ]
Base SKU Qty = Licensed User Seats (1:1 match)
Extra GB SKU Qty = Extra GB/user/mo * Licensed User Seats
```

---

## 5. Deployment Topologies Explained

### 5.1 Cloud DC Only (50% Multiplier)
All authenticated traffic is processed by public Zscaler Cloud Data Centers. Because Zscaler terminates packet capture after 64 MB per individual connection, bulk file transfers and prolonged downloads are truncated while preserving security handshakes and metadata. This operational characteristic reduces eligible overage volume by 50%.

### 5.2 Cloud DC + PZEN / Hybrid (30% Multiplier)
A hybrid architecture where branch and campus traffic processes through on-premises Private ZIA Service Edges (PZEN). Traffic captured directly on customer-owned PZEN hardware does not consume Zscaler cloud capture infrastructure. Combined with the 64 MB cloud flow truncation ceiling, billable cloud extra volume drops to 30%.

### 5.3 Only PZEN / 100% On-Prem (0% Multiplier)
In an entirely on-premises PZEN environment, packet capture execution occurs entirely on customer hardware. The tenant requires only the base `ZIA_TRAFFIC_CAPTURE_ADVANCE` SKU. Zero add-on Extra GB SKUs (`ZIA-TRAFFIC-CAP-EXTRAGB-PRE`) are required.

---

## 6. Official CPQ BOM and Customer Infrastructure Boundaries

| Part Number | Description | Required Quantity | Licensing Metric |
| :--- | :--- | :--- | :--- |
| `ZIA_TRAFFIC_CAPTURE_ADVANCE` | Zscaler Traffic Capture for NDR (PCAP 3.0) Base Tier | Total Licensed User Count | Per User / Month (Includes 8 GB Base SLA) |
| `ZIA-TRAFFIC-CAP-EXTRAGB-PRE` | Extra Traffic Capture Storage & Ingestion | Extra GB/user/mo &times; Users | Per Extra GB / Month (Pooled Tenant Quota) |

### 6.1 Third-Party Storage and On-Premises (BYOS) Retention
All storage retention metrics and dollar estimates rendered in the calculator represent **third-party customer infrastructure** (AWS S3, Azure Blob, Google Cloud Storage, or On-Premises Splunk/SAN/NAS).
- **Zscaler Billing Boundary:** Zscaler quotes and bills strictly for the two software SKUs above. S3/Blob storage costs, network egress, and NDR sensor licenses are customer/vendor-managed and have zero bearing on Zscaler commercial invoicing.
- **On-Premises / BYOS Retention:** When customers direct captured PCAPNG streams to on-premises SIEM/NDR instances (e.g., Splunk On-Prem, private MinIO, local SAN/NAS), cloud object storage costs drop to **$0.00 / month**. The customer incurs zero additional cloud storage fees.

---

## 7. Mathematical Calculation Reference

```text
basePoolGb             = userCount * 8
netBaselineGbUser      = max(0, grossAuthGbUser - 8)
eligibleExtraGbUser    = max(0, netBaselineGbUser - streamingGbUser)
extraGbPerUser         = eligibleExtraGbUser * topologyMultiplier
totalExtraGbSkuQty     = round(extraGbPerUser * userCount)

totalMonthlyPcapGb     = basePoolGb + (extraGbPerUser * userCount)
dailyPcapGb            = totalMonthlyPcapGb / 30
hotStorageGb           = dailyPcapGb * retentionDays
hotStorageTb           = hotStorageGb / 1024
monthlyStorageCost     = hotStorageGb * storageRatePerGb
```

---

## 8. Repository Acquisition and Setup

### 8.1 Clone the Repository
```bash
git clone https://github.com/Jmcassociates/pcap30ndrsizing.git
cd pcap30ndrsizing
```

### 8.2 Execution Procedures
Open `pcap30calc-v2-3.html` directly in any modern browser:
- **macOS**: `open pcap30calc-v2-3.html`
- **Linux**: `xdg-open pcap30calc-v2-3.html`
- **Windows**: `start pcap30calc-v2-3.html`

Alternatively, serve over standard HTTP:
```bash
python3 -m http.server 8080
```
Navigate to `http://localhost:8080/pcap30calc-v2-3.html`.

---

## 9. Version History and Archive

| Version | Release Artifact | Key Architectural Updates |
| :--- | :--- | :--- |
| **v2.3 (Current)** | `pcap30calc-v2-3.html` | Enforced Maestro-exclusive telemetry for ZCC authenticated usage (explicitly documenting that ZIA Web Insights measures location/datacenter traffic only); added On-Premises / BYOS storage retention model ($0.00 cloud storage cost for Splunk On-Prem, MinIO, SAN/NAS); added explicit Customer Infrastructure TCO boundary disclaimers across BOM and KPI cards. |
| **v2.2** | `archive/pcap30calc-v2-2.html` | Added bidirectional Maestro monthly total ingest calculator with live GB/TB unit toggle; added ExtraHop NDR engine; integrated NDR-to-Cloud storage compatibility filtering (Vectra AI constrained to AWS/Azure); added Custom Policy Scope interactive formula guide and quick presets; purged redundant `index.html`. |
| **v2.1** | `archive/pcap30calc-v2-1.html` | Implemented official Product Management 3-Topology sizing formula (Abhishek Gupta); authenticated ZCC baseline, 8 GB base SLA pooled quota, streaming deduction, and 64 MB flow cutoff reduction factors. |
| **v2.0** | `pcap30calc-v2-0.html` | Initial field sizing prototype with dynamic retention storage modeling and CPQ BOM output. |

*Note: Past releases are permanently archived in the `/archive` folder and Git tags (`v2.1`, `v2.2`, `v2.3`). To retrieve an exact historical release, open the corresponding file from `/archive` or checkout from GitHub Releases/Tags view.*

---

## 10. Security and Compliance Notice

The calculator executes all calculations locally within browser memory. No customer parameters, network telemetry, or discovery metrics are stored or transmitted across external networks.
