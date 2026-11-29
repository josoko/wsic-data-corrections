# 📊 WSIC — Public Data Corrections & Methodology Feedback

This repository serves as the official, transparent public correction channel for **[Why Should I Care? (wsic.dev)](https://wsic.dev)** — including our **Daily Security Briefing** and quantitative **Vendor Allocation & Exposure** research.

> **Important:** This repository contains **no source code** and is dedicated exclusively to verifiable factual corrections backed by primary public sources.

---

## 🔍 What Can Be Submitted Here?

We welcome factual correction requests from vendor PSIRT/IR teams, investor relations, security researchers, and readers covering:

1. **SEC EDGAR Financial / XBRL Figures** (`10-K` / `20-F` audited, `10-Q` unaudited trailing-twelve-month calculations, GAAP/IFRS tag mapping, or fiscal-calendar transitions).
2. **NIST NVD CPE 2.3 Product Attribution** (e.g., third-party plugin misattribution, post-M&A CPE namespace updates, or `vulnerable: false` host/running-on nodes).
3. **CISA KEV & FIRST.org EPSS Telemetry** (catalog `dateAdded` attribution or upstream CVE scoring updates).
4. **Daily Security Briefing Advisories** (patched version ranges, CVE mappings, or official vendor mitigation updates).

## 📝 How to Submit a Correction

👉 **[Open a Structured Data Correction Request](../../issues/new?template=correction.yml)**

To ensure objective, reproducible handling, every submission requires a **verifiable primary public URL** (such as an official SEC EDGAR filing accession link, NIST NVD CVE record, CISA KEV catalog entry, or Vendor PSIRT/CSAF advisory).

* **Review SLA:** Verified factual discrepancies are reviewed and incorporated ahead of the next scheduled rebuild, with a public resolution note on the issue thread.
* **Out of Scope:** Subjective rating requests, unpublished/NDA-only figures, or promotional commentary cannot be incorporated into automated open-formula datasets.
