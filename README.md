# EY Audit Analytics — Bike Manufacturer Transaction Intelligence

**SAIES — Society for AI in Enterprise Systems**  
**Track:** Forensic Accounting & Audit Analytics  
**Lead:** Michael  
**Organization:** [Society-of-AI-in-Enterprise-Systems](https://github.com/Society-of-AI-in-Enterprise-Systems)

---

## What This Project Does

A full forensic audit analytics engine modeled after EY's enterprise audit methodology. Analyzes 5,000 B2B transactions from a bike manufacturer to automatically detect financial anomalies, fraud risk patterns, and audit exceptions across 7 detection engines.

Built to demonstrate how AI-native audit analytics replaces manual transaction testing — covering Benford's Law, threshold avoidance, duplicate payments, segregation of duties violations, credit limit breaches, late payments, and off-hours activity.

---

## The Problem It Solves

Manual transaction testing in audit covers 1–5% of transactions. This system tests 100% automatically and flags exceptions in real time — the same approach used by EY, Deloitte, and KPMG in their enterprise audit practices.

---

## Dataset

**TechFlow NexCore v2** — 5,000 transactions, 23 B2B customers, $120M+ total revenue, FY2023.

| Sheet | Description |
|---|---|
| 📊 Dashboard | Summary — 685 exceptions flagged, 13.7% exception rate |
| 📋 All Transactions | Full 5,000-row transaction ledger with flags |
| 🔢 Benford | Benford's Law leading digit frequency analysis |
| ⚖️ Threshold | Threshold avoidance / structuring detection |
| 🔄 Duplicates | Duplicate payment detection |
| 🚫 SOD | Segregation of duties violations |
| 💳 Credit | Credit limit breach analysis |
| 📅 Late Pay | Late payment & ASC 606 revenue recognition risk |
| 🌙 Off-Hours | Weekend / off-hours transaction analysis |

---

## Detection Engines

### 1. Benford's Law Analysis
Tests leading digit frequency of invoice amounts against the expected Benford distribution. Deviations indicate potential manipulation or fabricated transactions.

### 2. Threshold Avoidance (Structuring)
Flags transactions within 3% below authorization thresholds ($10K, $25K, $50K, $100K). Structuring — deliberately keeping amounts just under approval limits — is a key fraud indicator.

**Example caught:** `TXN-00074` — Crest Cycle Co, $99,999.99 (gap to $100K threshold: $0.01) ⚠️ STRUCTURING RISK

### 3. Duplicate Payment Detection
Exact match on Customer ID + Amount to identify potential duplicate postings or double-billing.

### 4. Segregation of Duties Violations
Flags transactions where the approving rep is the same as the customer account rep — a potential Material Weakness under AS2201.15.

**Example caught:** `TXN-00390` — Velocity Supply, REP-02, $99,980 ⛔ HIGH RISK

### 5. Credit Limit Breach Analysis
Identifies invoices exceeding authorized credit limits — may indicate system overrides or master data manipulation.

**Example caught:** `TXN-04265` — Chain Reaction Ltd, $469,195 against $300,000 limit (56% over)

### 6. Late Payment Analysis
Payments received beyond agreed Net terms, assessed for revenue recognition risk under ASC 606.

**Example caught:** `TXN-02376` — Alpine Cycles Ltd, 270 days to pay on Net 30 terms (240 days over)

### 7. Off-Hours Transaction Analysis
Invoices dated on weekends or holidays — may indicate backdating or unauthorized ERP access.

**Example caught:** `TXN-01847` — ProBike Partners, $463,530 invoiced on a Sunday, also flagged OVER_CREDIT_LIMIT

---

## Key Results

| Metric | Value |
|---|---|
| Total transactions analyzed | 5,000 |
| Total revenue covered | $120,862,917 |
| B2B customers | 23 |
| Exceptions flagged | 685 |
| Exception rate | 13.7% |

---

## Project Status

| Milestone | Status |
|---|---|
| Transaction dataset ingestion | ✅ Complete |
| Benford's Law engine | ✅ Complete |
| Threshold avoidance detection | ✅ Complete |
| Duplicate payment detection | ✅ Complete |
| SOD violation flagging | ✅ Complete |
| Credit limit breach analysis | ✅ Complete |
| Late payment analysis | ✅ Complete |
| Off-hours transaction analysis | ✅ Complete |
| Dashboard summary | ✅ Complete |
| Python scripts | 🔄 In progress |
| Interactive React dashboard | 🔄 In progress |

---

## Connection to SAIES Research

This project is one track within the broader SAIES research paper:

> *"Using AI as a Judge to Evaluate the Process of Getting Messy SMB Data AI-Ready"*

The forensic audit engine demonstrates how structured transactional data from a bike manufacturer becomes the foundation for AI-native audit workflows that scale to 100% transaction coverage.

---

## Maintainer

**Michael** — Forensic Accounting & Audit Analytics Track  
SAIES, Cal State LA  
Advisor: Dr. Ming Wang, CIS Department Chair
