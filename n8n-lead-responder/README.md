# AI Lead Responder

An n8n workflow system designed for service businesses (like plumbers) to instantly capture, categorize, and draft replies to website inquiries, ensuring no lead is ever lost.

## The Problem
Small service businesses lose money because they can't reply to website inquiries fast enough. Furthermore, when they do reply, they have to manually triage emergencies (burst pipes) from standard requests (booking a service) and spam.

## The Solution
A multi-stage AI orchestration pipeline that runs locally. It catches real website form submissions, uses a local AI model (Qwen) to classify the urgency and draft a reply, and pushes the drafts directly into the business owner's Gmail inbox for final human approval.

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
*   **Error Handling:** Configured the HTTP Request node to catch failures (e.g., if the local Ollama server goes offline) and route the data down a red "Manual Intervention" path.

### V4:
*   **Function:** Replaced the static CSV outputs for valid leads with real-time mobile alerts.
*   **Integration:** Connected the n8n workflow to a Discord Webhook.

### V5:
*   **Real Website Integration:** Replaced the internal n8n form with a Webhook trigger, allowing direct connections from external client websites (HTML/JS).
*   **Universal Config Node:** Added a centralized settings node to define `Industry`, `Tone`, and `Emergency Rules`. The system can now be adapted for lawyers, mechanics, or any service business instantly without rewriting the prompt.
*   **Gmail Drafting:** Replaced Discord notifications with the Gmail API. The AI now creates formatted, ready-to-send drafts directly in the business owner's inbox.
*   **Bulletproof JavaScript:** Upgraded the parsing logic with a `try/catch` block to handle malformed AI output. Added a failsafe that automatically re-classifies empty AI drafts as `Spam` (catching gibberish that the AI fails to recognize).

---

## Architecture (V5)
1.  **Trigger:** External Website HTML Form (sends POST request via Webhook).
2.  **Client Config:** Defines business-specific variables (Industry, Tone, Rules).
3.  **Parallel Split:** 
    *   *Path A (Audit):* Raw data is instantly saved to a Master CSV log.
    *   *Path B (Processing):* Data is sent to the AI Brain.
4.  **AI Brain:** HTTP Request to local Ollama. The prompt forces the AI to return a strict JSON object containing a `category` and a `draft`.
5.  **Failsafes & Error Catch:** 
    *   If the AI server is offline, the workflow routes to a manual fallback CSV.
    *   A JavaScript Code node parses the JSON and forces any empty `Normal` drafts into the `Spam` category.
6.  **Traffic Cop (Switch):** Routes the clean data into Emergency, Normal, Spam, or Manual Review.
7.  **Output (Gmail):** 
    *   *Emergency & Normal:* Creates a ready-to-send Gmail Draft addressed to the customer, containing the AI's suggested reply.
    *   *Spam:* Dropped via a "No Operation" node.

## Safety & Guardrails
*   **Human-in-the-Loop:** The AI *never* auto-sends replies. A human reviews the Gmail draft and hits send.
*   **Master Audit Log:** Raw customer data is recorded before AI processing. The system never relies solely on the AI's output.
*   **Fault Tolerance:** If the AI goes offline, the system routes the lead to a CSV fallback. If the AI hallucinates or returns invalid JSON, the system catches it and flags it for manual review.
*   **Local Privacy:** The AI runs locally via Ollama, meaning no customer data is sent to third-party AI APIs.

## Known Limitations
This workflow uses a lightweight local model (Qwen 1.5B) to keep costs at $0 and ensure privacy. While excellent at categorization and drafting core messages, small models occasionally hallucinate urgency (e.g., panicking at a simple "Hello") or lack conversational nuance. The strict prompt, the JavaScript failsafes, and the human approval step are designed to catch and correct these errors.
