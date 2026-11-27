# Estanislao Velez

**Financial Systems Architect | Data & Process Automation Engineer**

[LinkedIn](https://www.linkedin.com/in/estanislao-velez1/) | [Email](mailto:velez.estanislao@gmail.com)

## Executive Summary

I bridge the gap between **Finance/Accounting domain expertise** and **Data & Automation Engineering**. I specialize in designing scalable ERP integrations (SAP Business One), cloud data pipelines (BigQuery), and AI-driven approval workflows that eliminate manual bottlenecks and ensure financial accuracy.

* **Total Monthly Time Saved:** **940+ hours/month** (\~11,280+ hours/year) across production systems.

* **Core Stack:** SAP Business One (API & Add-ons), Google Cloud Platform (BigQuery), Python, SQL, Jira Service Management, OpenAI API, OCR Tools, n8n / Workato / Integration Platforms.

## Featured Projects

### 1. Enterprise Payment Settlement Platform (SAP B1)

**Impact:** \~220 hours saved/month | **Scale:** 3,000+ contractors paid monthly | **Status:** Production

* **The Challenge:** The organization relied on a fragmented internal legacy tool to manage monthly payouts for 3,000 individual contractors, creating massive operational overhead and reconciliation risks.

* **The Solution:** Architected and co-built a suite of custom workflows directly inside SAP Business One to replace the legacy tool, automating batch payment preparation, validation, and settlement.

* **My Role:** Lead Architect & Developer (designed system abstraction, led the engineering team, and contributed directly to the build).

* **Tech Stack:** `SAP B1 API`, `SAP B1 Add-ons`, `Python`, `BigQuery`, `Automation Platforms`

### 2. Automated Billing & Proforma Generation Workflow

**Impact:** 200 hours saved/month | **Status:** Production

* **The Challenge:** A service-based business relied on manual, error-prone Excel spreadsheets to validate billable hours, rates, and client parameters before generating proforma invoices.

* **The Solution:** Replaced the spreadsheet process with an automated Jira-driven validation workflow. A pre-processing engine audits hours, rates, and billing rules, automatically raising control flags for exceptions. Once approved, proformas are automatically generated in SAP.

* **My Role:** Solo Architect & Developer (designed and built end-to-end).

* **Tech Stack:** `Python`, `SAP API`, `Jira`, `Integration Platforms`

```mermaid
flowchart LR
    A[Raw Data] --> B(Python)
    B --> C{Control Checks}
    C --> D[Human Review]
    D --> E[Proforma]
    E --> F([SAP])
```

### 3. Wells Fargo Bank Data Normalization & Auto-Reconciliation

**Impact:** 180 hours saved/month | **Accuracy:** 80% automatic customer payment matching | **Status:** Production

* **The Challenge:** Finance teams spent hours daily downloading bank statements across multiple entities, formatting data, and manually matching incoming customer payments in SAP.

* **The Solution:** Built an automated daily pipeline to extract bank statements via the Wells Fargo API, normalize the data in BigQuery, and ingest it into SAP across all financial entities. Applied accounting logic to automatically match and register incoming payments for known customers.

* **My Role:** Lead Architect (designed the data abstraction, led the build team, and defined financial matching rules).

* **Tech Stack:** `Wells Fargo API`, `Python`, `BigQuery`, `SAP`, `Automation Platforms`

```mermaid
flowchart LR
    A[Wells Fargo API] --> B[BigQuery Normalization Layer]
    B --> C{Customer Matching Engine}
    C -- 80% Matched --> D[Auto-Register Payment in SAP]
    C -- 20% Unmatched --> E[SAP Bank Reconciliation Queue]
```

### 4. HR Self-Service Leaves & Vacations Portal

**Impact:** 160 hours saved/month | **Status:** Production

* **The Challenge:** HR was overwhelmed by manual inquiries regarding accrued vacation balances and multi-step email approvals for time off.

* **The Solution:** Partnered with HR to deploy a self-service portal where employees can calculate and simulate available vacation days. Submissions trigger a Jira workflow powered by AI/business logic that auto-approves standard requests or routes edge cases to a human manager.

* **My Role:** Solo Architect & Developer (designed and built end-to-end).

* **Tech Stack:** `SQL`, `Python`, `AppSheet`, `Jira API`, `OpenAI API`

### 5. Credit Card Expense Data Enrichment Layer

**Impact:** 80 hours saved/month | **Status:** Production

* **The Challenge:** Reconciling corporate credit card statements required manually cross-referencing transaction logs against multiple internal data sources before posting to SAP.

* **The Solution:** Engineered a centralized data enrichment layer in BigQuery that merges 4+ credit card data sources with 5+ internal enrichment tables. The pipeline normalizes merchant data, classifies expenses automatically, posts entries to SAP, and performs auto-reconciliation.

* **My Role:** Lead Architect (designed system abstraction and led the engineering team).

* **Tech Stack:** `Google Cloud Platform`, `BigQuery`, `APIs`, `SAP`, `Automation Platforms`

```mermaid
flowchart LR
    A[4+ Credit Card Feeds] --> C[(BigQuery Enrichment Layer)]
    B[5+ Internal Context Sources] --> C
    C --> D[Normalization & Auto-Classification]
    D --> E([SAP Auto-Posting & Reconciliation])
```

### 6. AI-Powered Expense Reimbursement Self-Checkout Desk

**Impact:** 50 hours saved/month | **Year:** 2025 | **Status:** Production

* **The Challenge:** Employee expense reimbursements required manual receipt auditing, policy verification, and routing between managers and finance.

* **The Solution:** Built an AI-powered self-checkout desk on Jira Service Management. Employees upload receipts, which are parsed via OCR and evaluated by an LLM against company policy to handle both pre-approved expenses and on-demand approval workflows.

* **My Role:** Lead Architect (designed abstraction, led the team, fine-tuned AI prompts/models, and drove stack selection).

* **Tech Stack:** `Jira Service Management API`, `OpenAI API`, `AWS Textract (OCR)`

```mermaid
flowchart LR
    A[Employee Submits Receipt in Jira] --> B[AWS Textract OCR]
    B --> C{OpenAI Policy & Data Check}
    C -- Pre-Approved / Valid --> D[Auto-Approve & Route to Payout]
    C -- Needs Review --> E[Manager Approval Workflow]
```

### 7. Department Invoice Validation Workflow

**Impact:** 50 hours saved/month | **Status:** Production

* **The Challenge:** Vendor invoices sat in email threads waiting for department heads to sign off before accounting could enter them into SAP.

* **The Solution:** Integrated Jira with SAP so incoming vendor invoices are automatically routed to the responsible business area for rapid one-click approval, syncing approved invoices directly into SAP for payment.

* **Tech Stack:** `SAP`, `Jira`, `Integration Platforms`

### 8. Enterprise Financial & Operational ETL Pipelines

**Status:** Production

* **Overview:** Designed and deployed a suite of resilient ETL pipelines to keep ERP, data warehouse, and external financial data synchronized in real time:

  * **Automated FX Rates:** Daily scraping and ingestion of official exchange rates directly into SAP.

  * **SAP** $\rightarrow$ **BigQuery (Finance):** Continuous extraction of general ledger and financial reporting data for BI analytics.

  * **SAP** $\rightarrow$ **BigQuery (Inventory):** Automated syncing of stock levels and inventory movements.

  * **External ERP** $\rightarrow$ **SAP:** Cross-system data synchronization to maintain a single source of truth.

* **Tech Stack:** `Python`, `SQL`, `BigQuery`, `SAP API`, `Web Scraping`, `Automation Platforms`
