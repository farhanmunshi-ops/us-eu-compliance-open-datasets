# US & EU Regulatory Compliance Open Datasets & Live MCP Endpoints (2026–2027)

Machine-readable, source-verified **CC BY 4.0** regulatory datasets and **zero-auth public remote MCP, NLWeb (`/ask`), A2A (`/.well-known/agent-card.json`), and Edge Markdown (`Accept: text/markdown`)** endpoints covering five compliance domains:

1. **US Packaging EPR (`epr-us/`)** — Compiled from Circular Action Alliance (CAA) final 2026 & 2027 fee schedules and state statutes (`OR`, `CO`, `CA`, `WA`, `MN`, `MD`, `ME`) by [EPR HQ](https://eprhq.com/).
2. **IRS Form 5472 & Nonresident US LLC Filings (`form-5472/`)** — Provider pricing & transparency audit, 50-state LLC fee schedules, foreign tax ID formats, and IRS yearly exchange rates by [5472 Desk](https://5472desk.com/).
3. **CPSC Product Safety & Import Certificates (`cpsc-imports/`)** — GCC/CPC citation rules, HTS compliance flags, and 2026 CPSC Notice of Violation actions by [Import Certs](https://importcerts.com/).
4. **EPCRA Section 312 Tier II Hazardous Chemical Reporting (`epcra-tier-ii/`)** — 50-state filing fee & portal matrix, EPA EHS thresholds, and forklift lead-acid battery weights by [Warehouse Filings](https://warehousefilings.com/).
5. **EU Cyber Resilience Act (`eu-cra/`)** — Product class matrix, statutory deadlines, and harmonised standards via [CRA for Devices](https://crafordevices.com/).

## Headline Empirical Findings (Updated November 28, 2026)

### 1. 2026 vs. 2027 US Packaging EPR Fee Divergence (`epr-us/epr-fee-changes-2026-2027.csv`)
- **Oregon** cut packaging EPR rates across **58 of 60** matched Circular Action Alliance categories in 2027 (**-48.6% median change**, from `$0.46/lb` to `$0.25/lb`). Only **1 category increased** (`Plastic - Small Format`, **+178.6%** from `$0.28` to `$0.78/lb`), while **2 categories flipped into negative credit rates** (`Aluminum Containers` at `-$0.09/lb` and `Clear/Natural HDPE Bottles` at `-$0.04/lb`).
- **Colorado** moved in the opposite direction, raising **44 of 61** matched categories (**+14.3% median change**, from `$0.30/lb` to `$0.32/lb`), led by `Aluminum Containers` (**+150.0%**) and `Clear/Natural HDPE` / `Steel Containers` (**+57.1%**).
- Full study & methodology: [eprhq.com/data/2026-vs-2027-packaging-epr-fee-changes/](https://eprhq.com/data/2026-vs-2027-packaging-epr-fee-changes/)

### 2. 2026 Form 5472 Provider Pricing & Transparency Audit (`form-5472/form-5472-provider-transparency-2026.csv`)
- Across **23 audited Form 5472 filing services** checked on their own public pages on November 25, 2026:
  - **13 of 23 (56.5%)** omit turnaround times on their pricing/service pages.
  - **13 of 23 (56.5%)** omit Form 7004 extension terms; 5 sell it as an add-on (`$19`–`$49+`) or tier-gated feature.
  - **11 of 23 (47.8%)** publish no three-missed-year late-filing price; among the 12 that do, totals vary **22.3x** (`$80` to `$1,782`, median `$643`).
  - **10 of 23 (43.5%)** state no IRS preparer credential (CPA, EA, or PTIN) outside software-only tools.
  - **6 of 23 (26.1%)** omit IRS fax inclusion on pricing pages and **3** charge `$9`–`$50` extra or tier-gate faxing (mandatory since foreign-owned SMLLCs cannot e-file Form 5472).
  - Formation/annual bundles carry a **`$899` median** (**4.0x** the `$224` median of standalone non-CPA services).
- Full audit & methodology: [5472desk.com/reports/form-5472-provider-transparency-2026/](https://5472desk.com/reports/form-5472-provider-transparency-2026/)

## Dataset Inventory

| Folder | Files | Source Desk | License |
|---|---|---|---|
| `epr-us/` | `epr-fee-changes-2026-2027.csv/.json`, `packaging-epr-fee-rates.csv`, `packaging-epr-obligations-matrix.csv` | [EPR HQ](https://eprhq.com/data/packaging-epr-fee-rates/) | CC BY 4.0 |
| `form-5472/` | `form-5472-provider-transparency-2026.csv/.json`, `form-5472-service-prices.csv`, `llc-state-fees.csv`, `ftin-by-country.csv`, `irs-yearly-average-exchange-rates.csv` | [5472 Desk](https://5472desk.com/reports/form-5472-statistics/) | CC BY 4.0 |
| `cpsc-imports/` | `cpsc-certificate-rules.csv`, `cpsc-product-rule-matrix.csv`, `cpsc-hts-flags.csv`, `cpsc-certificate-actions-2026-jan-jul.csv`, `cpsc-notice-of-violation-summary.csv` | [Import Certs](https://importcerts.com/) | CC BY 4.0 |
| `epcra-tier-ii/` | `tier-ii-fees-and-deadlines-2027.csv`, `tier-ii-state-matrix.csv`, `tier-ii-chemical-thresholds.csv`, `forklift-battery-models.csv` | [Warehouse Filings](https://warehousefilings.com/) | CC BY 4.0 |

## Live Zero-Auth Remote MCP, NLWeb & A2A Endpoints

Every desk exposes zero-authentication, read-only AI agent interfaces over HTTPS:

| Domain | Remote MCP (Streamable HTTP) | Microsoft NLWeb (`/ask`) | Google A2A Agent Card | Markdown Negotiated |
|---|---|---|---|---|
| **EPR HQ** | `https://eprhq.com/mcp` | `https://eprhq.com/ask?query=...` | `https://eprhq.com/.well-known/agent-card.json` | `Accept: text/markdown` / `?format=md` |
| **5472 Desk** | `https://5472desk.com/mcp` | `https://5472desk.com/ask?query=...` | `https://5472desk.com/.well-known/agent-card.json` | `Accept: text/markdown` / `?format=md` |
| **Import Certs** | `https://importcerts.com/mcp` | `https://importcerts.com/ask?query=...` | `https://importcerts.com/.well-known/agent-card.json` | `Accept: text/markdown` / `?format=md` |
| **Warehouse Filings** | `https://warehousefilings.com/mcp` | `https://warehousefilings.com/ask?query=...` | `https://warehousefilings.com/.well-known/agent-card.json` | `Accept: text/markdown` / `?format=md` |
| **CRA for Devices** | `https://crafordevices.com/mcp` | `https://crafordevices.com/ask?query=...` | `https://crafordevices.com/.well-known/agent-card.json` | `Accept: text/markdown` / `?format=md` |

### Quick MCP JSON-RPC Test

```bash
curl -s -X POST https://eprhq.com/mcp   -H 'Content-Type: application/json'   -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq .
```

### Quick NLWeb `/ask` Test

```bash
curl -s "https://5472desk.com/ask?query=Form+5472+late+filing+penalty+and+7004+extension" | jq .
```
