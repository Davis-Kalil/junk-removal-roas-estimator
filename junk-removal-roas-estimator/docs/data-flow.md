# **Data Flow**

This document describes how data moves through the **Junk Removal ROAS
Estimator** workflow---from intake to reporting---and defines the exact
field structures (data contracts) that connect each major stage.

## **1. Overview**

The system acts as a **data pipeline** that transforms new leads from
Google Sheets into structured value records for Return on Ad Spend
(ROAS) tracking.\
Each stage produces predictable, typed JSON objects that serve as
contracts between nodes.

**Primary flow:**

Intake Sheet → Image Preprocessing → AI Analysis → Price Estimation →

Validation + Dedupe → Google Sheets (ROAS + Debug Logs)

## **2. Input Sources**

### **Google Sheets Trigger (Intake)**

The **Intake: New Lead from Google Sheet** node polls a source tab for
newly added rows.\
Each row represents a lead submitted via a form or CRM.

**Typical fields:**

{

\"leadId\": \"123456\",

\"timestamp\": \"2025-09-29T12:34:56Z\",

\"requestedUrl\": \"https://example.com/?gclid=EAIaIQob\",

\"gclid\": \"EAIaIQob\",

\"email\": \"lead@example.com\",

\"phone\": \"555-123-4567\",

\"zipCode\": \"90210\",

\"address\": \"123 Main St, Beverly Hills, CA\",

\"leadFiles\":
\"https://example.com/photo1.jpg\\nhttps://example.com/photo2.jpg\",

\"Describe your service needs. \*\": \"Garage cleanout and furniture
removal\"

}

## **3. Image Preparation**

### **Clean & Split Image URLs**

Transforms multi-line leadFiles into one row per image.

**Output:**

{

\"leadId\": \"123456\",

\"row_number\": 4,

\"imageUrl\": \"https://example.com/photo1.jpg\"

}

If leadFiles is empty, emits a placeholder with \"imageUrl\": null.

### **Filter Invalid / HEIC Images**

Removes unusable image types or null links.\
Adds \_imageGate metadata to help with debugging.

**Output:**

{

\"leadId\": \"123456\",

\"row_number\": 4,

\"imageUrl\": \"https://example.com/photo1.jpg\",

\"\_imageGate\": {

\"status\": \"ok\",

\"ext\": \"jpg\",

\"normalizedPath\": \"/photo1.jpg\"

}

}

## **4. Vision and Parsing Stage**

### **Visual Item Detector (agent)**

Input: { leadId, imageUrl }\
Output (text): bullet list of visible items prefixed with a **Lead ID
line**.

Lead ID: 123456

\- Old couch (broken)

\- Pile of cardboard boxes

\- Garden debris

### **Extract Lead IDs**

Parses the text output into machine-readable JSON.

**Output:**

{

\"jobId\": \"123456\",

\"description\": \"- Old couch (broken)\\n- Pile of cardboard boxes\\n-
Garden debris\"

}

## **5. Merging Stage**

### **Merge Descriptions + Sheet Data**

Combines parsed image descriptions with the original intake sheet data.\
Multiple image results for one lead are joined with \-\-- separators.

**Output:**

{

\"jobId\": \"123456\",

\"description\": \"- Old couch (broken)\\n\-\--\\n- Cardboard boxes and
debris\",

\"leadId\": \"123456\",

\"email\": \"lead@example.com\",

\"phone\": \"555-123-4567\",

\"zipCode\": \"90210\",

\"address\": \"123 Main St, Beverly Hills, CA\",

\"Describe your service needs. \*\": \"Garage cleanout and furniture
removal\"

}

## **6. AI Estimation Stage**

### **AI Estimator (Pricing Logic)**

Receives merged data and outputs a structured JSON block following a
strict schema.

**Output (as fenced JSON):**

{

\"estimate\": {

\"leadId\": \"123456\",

\"mergedItemList\": \[

\"Old couch (broken)\",

\"Cardboard boxes and debris\",

\"Garage cleanout (customer-reported only)\"

\],

\"estimatedVolume\": \"1/4 truck load\",

\"estimatedPriceUSD\": 250,

\"estimatedPriceCAD\": 338

},

\"reasoning\": \"Based on item count and type, estimated as quarter load
in suburban area.\"

}

## **7. Parsing and Validation**

### **Parse AI JSON Output**

Extracts the fenced JSON block and standardizes error handling.

**Success Output:**

