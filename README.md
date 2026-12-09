# Zscaler PCAP 3.0 (Traffic Capture for NDR) BOM & Storage Sizing Calculator

## 1. Overview and Purpose

The Zscaler PCAP 3.0 BOM & Storage Sizing Calculator is a standalone, client-side architectural modeling tool designed for Federal and Enterprise Solutions Architects, Sales Engineers, and Security Executives. The application models network traffic capture volumes across Zscaler Internet Access (ZIA) Service Edges, applies mathematical flow truncation rules, estimates customer cloud storage footprints, and generates exact Bill of Materials (BOM) SKU quantities for CPQ and procurement pipelines.

The application runs natively in any modern web browser without requiring backend servers, Node.js build pipelines, external databases, or network telemetry backchannels.

---

## 2. Hardcoded Architectural Constants

The calculation engine enforces immutable Zscaler Service Edge shared-memory capture constraints:

1. **Maximum Flow Capture Depth (`MAX_FLOW_DEPTH_MB = 64`)**: Packet capture taps automatically halt for an individual TCP or UDP flow once that connection reaches 64 MB. Handshakes, TLS negotiation certificates, protocol headers, and early payload behavioral data are fully preserved for NDR analysis while discarding trailing multi-gigabyte data streams (e.g., video streaming, OS image downloads, massive file backups).
2. **PCAPNG File Chunk Size (`MAX_FILE_CHUNK_MB = 32`)**: Flushed PCAPNG file chunks are capped at 32 MB in Service Edge shared memory before streaming to cloud storage.
3. **Buffer Idle Flush Timer (`MAX_BUFFER_TIMEOUT_MIN = 5`)**: Incomplete PCAPNG file chunks automatically flush to cloud storage after 5 minutes of idle inactivity.
4. **In-Memory FIFO Queue Ceiling (`MAX_FIFO_QUEUE_FILES = 3`)**: Service Edges utilize zero local disk storage. Up to 3 in-memory chunks (32 MB each) are buffered per tenant in shared memory before direct streaming to customer object storage.
5. **Tenant Pooled Quota (`BASE_POOL_GB_PER_USER = 8`)**: Each licensed user seat under the Advanced NDR SKU contributes 8 GB per month to a shared, enterprise-wide tenant capture pool (e.g. 5,000 seats = 40,000 GB / ~39.1 TB/month). Captured traffic is strictly authenticated egress forwarded via Zscaler Client Connector (ZCC).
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
1. Download `pcap30calc.html` directly to the local workstation.
2. Place `pcap30calc.html` in any local working directory.

### 3.3 Execution Procedures

Because the application is compiled as a single self-contained HTML5 file loading standard CDNs (Tailwind CSS, React 18, Babel Standalone, Lucide Icons), zero build steps or package installations are required.

#### Option A: Direct File Execution (Recommended for Field Use)
Open `pcap30calc.html` directly in any standard browser:
- **macOS**: `open pcap30calc.html`
- **Linux**: `xdg-open pcap30calc.html`
- **Windows**: `start pcap30calc.html`

#### Option B: Local Web Server
To serve over standard HTTP:
```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```
Navigate to `http://localhost:8080` in the browser.

---

## 4. Operational Guide: How to Use the Calculator

### 4.1 Discovery Inputs & Built-in Navigation Menus

The top navigation bar provides instant access to guidance and developer metadata:
- **Help & Manual (`HelpModal`)**: Tabbed reference modal covering the calculator's core purpose, the mathematical and architectural logic (flow truncation, shared-memory buffering, S3/Blob storage overhead vs OS cluster slack), step-by-step usage procedures, and the telemetry discovery field guide.
- **About Modal (`AboutModal`)**: Documents lead architectural ownership by James McCabe (Federal Solutions Architect, Zscaler Government Solutions) and provides direct email contact (`jmccabe@zscaler.com` with subject `PCAP 3.0 Calc. Question`).

The left discovery panel provides six discovery inputs with synchronized numeric fields, sliders, and interactive discovery guidance:
- **Contextual Help Popovers `(?)`**: Prominent blue help icons next to each parameter expand inline discovery guidance detailing expected values, telemetry sources (ZIA Web Insights, NGFW egress logs, SOC retention SLAs, and CPQ contracts), and architectural sizing impacts.

1. **Licensed ZIA User Seats (`userCount`)**: Enter the total count of ZIA licensed users (minimum: 1, maximum: 500,000). The Advanced NDR capture SKU requires a 1:1 match with core ZIA user licensing. Source: ZIA Admin Portal (`Administration > Company Profile`) or CPQ Order Form. Baseline quota: `userCount * 8 GB/month`.
2. **Authenticated ZCC Daily Egress (`dailyEgressGb`)**: Enter the customer's total daily outbound authenticated bandwidth in GB/day forwarded via Zscaler Client Connector (ZCC) to ZIA. (PCAP 3.0 captures strictly authenticated ZCC traffic). Source: ZIA Web Insights (`Analytics > Web Insights > Bandwidth`, filtered by Authenticated Users) or endpoint network telemetry.
3. **Capture Policy Scope % (`policyScopePct`)**: Select or enter the percentage of total wire traffic subject to PCAP 3.0 capture based on ZIA Control Capture policy definitions (ports, protocols, high-risk subnets, threat profiles). Source: SOC Lead / CISO threat matrix. Preset buttons provide quick scoping baselines:
   - High-Risk Subnets/Ports Only: 15%
   - Targeted NDR Policy: 50%
   - Full Unfiltered Wire: 100%
