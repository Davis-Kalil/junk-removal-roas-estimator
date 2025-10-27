**Project:** Junk Removal ROAS Estimator\
**Author:** Davis Kalil\
**Repository Version:** 1.0.0\
**Last Updated:** October 4, 2025\
**Compatible With:** n8n ≥ 1.113, Google Sheets API

This changelog summarizes the progression of the project from initial
concept through stable release. It documents key improvements, logic
updates, and structural refinements across development phases.

### **\[1.0.0\] -- 2025-10-04**

**Initial Public Release (Portfolio Version)**

-   Released a fully cleaned and redacted workflow export
    > (Agent_LP_Qualifier_ROAS.json) with all credentials, sheet IDs,
    > and URLs removed

-   Added structured documentation in /docs including architecture.md,
    > data-flow.md, reliability.md, and deployment.md

-   Added case-study/v1-case-study.md as a non-technical business
    > overview with redacted visuals and performance summary

-   Implemented strict data contracts across all nodes for consistent
    > field mapping

-   Introduced comprehensive error taxonomy (NO_OUTPUT, NO_JSON_BLOCK,
    > PARSE_ERROR, BAD_CONTENT)

-   Added validation node for numeric bounds and clamping logic on value
    > fields

-   Integrated Write Governor for deduplication, write limitation, and
    > dry-run testing

-   Added Debug Logs and Run Summary Log features for QA and
    > observability

-   Ensured idempotent writes via composite key system (leadId \|\|
    > clickId \|\| email \|\| phone) + \'\|\' + timestamp

-   Published flow diagram (assets/flow-diagram.svg) showing full
    > process from Sheets intake to ROAS output

-   Completed redaction review for all documentation and screenshots,
    > confirming no execution data or identifiers remain

### **\[0.9.2\] -- 2025-09-27**

**Pre-release Internal Version**

-   Finalized integration between AI Estimator (Pricing Logic) and Parse
    > AI JSON Output nodes

-   Implemented robust fallback for missing or malformed JSON responses

-   Established Debug Logs tab structure and append logic

-   Added validation and clamping for estimatedPriceUSD values

-   Verified idempotent write behavior under duplicate-trigger
    > conditions

### **\[0.9.0\] -- 2025-09-20**

**Core Architecture Stabilization**

-   Completed merge logic for image and text data (Merge Descriptions +
    > Sheet Data)

-   Added AI prompt logic defining tiered pricing rules (minimum, 1/8,
    > 1/4, 1/2, full load)

-   Introduced structured JSON prompt template for model response
    > validation

-   Verified round-trip integrity from lead intake → AI output →
    > formatted ROAS row

### **\[0.8.0\] -- 2025-09-10**

**Testing Phase and Internal QA**

-   Connected initial OpenAI vision node for object identification

-   Added early HEIC filter and logging

-   Verified end-to-end execution against test data set

-   Began building Run Summary Log for reporting

### **\[0.5.0\] -- 2025-08-25**

**Prototype Phase**

-   Built first functioning version combining Sheets trigger, AI image
    > analyzer, and text price estimation

-   Established basic reliability strategy (retry and error tagging)

-   Implemented early numeric parsing and timestamp normalization

### **\[0.1.0\] -- 2025-08-10**

**Concept and Design Stage**

-   Created foundational workflow outline

-   Defined core goal: connect lead estimation to Google Ads ROAS
    > reporting

-   Drafted system diagram and pricing model logic

-   Verified feasibility of n8n automation and data handling

**Current Status:**

The workflow is stable, publicly shareable, and verified to contain no
execution or credential data. All versions after 1.0.0 will focus on
enhanced automation features (retry logic, alerting, and extended
pricing intelligence).
