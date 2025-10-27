# **deployment.md**

This document describes how the Junk Removal ROAS Estimator workflow
would normally be deployed within an n8n environment. All identifiers
and credentials have been redacted. The content is provided for
technical transparency only and is not intended for live setup or
reproduction.

The workflow requires n8n version 1.113 or higher, active Google Sheets
credentials with write access, and API keys for the OpenAI or Gemini
models used for photo and text analysis. It also assumes general access
to external APIs, which is already supported in n8n Cloud.

The primary file used for deployment is
n8n/Agent_LP_Qualifier_ROAS.json, which contains the complete logic of
the estimator. Other folders in the repository hold documentation, the
case study, and static assets such as the flow diagram and changelog. In
an internal environment, the import process would follow standard n8n
procedure: open the editor, import the JSON file, assign credentials,
and replace placeholder sheet IDs with production ones. For public
readers, these steps are only for context.

Three Google Sheets tabs are expected in the connected document. The
first tab, used by the Google Sheets Trigger node, stores incoming lead
rows from the CRM or web form. It contains fields such as leadId,
timestamp, leadFiles, email, phone, and a short service description. The
second tab is the ROAS output sheet that receives processed rows
containing Time stamp, Click ID, Phone, Email, Value (USD), and
Currency, followed by diagnostic columns like \_status, \_errorType, and
\_validateValue. The third tab, Debug Logs, records all errors emitted
by the parser and includes \_status, \_errorType, \_errorMessage,
\_rawPreview, leadId, clickId, and timestamp. A fourth optional tab, Run
Summary Log, collects run-level metrics such as items_seen, write_ok,
and statistical summaries of values.

When first configured internally, the workflow is tested with the dryRun
flag set to true in the Write Governor (Dedupe & Limit) node. This
simulates full execution without modifying the ROAS sheet, confirming
that parsing, validation, and logging all work as expected. After
successful testing, the flag is set to false and the workflow is marked
active to poll every 30 minutes. Because every output row has a unique
composite key---built from the lead ID, click ID, or email plus the ISO
timestamp---re-runs are idempotent and safe.

Error recovery is automatic. If the system restarts, duplicates are
prevented by the composite key. AI or data errors are logged to the
Debug Logs tab without interrupting other records. Validation rules
enforce numeric bounds on value fields, while the write governor limits
each run to 200 appends. These features protect data integrity in
production and enable clear audit trails.

For illustration, environment variables such as SHEET_ID_INPUT,
SHEET_ID_ROAS, SHEET_ID_DEBUG, OPENAI_API_KEY, and GEMINI_API_KEY can be
used to make the workflow portable across staging and production. In the
published repository they appear as placeholders only and are not
functional.

Deployment testing follows a standard checklist: import the redacted
workflow, connect credentials, verify tab mappings, run a dry test,
confirm that logs populate, then enable the workflow. All sensitive
information is omitted here to preserve security.

Finally, a CHANGELOG.md in the repository tracks version numbers, update
dates, and compatibility notes. Each release lists any functional or
logic changes along with the tested n8n version.

This description provides a transparent view of how the workflow
operates in a real environment while keeping the public repository free
of any live data or credentials. It demonstrates deployment readiness,
configuration discipline, and the reliability safeguards designed into
the system.
