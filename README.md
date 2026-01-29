🚀 AI-Powered CRM Lead Qualification & Routing System

An end-to-end AI-powered lead qualification and routing system built using n8n, OpenAI, HubSpot, and Google Sheets.

This project demonstrates how LLMs can be used in real-world GTM workflows to automatically classify, route, and log inbound leads with full observability and error handling.

📌 Features

✅ Webhook-based lead intake
✅ AI-powered intent classification (OpenAI)
✅ Confidence-based routing logic
✅ Automated HubSpot CRM integration
✅ Google Sheets logging (Sales / Support / Manual Review)
✅ Error handling with audit trail
✅ Production-grade workflow design
✅ No-code / Low-code implementation

🧠 System Architecture
🔹 Workflow Overview

🏗️ Architecture Diagram
flowchart LR
    A[Webhook: Lead Intake] --> B[Normalize Lead Data]
    B --> C[LLM Intent Classification]
    C --> D[Parse AI Output]

    D --> E{High-Intent Sales?}

    E -->|Yes| F[Create / Update Contact<br>HubSpot]
    F --> G[Log Sales Lead<br>Google Sheets]

    E -->|No| H{Support Request?}

    H -->|Yes| I[Log Support Lead<br>Google Sheets]
    H -->|No| J[Log Manual Review<br>Google Sheets]

    D --> K[Error Trigger]
    K --> L[Log Error<br>Google Sheets]

🧩 Tech Stack
Layer	Tool
Orchestration	n8n
AI / LLM	OpenAI (GPT-4 / GPT-4o-mini)
CRM	HubSpot
Logging	Google Sheets
Trigger	Webhook
Auth	HubSpot Private App Token
🔁 Workflow Breakdown
1️⃣ Lead Intake

Incoming lead via webhook:

{
  "name": "Rahul Mehta",
  "email": "rahul@example.com",
  "company": "FinTech Labs",
  "message": "We need AI automation",
  "source": "website"
}

2️⃣ AI Intent Classification

The LLM classifies:

Intent → sales / support / general

Confidence score

Urgency

Reasoning

Example output:

{
  "intent": "sales",
  "confidence": 0.9,
  "urgency": "medium",
  "reasoning": "User is interested in AI automation services."
}

3️⃣ Decision Logic
Condition	Action
Sales + confidence > 0.8	Create HubSpot contact
Support	Log to support sheet
Else	Manual review
🔗 HubSpot Integration
Contact Creation

Fields created:

Name

Email

Company

Lead Status

AI Confidence

📊 Google Sheets Logging
Sales Leads

Logged fields:

Timestamp

Name

Email

Company

Intent

Confidence

Urgency

Status

Sheets used:

sales_leads

support_leads

manual_review

errors

🚨 Error Handling

✔ Global Error Trigger
✔ Failed executions logged
✔ Debug-friendly
✔ No silent failures

📁 Repository Structure
ai-powered-crm-lead-qualification/
│
├── workflow/
│   ├── n8n-workflow.json
│   └── n8n-workflow-screenshots/
        ├── 01-webhook.png
│       ├── 02-normalize.png
│       ├── 03-llm-classifier.png
│       ├── 04-hubspot.png
├── screenshots/
│   ├── hubspot-contact.png
│   ├── google-sheets-log.png
│   ├── workflow-overview.png
│
├── workflow.md
├── README.md
└── LICENSE

🧪 How to Run

Import workflow JSON into n8n

Configure:

OpenAI API Key

HubSpot Private App Token

Google Sheets credentials

Trigger webhook

Watch automation execute end-to-end

📈 Use Cases

AI-powered CRM automation

Sales lead qualification

Customer support triage

GTM workflow automation

LLM orchestration demo

🏆 Resume-Ready Summary

Built an AI-powered CRM automation using n8n, OpenAI, and HubSpot to classify inbound leads, route them based on intent and confidence, and log outcomes with full observability. Implemented LLM-based decision logic, CRM integration, and production-grade error handling.

🙌 Author

Akshay Gwasikoti
AI Automation | LLM Workflows | GTM Engineering