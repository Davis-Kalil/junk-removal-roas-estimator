# **reliability.md**

This document explains how the **Junk Removal ROAS Estimator** workflow
maintains reliability, prevents data corruption, and recovers gracefully
from AI or data errors.\
It outlines the error taxonomy, fail-safe design, idempotency
mechanisms, and quality assurance (QA) logging strategy.

## **1. Reliability Philosophy**

The workflow is built to **continue operating even when AI output fails
or is malformed**.\
Instead of halting execution, it classifies issues, logs them, and
proceeds with remaining leads.

This ensures:

-   No single bad record halts automation

-   All problems are traceable via structured error logs

-   Downstream reports (ROAS) remain consistent and deduplicated

## **2. Error Taxonomy**

The system assigns \_status = \"error\" whenever output from the AI or
parsing stage fails validation.\
Each error includes \_errorType, \_errorMessage, and a short
\_rawPreview of the failed data.

  ------------------------------------------------------------------------
  **Error Type**          **Meaning**             **Recovery Behavior**
  ----------------------- ----------------------- ------------------------
  NO_OUTPUT               AI produced no response Skipped and logged to
                          (empty string or        Debug Logs
                          undefined)              

  NO_JSON_BLOCK           No fenced json block    Logged for QA; workflow
                          found in AI text        continues

  PARSE_ERROR             JSON block exists but   Logged with error
                          parsing fails           message

  BAD_CONTENT             Missing leadId or       Logged for QA
                          invalid                 
                          estimatedPriceUSD       

  HEIC_BLOCKED            Image file in           Not an error --- counted
                          .heic/.heif format      in log console
                          filtered out            

  INVALID_VALUE           Non-numeric or          Clamped or flagged with
                          out-of-range value      \_validateValue.status
                          (caught by validation   
                          node)                   

  DUPLICATE_IN_BATCH      Repeated Key detected   Blocked by Write
                          in current execution    Governor

  CAP_REACHED             Max edit limit hit      Remaining writes are
                                                  ignored for safety
  ------------------------------------------------------------------------

Each error produces a corresponding row in the **Debug Logs** tab,
preserving traceability.

## **3. Self-Recovery Mechanisms**

### **a) Graceful AI Failures**

If the model output is missing or malformed:

-   The **Parse AI JSON Output** node flags \_status: \"error\".

-   The record bypasses value formatting and is logged under "Debug
    > Logs".

-   Other records continue unaffected.

### **b) Unsupported Image Formats**

.heic and .heif files are filtered early, preventing model crashes.\
Counters (blockedHeic, blockedNoImage) are printed to console logs for
visibility.

### **c) Numeric Bounds Validation**

Validate Value Bounds ensures value ∈ \[0, 10000\].

-   Out-of-range numbers are **clamped** and tagged
    > \_validateValue.status: \"clamped\".

-   Missing or invalid numbers are blocked entirely.

### **d) Dedupe and Write Governance**

The **Write Governor (Dedupe & Limit)** prevents duplicates or invalid
writes:

-   Enforces a maximum of **200 edits per run\
    > **

-   Requires a unique composite Key

-   Blocks any missing or repeated keys

-   Supports a dryRun testing mode for safe previews

## **4. Idempotent Write Design**

Every output record has a deterministic composite key:

Key = (leadId \|\| clickId \|\| email \|\| phone) + \"\|\" +
timestamp_iso

This ensures:

-   Each lead--timestamp combination writes **only once\
    > **

-   Re-runs on the same data are **idempotent\
    > **

-   Google Sheet rows stay consistent even across retries

Examples

  ------------------------------------------------------------------------------------
  **Lead ID**       **Timestamp**          **Key**                        **Result**
  ----------------- ---------------------- ------------------------------ ------------
  123456            2025-09-29T12:34:56Z   123456\|2025-09-29T12:34:56Z   Allowed

  123456            2025-09-29T12:34:56Z   duplicate                      Blocked

  null              2025-09-29T12:34:56Z   ts\|2025-09-29T12:34:56Z       Fallback
  ------------------------------------------------------------------------------------

## **5. Logging Strategy**

### **Debug Logs Tab**

Captures structured error data for each failed record.

**Columns:\
** \| \_status \| \_errorType \| \_errorMessage \| \_rawPreview \|
leadId \| clickId \| timestamp \|

**Purpose:** Debug malformed model responses and check how often parsing
fails.

### **Run Summary Log**

Adds a single summary row for each workflow run.

**Metrics captured:**

-   items_seen, write_ok, write_dryrun

-   Validation summary (values_ok, values_clamped)

-   Statistical data (value_min, value_max, value_avg, p50, p90)

-   Workflow ID (workflow, run_id)

-   Small sample of processed IDs

This enables quick QA checks across runs.

## **6. Defensive Coding Techniques**

  -----------------------------------------------------------------------
  **Safeguard**                       **Description**
  ----------------------------------- -----------------------------------
  Explicit try/catch                  JSON parsing wrapped to isolate
                                      malformed outputs

  Validation before write             Numeric type checks on all value
                                      fields

  Default fallbacks                   Uses leadId, clickId, or email if
                                      one is missing

  Console logs                        Counts blocked and clamped items
                                      for every run

  Dry-run mode                        Non-destructive testing of write
                                      stage

  Sheet write cap                     Stops runaway writes from infinite
                                      loops or malformed batches
  -----------------------------------------------------------------------

## **7. QA Workflow**

1.  Review the **Run Summary Log** for anomalies.

2.  Inspect **Debug Logs** tab for error clustering or repetitive
    > issues.

3.  Check \_validateValue.status distribution to detect abnormal
    > clamping rates.

4.  Validate that no duplicates appear in the ROAS sheet (Key uniqueness
    > test).

5.  When stable, turn off dryRun mode to allow production writes.

## **8. Observability Hooks**

-   **Console output:\
    > ** \[image-gate\] kept=20 blockedNoImage=3 blockedHeic=1\
    > \[validate-value\] out=45 invalid=0 clamped=2\
    > \[write-governor\] allowed=40 blocked=5 dryRun=false

-   **Sheet logs:\
    > ** Provide long-term visibility and enable metric dashboards.

## **9. Recovery & Restart Policy**

If the workflow crashes mid-run:

-   Re-running it will **not duplicate data** because of idempotent
    > keys.

-   Errors remain recorded in the **Debug Logs** tab.

-   Next poll resumes from the next new row via the Sheets Trigger.

## **10. Summary**

  -----------------------------------------------------------------------
  **Reliability Feature**             **Description**
  ----------------------------------- -----------------------------------
  AI error capture                    Gracefully logs malformed model
                                      outputs

  HEIC filtering                      Prevents image model crashes

  Numeric guardrails                  Validates and clamps unrealistic
                                      prices

  Deduplication                       Enforces unique writes with
                                      composite keys

  Idempotent writes                   Allows safe re-runs

  Write governor                      Prevents runaway appends

  Debug logging                       Full traceability for all errors

  Summary metrics                     Run-level visibility for QA and
                                      optimization
  -----------------------------------------------------------------------
