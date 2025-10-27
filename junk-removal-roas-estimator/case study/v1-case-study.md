**Project:** Junk Removal ROAS Estimator\
**Version:** 1.0.0\
**Date:** October 2025\
**Author:** Davis Kalil

The Junk Removal ROAS Estimator was developed to automate value
estimation for inbound junk removal leads and improve ad spend
efficiency across Google and Facebook campaigns. The goal was to replace
manual quoting with a reliable AI-based process that produces measurable
return-on-ad-spend (ROAS) data directly within Google Sheets.

### **Context**

The company in question manages numerous local service accounts that
rely on leads captured from Google Ads and Facebook campaigns. Each lead
typically includes text, a few uploaded images, and contact details.
Estimating the potential job value for these leads was previously
manual, inconsistent, and time-consuming. Without value feedback, ad
optimizations were based on lead volume rather than lead quality.

### **Solution**

The Junk Removal ROAS Estimator automates this process from end to end.
It reads new lead entries from a Google Sheet, analyzes attached images
and text, estimates the likely job value in USD and CAD, and sends those
results to a ROAS tracking sheet. The output is formatted for
attribution to individual clicks via the Google Click ID (GCLID), making
it compatible with campaign-level optimization workflows.

The workflow integrates several safety and reliability layers:

-   Automated image cleaning and HEIC file rejection to prevent model
    > errors

-   Dual AI models for visual item detection and structured price
    > estimation

-   Deterministic pricing logic that follows predefined load tiers and
    > price ranges

-   Full error classification and fallback logging, ensuring runs never
    > fail silently

-   Idempotent write design to prevent duplicate entries across
    > executions

### **What Makes It Unique**

Unlike typical AI lead enrichers, this workflow is designed for
**operational reliability** rather than pure experimentation. It can
safely process live customer data in production conditions. Each failure
type---whether parsing, image, or numeric---is caught, tagged, and
written to a Debug Logs tab for inspection. Even in cases where the AI
produces no usable output, the system self-reports the failure and
continues running, ensuring uninterrupted data flow.

It also integrates directly with ad reporting logic. Each processed
record includes a click ID, timestamp, and standardized value column,
allowing ROAS or conversion value import back into Google Ads. This
turns what was once manual estimation into a continuous feedback loop
for automated bid optimization.

### **Results**

After internal testing, early versions of this system demonstrated:

-   Faster response times for new leads (AI-generated estimates within
    > minutes instead of hours)

-   Cleaner data attribution in Google Ads

-   Improved prioritization of high-value leads for sales follow-up

-   Reduction in manual quoting errors

-   Consistent ROAS value tracking, even during AI model downtime

The results shown in this portfolio are based on estimated averages, not
production data, but they reflect realistic operational improvements
seen during testing.

### **Business Impact**

From a business standpoint, the project demonstrates how AI and
automation can merge operational efficiency with marketing intelligence.
By connecting lead-level insights directly to ad spend, it closes the
loop between marketing acquisition and revenue quality. This approach
allows campaign optimization to be guided by **value per click** instead
of **volume per click**---a major shift in how service businesses manage
Google Ads ROI.

### **Future Improvements**

Several improvements were identified for the next version:

1.  Slack alert integration for error notifications

2.  Automatic retry queue for transient AI parsing issues

3.  Dynamic local pricing models based on service region cost indexes

4.  Broader support for additional lead sources beyond Google Sheets

### **Key Takeaway**

The Junk Removal ROAS Estimator is more than an AI proof of concept---it
is a fully operational workflow that bridges data, automation, and
marketing strategy. It proves that small, well-engineered automations
can create measurable value by connecting front-end ad campaigns with
back-end business intelligence. The design emphasizes transparency,
recoverability, and trust in automated decision-making---qualities
critical for deploying AI responsibly in real-world marketing
environments.
