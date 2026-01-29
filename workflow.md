01 – Lead Intake Webhook
        ↓
02 – Normalize Lead Payload
        ↓
03 – LLM Intent Classification
        ↓
04 – Parse AI Classification Output
        ↓
05 – Is High-Intent Sales Lead?
        ├── YES → 07 – Create / Update Contact (HubSpot)
        │            ↓
        │         08 – Log Sales Lead
        │
        └── NO → 06 – Is Support Request?
                     ├── YES → 09 – Log Support Lead
                     └── NO  → 10 – Log Manual Review Lead

Errors → 99 – Error Handler → 99.1 – Log Error
