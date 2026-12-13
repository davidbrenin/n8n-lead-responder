# AI Lead Responder

An n8n workflow system designed for service businesses (like plumbers) to instantly capture, categorize, and draft replies to website inquiries, ensuring no lead is ever lost.

## The Problem
Small service businesses lose money because they can't reply to website inquiries fast enough. Furthermore, when they do reply, they have to manually triage emergencies (burst pipes) from standard requests (booking a service) and spam.

## The Solution
A multi-stage AI orchestration pipeline. It catches real website form submissions, uses a high-performance LLM to classify the urgency and draft a reply, and pushes the drafts directly into the business owner's Gmail inbox for final human approval. 

*Note: This system is a **draft-only, human-in-the-loop** tool. It never auto-sends messages.*

---

## Version History

### V1: The Foundation
*   **Function:** Captures form submissions, uses AI to draft a general reply, and logs it to a CSV file.
*   **Tech Stack:** n8n, Ollama (Qwen 1.5B), Docker.

### V2:
*   **Function:** Upgraded the AI prompt to force structured JSON output. The AI categorizes leads as `Emergency`, `Normal`, or `Spam` and routes them accordingly. Spam is dropped.

### V3:
*   **Function:** Built for reliability.
*   **Parallel Audit Log:** Raw form data is saved *before* AI processing to ensure no lead is lost.
*   **Error Handling:** HTTP Request node catches AI offline failures and routes data down a red "Manual Intervention" path.

### V4:
*   **Function:** Replaced static CSV outputs with real-time mobile alerts via Discord Webhooks.

### V5:
*   **Function:** Replaced the internal n8n form with a Webhook trigger for external websites.
*   **Universal Config:** Added a centralized settings node for `Industry`, `Tone`, and `Emergency Rules`.
*   **Gmail Drafting:** Integrated the Gmail API to create ready-to-send drafts.

### V6:
*   **AI Upgrade:** Replaced the local 1.5B model with **Groq's GPT-OSS-120B**. This eliminated hallucinations, improved classification accuracy, and successfully defended against prompt injection attacks.
*   **PII Compliance:** Replaced local CSV audit logs with **Google Sheets**. Customer PII is now stored in a secure cloud database, removing the risk of local data breaches.
*   **Global Error Handler:** Added a secondary "Watchdog" workflow that alerts the operator via Discord if the primary workflow crashes.
*   **Idempotency & Frontend Failsafe:** Updated the frontend HTML/JS to disable the submit button on click. Additionally, if the n8n instance or Cloudflare tunnel is completely offline, the frontend catches the network failure and explicitly tells the customer to call instead of showing a false success message.

---

## Architecture (V6)

1.  **Trigger (Frontend):** External Website HTML Form (sends POST request via Webhook). Includes a JavaScript network failsafe. If the backend is unreachable, the user is prompted to call.
2.  **Client Config:** Defines business-specific variables (Industry, Tone, Rules).
3.  **Parallel Split:** 
    *   *Path A (PII Audit):* Raw data is instantly saved to a Google Sheet (Sheet1).
    *   *Path B (Processing):* Data is sent to the AI Brain.
4.  **AI Brain:** HTTP Request to Groq API (`GPT-OSS-120B`). The prompt forces the AI to return a strict JSON object containing a `category` and `draft`.
5.  **Failsafes & Error Catch:** 
    *   A JavaScript Code node parses the JSON and enforces guardrails (forces empty drafts to `Spam`, routes malformed JSON to `Manual Review`).
    *   If the Groq API is offline, the workflow routes the lead to a Google Sheet (`Manual Review` tab) via the red error path.
6.  **Traffic Cop (Switch):** Routes the clean data into Emergency, Normal, Spam, or Manual Review.
7.  **Output (Gmail):** 
    *   *Emergency & Normal:* Creates a ready-to-send Gmail Draft addressed to the customer.
    *   *Spam:* Dropped via a "No Operation" node.

## Safety & Guardrails
*   **Frontend Fault Tolerance:** If the local n8n instance or Cloudflare tunnel goes offline, the website's JavaScript catches the connection error and displays *"Error sending message. Please call us instead."* This prevents the customer from thinking their message was sent when it wasn't.
*   **Backend Fault Tolerance:** If the AI API goes offline or returns invalid JSON, the backend n8n workflow catches it and logs the lead to a **Manual Review** Google Sheet.
*   **Human-in-the-Loop:** The AI *never* auto-sends replies. A human reviews the Gmail draft and hits send.
*   **Prompt Injection Defense:** The system prompt explicitly instructs the AI to treat customer messages as untrusted input and ignore attempts to change its role.
*   **PII Protection:** All customer data (names, emails, messages) is routed to Google Sheets, ensuring zero PII is stored on local hardware.

## Known Limitations
*   **Rate Limits:** The Groq free tier limits requests to 30 RPM. If exceeded, the backend gracefully routes leads to the Manual Review Sheet.
*   **OAuth Token Expiry:** If the Google Cloud App is left in "Testing" mode, Gmail tokens expire every 7 days. **Ensure the app is set to "In Production" in the Google Cloud Console.**

---

## Deployment & Setup Runbook

### Prerequisites
- n8n instance (Docker recommended)
- Groq API Key (Free tier)
- Google Cloud Project (Gmail API & Google Sheets API enabled)
- Cloudflare Tunnel (for exposing local n8n webhooks securely to Vercel)

### Credential Setup
1. **Groq:** Add a Header Auth credential in n8n with the name `Authorization` and value `Bearer YOUR_GROQ_KEY`.
2. **Google:** Connect your Gmail and Google Sheets using OAuth2. 
3. **Webhook:** Copy the Production Webhook URL from n8n and paste it into the `index.html` file.

### Operational Boundaries
- **Draft Only:** This system **never** auto-sends emails.
- **PII:** Customer data is handled via your Google Workspace account. Ensure your Google Cloud project complies with local data protection laws (GDPR/CCPA).
- **Testing:** See `TESTING.md` for the manual QA matrix used to validate the system against edge cases (spam, prompt injection, empty messages, network failures).
