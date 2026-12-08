# AI Lead Responder

An n8n workflow system designed for service businesses (like plumbers) to instantly capture, categorize, and draft replies to website inquiries, ensuring no lead is ever lost.

## The Problem
Small service businesses lose money because they can't reply to website inquiries fast enough. Furthermore, when they do reply, they have to manually triage emergencies (burst pipes) from standard requests (booking a service) and spam.

## The Solution
A multi-stage AI orchestration pipeline that runs locally. It catches form submissions, uses a local AI model (Qwen) to classify the urgency and draft a reply, and routes the data to specific review queues for human approval.

---

## Version History

### V1: The Foundation
*   **Function:** Captures form submissions, uses AI to draft a general reply, and logs it to a CSV file.
*   **Tech Stack:** n8n, Ollama (Qwen 1.5B), Docker.

### V2:
*   **Function:** Upgraded the AI prompt to force structured JSON output. The AI now categorizes the lead as `Emergency`, `Normal`, or `Spam`.
*   **Routing:** Implemented an n8n Switch node to route the data into three separate paths.
*   **Output:** Generates separate CSV files based on urgency. Spam is automatically dropped.

### V3:
*   **Function:** Built for reliability and fault tolerance.
*   **Parallel Audit Log:** Created a parallel execution path that saves the raw, untampered form data to a "Master Audit Log" *before* the AI processes it. This ensures no lead is ever lost if the AI crashes.
*   **Error Handling:** Configured the HTTP Request node to catch failures (e.g., if the local Ollama server goes offline) and route the data down a red "Manual Intervention" path, instructing the human to reply manually.
*   **Strict Guardrails:** Hardened the AI prompt to strictly reject off-topic, personal, or gibberish messages (categorizing them as `Spam` with an empty draft), preventing the AI from roleplaying or engaging in non-business conversations.

---

## Architecture
1.  **Trigger:** n8n Form (Name, Email, Message).
2.  **Parallel Split:** 
    *   *Path A (Audit):* Raw data is instantly saved to a Master CSV log.
    *   *Path B (Processing):* Data is sent to the AI Brain.
3.  **AI Brain:** HTTP Request to Ollama. The prompt forces the AI to return a JSON object containing a `category` and a `draft`.
4.  **Error Catch:** If the AI fails, the workflow routes to a fallback CSV that flags the lead for manual review.
5.  **Data Extraction:** A Code node parses the AI's JSON response into clean variables.
6.  **Traffic Cop (Switch):** Routes the clean data based on the `category` variable (Emergency, Normal, Spam).
7.  **Output:** Generates downloadable CSV logs for human review, grouped by urgency.

## Safety & Guardrails
*   **Master Audit Log:** Raw customer data is recorded before AI processing. The system never relies solely on the AI's output.
*   **Human-in-the-Loop:** The AI *does not* auto-send replies. A human must review the CSV log and manually send the message.
*   **Fault Tolerance:** If the AI goes offline, the system gracefully degrades and tells the human to handle the lead manually, rather than dropping the data.
*   **Local Privacy:** The AI runs locally via Ollama, meaning no customer data is sent to third-party APIs.

## Known Limitations
This workflow uses a lightweight local model (Qwen 1.5B) to keep costs at $0 and ensure privacy. While excellent at categorization and drafting core messages, small models occasionally hallucinate urgency (e.g., panicking at a simple "Hello") or lack conversational nuance. The strict prompt and the human approval step are designed to catch and correct these errors.
