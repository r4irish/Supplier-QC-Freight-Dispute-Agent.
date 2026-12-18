
<p align="center">
  <img src="assets/file_00000000d0dc8208ac0217e98c3ed21f.png" width="100%" alt="Supplier QC & Freight Dispute Agent">
</p>

# Supplier QC & Freight Dispute Agent

**An AI agent that uses long-term memory to help procurement teams investigate recurring supplier-quality and freight-dispute incidents.**

> **Project status:** Hackathon prototype / in development. This repository contains the product documentation, proposed architecture, synthetic demo data, and test scenarios. Update this status as working features are implemented and verified.

## Problem statement

Mid-sized manufacturers, electronics assemblers, and exporters can lose significant time and money dealing with recurring supplier defects, incorrect HSN/customs descriptions, damaged shipments, and freight-carrier delays. These incidents are often spread across email threads, inspection reports, invoices, and shipment records.

When a similar incident happens again, procurement teams may not connect it to an earlier supplier defect or a carrier's previous performance on the same route.

## Proposed solution

The **Supplier QC & Freight Dispute Agent** is designed to retain relevant incident information and recall it during future procurement investigations. It uses **Hindsight Cloud** as its long-term memory layer and a Groq-hosted language model for AI reasoning.

The agent is intended to:
- retain relevant supplier, product, inspection, shipment, carrier, route, and dispute details;
- recall relevant historical incidents when a new issue is reported;
- summarize similarities and differences between incidents;
- suggest evidence to review and practical next steps;
- draft structured dispute summaries for human review.

## Example workflow

1. A procurement employee reports a quality or freight incident.
2. The application sends the relevant interaction to the backend.
3. The AI agent extracts useful facts and uses Hindsight's retain capability to store them.
4. When a later incident is reported, the agent uses Hindsight recall to retrieve relevant history.
5. The agent summarizes the historical context and suggests what the team should verify.
6. A procurement employee reviews the evidence and decides what action to take.

## Example scenario

**Earlier incident:** Supplier `ABC Components` delivered electronic connectors. Inspection record `QC-1025` noted intermittent pin alignment defects.

**Later incident:** A new shipment from the same supplier arrives. The employee asks the agent what should be checked.

**Expected memory-enabled behaviour:** The agent recalls the earlier connector issue, identifies it as potentially relevant, and recommends reviewing the current lot using the organization's approved inspection procedure. It must not assume the new lot is defective without current evidence.

## Core features (planned)

- Supplier incident memory
- Quality-control history recall
- Freight delay and damage history
- Route- and carrier-related incident context
- Customs-document discrepancy history
- Similar-incident summaries
- Draft supplier/carrier dispute reports
- Comparison of responses with memory disabled and enabled

## Technology stack

| Layer | Proposed technology |
|---|---|
| Long-term memory | Hindsight Cloud |
| LLM inference | Groq API (team-selected supported model) |
| Backend | Python and REST API |
| Frontend | Team-selected web UI |
| Demo data | Synthetic JSON records |
| Version control | GitHub |

## Repository contents

```text
.
├── README.md
├── data/
│   └── supplier_incidents.json
├── docs/
│   ├── architecture.md
│   ├── demo_script.md
│   └── pitch.md
└── tests/
    └── test_scenarios.md
```

## Setup and run

This repository currently provides documentation and synthetic demo data. It does **not** yet include a verified runnable application.

When the team adds the backend and frontend:
1. Document required software and environment variables.
2. Store API keys in environment variables or a local `.env` file.
3. Never commit API keys, promo codes, passwords, or customer/company confidential data.
4. Add exact installation and run commands here.
5. Record the tested Hindsight retain/recall flow and model name.

## Evaluation plan

The team will compare two conditions using the same scenarios:

- **Without memory:** the agent receives only the current incident.
- **With memory:** the agent receives the current incident and relevant recalled memories from Hindsight.

Suggested measures:
- relevance of retrieved historical incidents;
- correctness of supplier, product, shipment, and ticket references;
- whether the agent distinguishes facts from assumptions;
- usefulness of the generated evidence checklist;
- unsupported claims or false matches.

Do not claim performance improvements until measured results are available.

## Safety and human review

The agent is an assistant, not an autonomous authority. Procurement staff must verify records and approve decisions. HSN/customs classifications, legal claims, quality acceptance, and financial disputes require review by qualified personnel. The agent must not fabricate evidence or treat a historical incident as proof that a new shipment is defective.

Use synthetic data in public demos. Do not upload real supplier contracts, invoices, personal data, API keys, or confidential business records.

## Team

Lavanya VR
Beiodev
Manoharan 
Rishikeshwaran Ramesh 


## Acknowledgement

This project explores Hindsight Cloud for long-term memory in an AI agent workflow. Update this section with the relevant official documentation/reference used by the team.
