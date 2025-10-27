# **Architecture**

This document describes the end-to-end architecture of the **Junk
Removal ROAS Estimator** workflow, including node responsibilities,
execution sequence, key logic, and the data contracts between
components.

## **High-Level Overview**

**Goal:** Convert incoming lead data and photos into a normalized ROAS
row for reporting and ad optimization, with strict guardrails for
reliability and idempotency.

**Flow summary:**

1.  **Ingest** new leads from Google Sheets

2.  **Prepare** image URLs and filter unsupported formats

3.  **Analyze** each photo to extract item lists

4.  **Merge** image findings with form text

5.  **Estimate** a single load size and price with deterministic rules

6.  **Normalize** timestamps and build a dedupe key

7.  **Validate & Govern** writes to prevent duplicates and bad values

8.  **Persist** ROAS rows and append **Debug Logs** when errors occur

![](media/image1.png){width="6.5in" height="1.9305555555555556in"}

## **Components and Node Purposes**

-   **Intake: New Lead from Google Sheet** *(trigger)\
    > * Polls a source sheet for newly added rows. Emits lead fields
    > such as leadId, timestamp, requestedUrl, gclid, contact info,
    > address, and leadFiles (multi-line image URLs).

-   **Clean & Split Image URLs** *(code)\
    > * Splits multi-line leadFiles into individual imageUrl items.
    > Emits a placeholder when empty to allow downstream logic to
    > continue deterministically.

-   **Filter Invalid / HEIC Images** *(code)\
    > * Drops entries where imageUrl is null or appears to be
    > .heic/.heif, adding \_imageGate metadata on kept items to aid
    > debugging.

-   **Iterate per Photo** *(SplitInBatches)\
    > * Ensures each image is processed independently by the vision
    > model and subsequent parsing.

-   **Visual Item Detector** *(agent)***\
    > ** Given imageUrl and leadId, produces a bullet list of visible
    > junk items. Output is plain text with a required **Lead/Job ID
    > header line** used by the parser.

-   **Extract Lead IDs** *(code)\
    > * Parses the model response, extracting:

    -   jobId from the Job ID: header

    -   description as the remainder of the bullet list text

-   **Merge Descriptions + Sheet Data** *(code)\
    > * Joins multiple descriptions per jobId using \-\-- separators and
    > merges with the intake row for that leadId.

-   **Combine Image & Form Data** *(merge)\
    > * Aligns the description stream with the intake stream for a
    > unified record per lead.

-   **AI Estimator (Pricing Logic)** *(agent)\
    > * Deterministically prompts a text model with:

    -   Merged image item list

    -   Customer free-text need

    -   Location context\
        > Produces a **single fenced JSON** block containing estimate
        > and reasoning.

-   **Parse AI JSON Output** *(code)\
    > * Extracts the fenced JSON, validates presence of leadId and
    > numeric estimatedPriceUSD, and stamps each record with:

    -   processedAt (ISO time)

    -   clickId (from intake gclid or parsed URL)

    -   timestamp (from intake)\
        > On failure, emits an error row with \_status: \"error\",
        > \_errorType, \_errorMessage, \_rawPreview.

-   **Format for Google Ads ROAS Sheet** *(code)\
    > * Maps parsed estimate + intake fields into the normalized ROAS
    > row shape expected by the reporting sheet.

-   **Validate Value Bounds** *(code)\
    > * Ensures the value is numeric and within \[0, 10000\]. Adds
    > \_validateValue.status as ok, clamped, or invalid.

-   **Normalize Timestamp + Key** *(code)\
    > * Converts timestamps to ISO and constructs a composite Key used
    > for dedupe and write-tracking.

-   **Write Governor (Dedupe & Limit)** *(code)\
    > * Enforces write hygiene:

    -   Blocks invalid values

    -   Dedupes within the batch

    -   Caps total writes per run

    -   Supports **dry-run** mode\
        > Marks each item with \_write.status of ok, dry_run, or a
        > blocked reason.

-   **Write to ROAS Sheet** *(Google Sheets)\
    > * Appends allowed rows to the ROAS sheet.

-   **If** *(branch)* and **Append row in sheet** *(Google Sheets)\
    > * Routes \_status: \"error\" rows to **Debug Logs** for
    > post-mortem and QA.

-   **Run Summary Log** *(code)\
    > * Emits a one-row statistical summary of the run for
    > observability.

## **Execution Sequence**

Intake (Sheets Trigger)

→ Clean & Split Image URLs

→ Filter Invalid / HEIC Images

→ Iterate per Photo

├─ Visual Item Detector (GPT-4o) → Iterate per Photo (sync loop)

└─ Extract Lead IDs

→ Merge Descriptions + Sheet Data

→ Combine Image & Form Data

→ AI Estimator (Pricing Logic)

→ Parse AI JSON Output

├─ If (\_status == error) → Append row in sheet (Debug Logs)

└─ Format for Google Ads ROAS Sheet

→ Validate Value Bounds

→ Normalize Timestamp + Key

→ Write Governor (Dedupe & Limit)

├─ Write to ROAS Sheet

└─ Run Summary Log

## **Data Contracts**

### **1) Parser Output (from Extract Lead IDs)**

{

\"jobId\": \"123456\",

\"description\": \"Bullet points from vision model...\"

}

### **2) Unified Lead Record (from Merge Descriptions + Sheet Data)**