{

\"processedAt\": \"2025-10-04T15:22:10Z\",

\"leadId\": \"123456\",

\"clickId\": \"EAIaIQob\",

\"timestamp\": \"2025-09-29T12:34:56Z\",

\"estimatedPriceUSD\": 250,

\"\_status\": \"ok\"

}

**Error Output:**

{

\"processedAt\": \"2025-10-04T15:22:10Z\",

\"leadId\": \"123456\",

\"\_status\": \"error\",

\"\_errorType\": \"PARSE_ERROR\",

\"\_errorMessage\": \"Unexpected token near ...\",

\"\_rawPreview\": \"{estimate: {...\"

}

These \_status and \_errorType fields power the **Debug Logs** tab.

### **Format for Google Ads ROAS Sheet**

Combines parsed estimate and intake lead data into a reporting-ready
row.

**Output:**

{

\"Time stamp\": \"2025-09-29T12:34:56Z\",

\"Click ID\": \"EAIaIQob\",

\"Phone\": \"555-123-4567\",

\"Email\": \"lead@example.com\",

\"Value (USD)\": 250,

\"Currency\": \"USD\"

}

### **Validate Value Bounds**

Ensures numeric safety and defines validation metadata.

**Output:**

{

\"Time stamp\": \"2025-09-29T12:34:56Z\",

\"Click ID\": \"EAIaIQob\",

\"Email\": \"lead@example.com\",

\"value\": 250,

\"\_validateValue\": {

\"status\": \"ok\"

}

}

## **8. Normalization and Governance**

### **Normalize Timestamp + Key**

Converts timestamps to strict ISO and builds a dedupe key for idempotent
writes.

**Output:**

{

\"timestamp_iso\": \"2025-09-29T12:34:56.000Z\",

\"Key\": \"EAIaIQob\|2025-09-29T12:34:56.000Z\"

}

### **Write Governor (Dedupe & Limit)**

Prevents duplicate or invalid writes, supports dry-run mode, and limits
per-run edits.

**Output:**

{

\"\...ROAS fields\": \"...\",

\"\_write\": {

\"status\": \"ok\",

\"key\": \"EAIaIQob\|2025-09-29T12:34:56.000Z\",

\"editNumber\": 1

}

}

Blocked or invalid rows include:

\"\_write\": { \"status\": \"blocked\", \"reason\":
\"duplicate_in_batch\" }

## **9. Output Destinations**

### **ROAS Sheet (Google Sheets)**

Finalized rows with \_write.status = ok are appended to the ROAS
reporting tab.

**Columns:**

  --------------------------------------------------------------------------
  **Time      **Click     **Phone**   **Email**   **Value     **Currency**
  stamp**     ID**                                (USD)**     
  ----------- ----------- ----------- ----------- ----------- --------------

  --------------------------------------------------------------------------

### **Debug Logs Sheet**

Errors or malformed AI responses from **Parse AI JSON Output** are
appended here for QA review.

**Columns:\
** \| \_status \| \_errorType \| \_errorMessage \| \_rawPreview \|
leadId \| clickId \| timestamp \|

### **Debug Logs Sheet**

Errors or malformed AI responses from **Parse AI JSON Output** are
appended here for QA review.

**Columns:\
** \| \_status \| \_errorType \| \_errorMessage \| \_rawPreview \|
leadId \| clickId \| timestamp \|

## **10. Error Handling Path**

Parse AI JSON Output

├── ok → ROAS → Write Governor → ROAS Sheet

└── error → Debug Logs Sheet

Each error is structured with \_status: \"error\" and \_errorType to
support filtering and analytics.

**11. Field Hierarchy Summary**

  ------------------------------------------------------------------------------
  **Stage**         **Primary Key**   **Output Identifiers**   **Key Fields
                                                               Added**
  ----------------- ----------------- ------------------------ -----------------
  Intake            leadId            leadId, timestamp, gclid ---

  Merge             leadId            jobId, leadId            ---

  Estimation        leadId            estimatedPriceUSD        ---

  Parse             leadId, clickId   \_status, \_errorType    ---

  Validation        same              \_validateValue.status   ---

  Normalize         composite         timestamp_iso, Key       Key

  Governor          composite         \_write.status,          Key
                                      \_write.reason           

  Output            composite         ---                      Final ROAS row
  ------------------------------------------------------------------------------

**12. Data Flow Diagram**![](media/image1.png){width="6.5in"
height="1.9305555555555556in"}
