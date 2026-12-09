# Zscaler PCAP 3.0 (Traffic Capture for NDR) BOM & Storage Sizing Calculator v2.0
**Streamlined Executive & Sales Engineering Edition**

---

## 1. Overview and Purpose

The Zscaler PCAP 3.0 BOM & Storage Sizing Calculator v2.0 is a standalone, client-side architectural modeling tool designed for Federal and Enterprise Solutions Architects, Sales Engineers, Product Managers, and Security Executives. The application models network traffic capture volumes across Zscaler Internet Access (ZIA) Service Edges, applies mathematical flow truncation rules, estimates customer cloud storage footprints, and generates exact Bill of Materials (BOM) SKU quantities for CPQ and procurement pipelines.

The v2.0 edition introduces a **2-Tier Progressive Disclosure** interface: an **Executive Quick Sizer** (4 primary variables &rarr; 4 Hero KPI Cards &rarr; Official CPQ BOM Scorecard) as default, paired with an on-demand **Advanced Mode** drawer for granular custom scoping and Cloud/NDR ecosystem destination selection.

The application runs natively in any modern web browser without requiring backend servers, Node.js build pipelines, external databases, or network telemetry backchannels.

---

## 2. Hardcoded Architectural Constants

The calculation engine enforces immutable Zscaler Service Edge shared-memory capture constraints:

1. **Maximum Flow Capture Depth (`MAX_FLOW_DEPTH_MB = 64`)**: Packet capture taps automatically halt for an individual TCP or UDP flow once that connection reaches 64 MB. Handshakes, TLS negotiation certificates, protocol headers, and early payload behavioral data are fully preserved for NDR analysis while discarding trailing multi-gigabyte data streams (e.g., video streaming, OS image downloads, massive file backups).
2. **PCAPNG File Chunk Size (`MAX_FILE_CHUNK_MB = 32`)**: Flushed PCAPNG file chunks are capped at 32 MB in Service Edge shared memory before streaming to cloud storage.
3. **Buffer Idle Flush Timer (`MAX_BUFFER_TIMEOUT_MIN = 5`)**: Incomplete PCAPNG file chunks automatically flush to cloud storage after 5 minutes of idle inactivity.
4. **In-Memory FIFO Queue Ceiling (`MAX_FIFO_QUEUE_FILES = 3`)**: Service Edges utilize zero local disk storage. Up to 3 in-memory chunks (32 MB each) are buffered per tenant in shared memory before direct streaming to customer object storage.
5. **Tenant Pooled Quota (`BASE_POOL_GB_PER_USER = 8`)**: Each licensed user seat under the Advanced NDR SKU contributes **8 GB per month** to a shared, enterprise-wide tenant capture pool (e.g., 5,000 seats = 40,000 GB / ~39.1 TB/month). Captured traffic is strictly authenticated egress forwarded via Zscaler Client Connector (ZCC).
6. **Billing Cycle Standard (`BILLING_CYCLE_DAYS = 30`)**: Standard monthly calendar multiplier.

---

## 3. Repository Acquisition and Setup

### 3.1 Clone the Repository
Clone the repository using Git:
```bash
git clone https://github.com/Jmcassociates/pcap30ndrsizing.git
cd pcap30ndrsizing
```

### 3.2 Direct Download Option
To deploy without Git:
1. Download `pcap30calc-V2.html` directly to the local workstation.
2. Place `pcap30calc-V2.html` in any local working directory.

### 3.3 Execution Procedures

Because the application is compiled as a single self-contained HTML5 file loading standard CDNs (Tailwind CSS, React 18, Babel Standalone), zero build steps or package installations are required.

#### Option A: Direct File Execution (Recommended for Field Use)
Open `pcap30calc-V2.html` directly in any standard browser:
- **macOS**: `open pcap30calc-V2.html`
- **Linux**: `xdg-open pcap30calc-V2.html`
- **Windows**: `start pcap30calc-V2.html`

#### Option B: Local Web Server
To serve over standard HTTP:
```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```
Navigate to `http://localhost:8080/pcap30calc-V2.html` in the browser.

---

## 4. Operational Guide: How to Use the Calculator v2.0

### 4.1 Tier 1: Core Sizing Inputs (The 4-Variable Primary Grid)

The top discovery card provides four essential discovery inputs with synchronized numeric fields, range sliders, and in-line contextual `(?)` popover guides:

1. **Licensed ZIA Seats (`userCount`)**: Enter the customer's total licensed ZIA user count (minimum: 1, maximum: 500,000). The Advanced NDR capture SKU requires a 1:1 match with core ZIA user licensing. Base quota generated: `userCount * 8 GB/month`.
2. **Authenticated ZCC Daily Egress (`dailyEgressGb`)**: Enter the customer's total daily outbound authenticated bandwidth in GB/day forwarded via Zscaler Client Connector (ZCC) to ZIA. (PCAP 3.0 captures strictly authenticated ZCC traffic).
3. **Workload Traffic Profile (`presetId`)**: Select from pre-calibrated enterprise traffic profiles:
   - **Standard Enterprise (Recommended)**: 50% policy scope, 65% elephant flow cutoff.
   - **High-Risk / Crown Jewels**: 15% policy scope, 65% elephant flow cutoff.
   - **Full Wire Inspection**: 100% policy scope, 65% elephant flow cutoff.
   - **SaaS / Web / Developer Enclave**: 50% policy scope, 20% elephant flow cutoff.
   - **Heavy Media / Bulk Data Center**: 50% policy scope, 80% elephant flow cutoff.
   - **Custom**: Unlocks manual slider adjustment.
