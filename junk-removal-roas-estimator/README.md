# **Junk Removal ROAS Estimator**

This project estimates job value from a lead's text and photos, then
posts the value to a ROAS sheet for ad optimization. The workflow is
resilient to AI failures and supports both Google and Facebook traffic.

## **What it does**

-   Estimates job value from text and photos to automate manual quoting

-   Sends estimated values to Google Ads workflows to favor high-ticket
    > leads

-   Runs safely even if AI output is malformed, with self-recovery and
    > error logs

-   Works for both Google and Facebook clicks by capturing GCLID or
    > parsing URLs

-   Saves time and reduces wasted ad spend

## **How it works (at a glance)**

1.  New lead rows arrive in Google Sheets.

2.  Image links are cleaned and filtered to skip unsupported formats.

3.  Photos are analyzed to list visible items; text input is merged with
    > the list.

4.  A pricing agent chooses a single load size and selects a price
    > within defined ranges, with a simple local cost adjustment.

5.  A normalized ROAS row is written to a reporting sheet.

6.  Any AI or parsing issues are logged to a Debug Logs sheet with
    > \_status and \_errorType.

## **What to show in the repo**

-   A simple flow diagram:

![](media/image1.png){width="6.5in" height="1.9305555555555556in"}

-   A ROAS sheet screenshot that clearly shows these columns:

    -   Time stamp

    -   Click ID

    -   Phone

    -   Email

    -   Value (USD)

    -   Currency

-   Diagnostic columns (place on the right for filtering):

    -   \_status

    -   \_errorType

    -   \_errorMessage

-   Short before/after notes such as faster response time or improved
    > targeting (mark as estimates if you use sample numbers)

## **Case study**

See case-study/v1-case-study.md for a concise business summary with
visuals, results, and next steps.

## **Contents**

-   n8n/Agent_LP_Qualifier_ROAS.json --- redacted workflow export

-   docs/architecture.md --- node-by-node purpose and key logic

-   docs/data-flow.md --- data contracts and field maps

-   docs/reliability.md --- error taxonomy, idempotency, and logging

-   docs/deployment.md --- prerequisites, import, and sheet setup

-   assets/flow-diagram.svg --- high-level flow

-   CHANGELOG.md --- version history

## **Version and compatibility**

-   Version: 1.0.0

-   Last Updated: 2025-10-04

-   Compatible with: n8n ≥ 1.113, Google Sheets API

-   Author: Davis Kalil