{

\"jobId\": \"123456\",

\"description\": \"...possibly multiple image paragraphs joined by
\-\--\",

\"leadId\": \"123456\",

\"timestamp\": \"2025-09-29T12:34:56Z\",

\"requestedUrl\": \"https://example.com/?gclid=...\",

\"gclid\": \"...\",

\"email\": \"lead@example.com\",

\"phone\": \"555-555-5555\",

\"zipCode\": \"94103\",

\"address\": \"123 Main St, San Francisco, CA\",

\"leadFiles\": \"...original multi-line value...\",

\"\...other form fields\": \"...\"

}

### **3) Estimator Output (fenced JSON from AI Estimator (Pricing Logic))**

{

\"estimate\": {

\"leadId\": \"123456\",

\"mergedItemList\": \[\"string\"\],

\"estimatedVolume\": \"minimum/single item \| 1/8 truck load \| 1/4
truck load \| 1/2 truck load \| full truck load (12--15 cubic yards)\",

\"estimatedPriceUSD\": 0,

\"estimatedPriceCAD\": 0

},

\"reasoning\": \"Short explanation...\"

}

### **4) Parsed Estimate (from Parse AI JSON Output)**

{

\"processedAt\": \"2025-10-04T15:22:10.000Z\",

\"leadId\": \"123456\",

\"clickId\": \"XYZ_gclid\",

\"timestamp\": \"2025-09-29T12:34:56Z\",

\"estimatedPriceUSD\": 425,

\"\_status\": \"ok\"

}

On error:

{

\"processedAt\": \"2025-10-04T15:22:10.000Z\",

\"leadId\": \"123456\",

\"clickId\": \"XYZ_gclid\",

\"timestamp\": \"2025-09-29T12:34:56Z\",

\"\_status\": \"error\",

\"\_errorType\": \"NO_JSON_BLOCK \| PARSE_ERROR \| BAD_CONTENT \|
NO_OUTPUT\",

\"\_errorMessage\": \"Human-readable reason\",

\"\_rawPreview\": \"First 200 chars of model output\"

}

### **5) ROAS Row (from Format for Google Ads ROAS Sheet)**

{

\"Time stamp\": \"2025-09-29T12:34:56Z\",

\"Click ID\": \"XYZ_gclid\",

\"Phone\": \"555-555-5555\",

\"Email\": \"lead@example.com\",

\"Value (USD)\": 425,

\"Currency\": \"USD\"

}

### **6) Value Validation (from Validate Value Bounds)**

{

\"\...ROAS fields\": \"...\",

\"value\": 425,

\"\_validateValue\": { \"status\": \"ok \| clamped \| invalid\" }

}

### **7) Key Normalization (from Normalize Timestamp + Key)**

{

\"\...ROAS fields\": \"...\",

\"timestamp_raw\": \"2025-09-29T12:34:56.123Z\",

\"timestamp_iso\": \"2025-09-29T12:34:56.000Z\",

\"Key\": \"XYZ_gclid\|2025-09-29T12:34:56.000Z\"

}

### **8) Write Governor Result**

{

\"\...ROAS fields\": \"...\",

\"value\": 425,

\"\_write\": {

\"status\": \"ok \| dry_run \| blocked\",

\"key\": \"XYZ_gclid\|2025-09-29T12:34:56.000Z\",

\"editNumber\": 1

}

}

## **Key Logic**

### **Merge Priority**

1.  leadId

2.  clickId (gclid)

3.  email

4.  phone

This priority ensures consistent joins even when some identifiers are
missing.

### **Dedupe Key**

Key = (leadId \|\| clickId \|\| email \|\| phone) + \'\|\' +
timestamp_iso

Fallbacks:

-   If only the ID exists: click:\<id\> or lead:\<id\>

-   If only time exists: ts\|\<timestamp_iso\>

### **Status and Error Flags**

-   \_status: ok or error (set by **Parse AI JSON Output**)

-   \_errorType: NO_OUTPUT, NO_JSON_BLOCK, PARSE_ERROR, BAD_CONTENT

-   \_errorMessage: Human-readable reason

-   \_rawPreview: First 200 chars of the offending payload

### **Pricing Logic (Deterministic)**

-   Choose **one** load tier from item list + user text

-   Select a baseline price within tier range using item composition
    > rules

-   Apply a simple location adjustment

-   Emit **integers** for estimatedPriceUSD and estimatedPriceCAD at
    > 1.35×

## **Reliability & Idempotency**

-   **HEIC gate:** blocks unsupported formats early to prevent model
    > failures

-   **Strict JSON parsing:** refuses non-fenced or malformed outputs

-   **Value bounds:** clamps to defensible min/max

-   **Keyed writes:** Key ensures idempotency and guards against
    > duplicates

-   **Write limits:** per-run edit caps protect sheets from runaway
    > writes

-   **Dry-run switch:** safe testing without modifying the ROAS sheet

-   **Debug Logs:** every error path appends a structured record for QA

## **Observability**

-   **Run Summary Log** emits:

    -   items_seen, write_ok, write_dryrun

    -   values_sum, values_avg, value_min, value_max, value_p50,
        > value_p90

    -   Counts of \_validateValue.status

    -   workflow, run_id, and sample_ids

## **Configuration Knobs**

-   **Value bounds:** min, max, roundToCents

-   **Governor:** dryRun, maxEditsPerRun, requireValueField

-   **Parser regex:** Job ID: line pattern (kept simple on purpose)

-   **Local pricing adjustment:** +10--15% urban, −10--15% rural

## **Security and Redaction**

-   Workflow JSON is **public-safe**:

    -   Credentials redacted

    -   Sheet IDs and URLs redacted

    -   No pinData or execution payloads included

-   Screenshots should be blurred/redacted, especially PII and gclid
