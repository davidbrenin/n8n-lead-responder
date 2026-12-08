# AI Lead Responder

An n8n workflow system designed for service businesses (like plumbers) to instantly capture, categorize, and draft replies to website inquiries, ensuring no lead is ever lost.

## The Problem
Small service businesses lose money because they can't reply to website inquiries fast enough. Furthermore, when they do reply, they have to manually triage emergencies (burst pipes) from standard requests (booking a service) and spam.

## The Solution
A multi-stage AI orchestration pipeline that runs locally. It catches form submissions, uses a local AI model (Qwen) to classify the urgency and draft a reply, and routes the data to specific review queues for human approval.

---

## Version History

### V1: The Reliable Pipe
*   **Function:** Captures form submissions, uses AI to draft a general reply, and logs it to a CSV file.
*   **Tech Stack:** n8n, Ollama (Qwen 1.5B), Docker.

### V2: The Judgment Layer
*   **Function:** Upgraded the AI prompt to force structured JSON output. The AI now categorizes the lead as `Emergency`, `Normal`, or `Spam`.
*   **Routing:** Implemented an n8n Switch node to route the data into three separate paths.
*   **Output:** Generates separate CSV files based on urgency (e.g., Emergency leads are flagged separately from Normal bookings). Spam is automatically dropped.

---

## Architecture
1.  **Trigger:** n8n Form (Name, Email, Message)
2.  **AI Brain:** HTTP Request to Ollama. The prompt forces the AI to return a JSON object containing a `category` and a `draft`.
3.  **Data Extraction:** A Code node parses the AI's JSON response into clean variables.
4.  **Traffic Cop (Switch):** Routes the clean data based on the `category` variable.
5.  **Output:** Generates downloadable CSV logs for human review.

## Safety & Guardrails
*   **Human-in-the-Loop:** The AI *does not* auto-send replies. A human must review the CSV log and manually send the message.
*   **Hallucination Protection:** Routing the AI's output into separate queues ensures that an AI mistake (like giving a casual reply to a flooding emergency) is caught by a human before it reaches the customer.
*   **Local Privacy:** The AI runs locally via Ollama, meaning no customer data is sent to third-party APIs.

## Known Limitations (Small Language Model)
This workflow uses a lightweight local model (Qwen 1.5B) to keep costs at $0 and ensure privacy. While excellent at categorization and drafting the core message, it occasionally struggles with conversational nuance (e.g., repeating the customer's question back to them). The human approval step catches these errors.
