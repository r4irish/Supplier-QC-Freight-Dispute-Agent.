# System Architecture

## Proposed components

1. **Procurement UI** — accepts an incident report and displays the response, recalled memories, and evidence checklist.
2. **Backend API** — validates requests, coordinates the agent workflow, and returns structured results.
3. **AI agent / Groq** — interprets the incident and prepares a response.
4. **Hindsight Cloud** — retains useful incident context and recalls relevant historical memories.
5. **Synthetic incident data** — safe sample records for development and demonstrations.

## Proposed flow

```mermaid
flowchart TD
    A[Procurement employee] --> B[Web interface]
    B --> C[Backend API]
    C --> D[AI agent using Groq]
    D --> E[Hindsight retain]
    D --> F[Hindsight recall]
    E --> G[(Long-term incident memory)]
    G --> F
    F --> D
    D --> H[Incident summary and evidence checklist]
    H --> B
    H --> I[Human review and decision]
```

## Memory design

Potential facts to retain:
- supplier and product identifiers;
- incident date and shipment reference;
- inspection findings and evidence references;
- carrier, route, and delay/damage details;
- customs-document discrepancy descriptions;
- dispute status and resolution.

Store only information needed for the use case. Use stable identifiers where possible. Avoid storing secrets or unnecessary personal data.

## Important implementation note

This is a proposed architecture, not proof that every component has been implemented. Update this document to match the actual API calls, data flow, model, and UI after integration. Confirm the current Hindsight API syntax from its official documentation rather than guessing endpoint names or request fields.