4. **64 MB Flow Truncation Discount % (`truncationDiscountPct`)**: Enter the estimated percentage of scoped wire bytes that sit inside elephant flows larger than 64 MB. Because PCAP 3.0 halts capture at 64 MB per flow, these trailing bytes are dropped and never written to PCAPNG files. Source: NPM histograms or firewall flow profiles. Preset buttons provide industry-standard Pareto mixes:
   - API / Transaction Heavy: 20%
   - Standard Enterprise Pareto Mix: 65%
   - Video / Backup / ISO Heavy: 80%
5. **Cloud Storage Retention Window (`retentionDays`)**: Select the sliding retention window (1 to 90 days) configured in customer S3 or Azure Blob lifecycle rules. Source: SOC retention SLA & NDR buffer requirement.
6. **Ecosystem Selectors**:
   - **Cloud Storage Destination**: Select between AWS S3 (with SSE-KMS / SSE-C) and Microsoft Azure Blob Storage.
   - **Consuming NDR Platform**: Select the target NDR analytics engine (Vectra AI, Corelight, Darktrace, Gigamon, or Custom NDR / SIEM).

---

### 4.2 Output Panels and Sizing Analysis

The right panel updates deterministically in real time across four distinct analytical views:

#### Panel A: Traffic Ingestion & Truncation Funnel
Visualizes the progressive bandwidth reduction achieved across three horizontal telemetry bars:
- **Monthly Raw Egress**: Total unfiltered enterprise egress traffic (`dailyEgressGb * 30`).
- **Policy-Scoped Wire**: Traffic matched by ZIA Control Capture policies (`Monthly Raw * policyScopePct`).
- **Clamped PCAPNG Ingest**: Net capture volume written to cloud storage after discarding elephant flow bytes exceeding 64 MB (`Policy-Scoped * (1 - truncationDiscountPct)`).

#### Panel B: Tenant Capture Pool Utilization Gauge
Evaluates whether customer capture volume fits within the included base pool quota:
- **Green (< 75%)**: Optimal sizing with substantial headroom.
- **Amber (75% - 100%)**: Nearing maximum base quota.
- **Red (> 100%)**: Base pool exceeded. An interactive policy optimization banner calculates the exact policy scope target percentage needed to bring overage down to 0 GB without purchasing add-on packs. Click **Apply Policy** to adjust the input slider automatically.

#### Panel C: Official Bill of Materials (BOM) SKU Table
Outputs copy-ready SKU numbers, quantities, licensing bases, and scoping justifications:
- **`ZIA_TRAFFIC_CAPTURE_ADVANCE`**: Core subscription SKU with quantity matching user seats 1:1, documenting the included monthly pooled capture quota.
- **`ZIA-TRAFFIC-CAP-EXTRAGB-PRE`**: Extra capacity add-on SKU indicating required overage capacity in GB/month, or confirming zero extra capacity required.

#### Panel D: Cloud Infrastructure & NDR Architecture Brief
Calculates the required hot bucket storage footprint in GB and TB, estimates monthly 32 MB PCAPNG file chunk counts, and states mandatory deployment engineering caveats:
1. Capture occurs pre-policy and pre-SSL decryption, delivering raw wire TLS payload data.
2. Ingestion occurs at Layer 3 IP with synthesized Layer 2 Ethernet headers for universal NDR parser compatibility.
3. Service Edges operate with zero local disk storage and buffer a maximum of 3 in-memory chunks before direct HTTPS streaming to customer object storage.

---

### 4.3 Data Export Capabilities

- **Copy Scoping Brief**: Copies all discovery inputs, mathematical telemetry, BOM line items, and architectural caveats to the system clipboard using dual-format encoding (formatted rich HTML table when pasting into email/word processors, and clean structured key-value bullets when pasting into plain-text terminals/editors).
- **Export BOM (CSV)**: Generates and downloads a structured RFC-compliant CSV file (`Zscaler_PCAP3_BOM_Sizing_<Date>.csv`) suitable for CPQ, Salesforce, or Excel analysis.

---

## 5. Mathematical Calculation Reference

The following equations govern the deterministic sizing engine:

```text
basePoolGb             = userCount * 4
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
```

---

## 6. Security and Compliance Notice

The calculator executes all calculations locally within browser memory. No customer parameters, network telemetry, or discovery metrics are stored or transmitted across external networks.
