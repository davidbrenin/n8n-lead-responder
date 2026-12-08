# AI Lead Responder (Demo 1)

## The Problem
Small service businesses lose leads because they can't reply to website inquiries fast enough. 

## The Solution
An n8n workflow that catches form submissions, uses a local AI model (Qwen) to draft a reply, and logs the draft to a CSV file for human approval.

## Architecture
1. **Trigger:** n8n Form (Name, Email, Message)
2. **AI Brain:** HTTP Request to Ollama (Local Qwen model)
3. **Data Mapping:** Extracting the customer info and AI draft
4. **Output:** Generating a downloadable CSV for the business owner.

## Safety & Guardrails
The AI *does not* auto-send replies. A human must review the CSV log and manually send the message. This prevents AI hallucinations from damaging the business's reputation.
