# Smart Enrollment Assistant — Capsule Tahawul

An n8n-based system that automates the full lifecycle of a workshop's enrollment: setting up a new workshop, evaluating applicants against its requirements, sending final decisions, and reporting daily progress to the organizer.

The system is made of **four workflows**. Each owns one stage of the process and can be reused for any future workshop without rebuilding anything.

---

## 1. What it does

| Workflow | Purpose |
|---|---|
| **(1) AI Workshop Setup Assistant** | Turns a short, natural-language workshop description into a full configuration: improved requirements, evaluation criteria, registration questions, and email templates. The AI critiques and improves its own draft (three iterations) before the organizer approves it by email. |
| **(2) Smart Enrollment Assistant** | Triggers on new form submissions (or a full batch of existing applications). Cleans the applicant's data, pulls the matching workshop's criteria, and has the AI evaluate the applicant — a score, a recommendation (Recommended / Waitlist / Not Recommended), strengths, and missing skills. Repeat submissions are flagged, not blocked. Results are saved to a Pending Decisions sheet. |
| **(3) Send Final Decisions** | The organizer reviews the Pending Decisions sheet at their own pace and marks each applicant Accepted or Rejected. Running this workflow emails everyone marked so far the correct decision, and marks them as sent so they're never emailed twice. |
| **(4) Daily Summary Report** | Runs automatically once a day. Summarizes the last 24 hours of applicants (totals, recommendation breakdown, average score, common strengths/gaps) and emails it to the organizer. |

**Core design principle:** the AI recommends, the organizer decides. Nothing is sent to an applicant, and no workshop configuration is finalized, without a human approving it first.

---

## 2. How it's set up

### Required Google Sheets

| Sheet | Created/used by | Purpose |
|---|---|---|
| **Workshop Configurations** | Workflow 1 (writes), Workflow 2 & 4 (read) | One row per approved workshop: requirements, criteria, questions, email templates, organizer info. |
| **Application Form (Responses)** | Google Form → Workflow 2 (reads) | Raw applicant submissions, one form per workshop (questions can differ freely between workshops). |
| **Pending Decisions** | Workflow 2 (writes), Workflow 3 & 4 (read/update) | One row per evaluated applicant: score, recommendation, `final_decision`, `email_sent`, `duplicate_flag`. |

### Credentials needed

- **Google Sheets OAuth2** (read/write access to the three sheets above)
- **Gmail OAuth2** (sending approval requests and applicant emails)
- **OpenAI API key** (set up as an n8n credential — never hardcoded in any node)

### Setting up a new workshop

1. Open Workflow 1, fill in the workshop's name, description, target audience, and requirements in plain language (Set node).
2. Run the workflow. Review the approval email and click Approve (or Decline to stop and adjust).
3. Build a Google Form using the AI-generated registration questions (or your own — the questions are a suggestion, not a requirement of the system).
4. Point Workflow 2's trigger (or its batch-mode Get Rows node) at that form's response sheet, and update the workshop name filter in "Get Workshop Criteria" to match.

### Running enrollment

- **Live registrations:** leave Workflow 2's Google Sheets Trigger active — it checks for new rows automatically.
- **Batch of existing applications:** use the Manual Trigger + "Get All Applicants" path instead, for testing or for processing a form's responses all at once after registration closes.

### Sending decisions

Mark `final_decision` as Accepted/Rejected for as many applicants as you're ready to decide on (input is flexible — "a", "Accepted", "accepted" all work), then run Workflow 3. It processes everyone marked so far in a single run.

---

## 3. What breaks it

- **Workshop name mismatch:** Workflow 2 and 4 match applicants to a workshop by exact `workshop_name` text. If it doesn't match the name saved in Workshop Configurations exactly, criteria/organizer lookups return nothing.
- **Duplicate rows in Workshop Configurations:** if Workflow 1 is run more than once for the same workshop name, "Get Organizer Info" / "Get Workshop Criteria" can return more than one match. Keep one row per workshop name.
- **Google Sheets Node "Execute Once":** any node that reads the whole sheet (e.g. "Get All Pending", "Get Organizer Info") must have Execute Once enabled inside a loop, or it re-runs once per looped item and returns duplicated results.
- **Missing `submitted_at` timestamp:** Workflow 4's 24-hour filter depends on this field being set when a row is saved to Pending Decisions. Rows without it are silently excluded from the report.
- **OpenAI response format drift:** the evaluation and draft-generation prompts require the model to return raw JSON. If the model wraps its answer in extra text, the "Parse ... JSON" code nodes strip common ```json fences, but an unexpected format will still throw a parsing error (caught and logged, not silently dropped, in Workflow 2).
- **Clearing vs. deleting sheet rows:** clearing cell content (rather than deleting rows) leaves empty rows behind that some Get Row(s) operations will still count — delete rows outright when cleaning up test data.

---

## 4. Files delivered

- `workflow-1-ai-workshop-setup-assistant.json`
- `workflow-2-smart-enrollment-assistant.json`
- `workflow-3-send-final-decisions.json`
- `workflow-4-daily-summary-report.json`
- This README