4. **Cloud Retention Window (`retentionDays`)**: Select or enter cloud storage retention (0 to 365 days):
   - **0 Days (Ephemeral NDR Passthrough)**: S3 acts as a transient pass-through for immediate NDR ingest with $0 long-term storage overhead.
   - **14–365+ Days**: Retention window for SOC forensic replay and compliance archive sizing.

---

### 4.2 Tier 2: Advanced Mode Drawer (On-Demand)

Click **⚡ Advanced Mode** to expand granular sliders and ecosystem destination picklists:
- **Custom Policy Capture Scope Slider**: 1% to 100% granular selection.
- **Custom 64 MB Flow Cutoff Haircut Slider**: 0% to 90% granular selection.
- **Step 6 Cloud Storage Destination**: Select between AWS S3 (with SSE-KMS / SSE-C), Microsoft Azure Blob Storage, or Google Cloud Storage.
- **Consuming NDR Analytics Engine**: Select Vectra AI, Corelight, Darktrace, Gigamon, or Custom SIEM.
- **Target Storage Cost Tier**: Select between AWS S3 Standard ($0.023/GB), S3-IA ($0.0125/GB), Azure Blob Hot ($0.018/GB), Azure Blob Cool ($0.010/GB), GCP Standard ($0.020/GB), or Splunk / Cloud Ingest ($0.150/GB).

---

### 4.3 Output Panels and Real-Time Sizing Analysis

#### 1. Hero KPI Cards
- **Included Base Pool**: Total included monthly quota (`userCount * 8 GB`) in TB/month.
- **Net Captured Ingest**: Actual billable PCAPNG volume in TB/month and % utilization of included base pool.
- **CPQ BOM Status**: Highlights `$0 Overage (100% Covered)` or flags required add-on capacity.
- **Cloud Bucket Footprint**: S3/Blob storage capacity sizing and estimated monthly cloud storage cost.

#### 2. Tenant Base Pool Utilization Gauge with Zero-Overage Auto-Fix
- **Green (< 75%)**: Substantial base quota headroom.
- **Amber (75% - 100%)**: Nearing base quota limit.
- **Red (> 100%)**: Base pool exceeded. An interactive banner calculates the exact policy scope target percentage needed to bring overage down to $0. Click **Auto-Fix** to calibrate policy scope automatically.

#### 3. Official CPQ Bill of Materials (BOM) Scorecard
- **`ZIA_TRAFFIC_CAPTURE_ADVANCE`**: Core subscription SKU matching user seats 1:1, including 8 GB/seat/month.
- **`ZIA-TRAFFIC-CAP-EXTRAGB-PRE`**: Extra capacity add-on SKU indicating required overage capacity in GB/month (or confirming 0 GB required).

---

### 4.4 Data Export & Collaboration Tools

- **Copy Brief**: Copies all discovery parameters, mathematical telemetry, BOM line items, and architectural caveats to the system clipboard using dual-format MIME encoding (rich HTML table for emails/SFDC notes, and clean text for terminal/plain text).
- **Export CSV**: Downloads an RFC-compliant CSV file (`Zscaler_PCAP3_BOM_Sizing_<Date>.csv`) for CPQ and spreadsheet ingestion.
- **Print / PDF**: Hardened `@media print` stylesheets scaled cleanly for 8.5&times;11 letter portrait with zero clipping.

---

## 5. Mathematical Calculation Reference

The following equations govern the deterministic v2.0 sizing engine:

```text
basePoolGb             = userCount * 8
monthlyRawGb           = dailyEgressGb * 30
scopedWireGb           = monthlyRawGb * (policyScopePct / 100)
droppedElephantGb      = scopedWireGb * (truncationDiscountPct / 100)
actualPcapGb           = scopedWireGb - droppedElephantGb
dailyPcapGb            = actualPcapGb / 30
estimatedMonthlyFiles  = ceil((actualPcapGb * 1024) / 32)
poolUtilizationPct     = (actualPcapGb / basePoolGb) * 100
overageGb              = max(0, ceil(actualPcapGb - basePoolGb))
hotStorageGb           = dailyPcapGb * retentionDays
hotStorageTb           = hotStorageGb / 1024
monthlyStorageCost     = hotStorageGb * storageRatePerGb
```

---

## 6. Security and Compliance Notice

The calculator executes all calculations locally within browser memory. No customer parameters, network telemetry, or discovery metrics are stored or transmitted across external networks.
