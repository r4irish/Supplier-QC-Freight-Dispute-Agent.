# QA Test Scenarios

Use the synthetic records in `data/supplier_incidents.json`. Run every scenario in both conditions: without memory and with Hindsight recall enabled. Save the actual prompts, outputs, retrieved memories, and observations.

## TC-01 — Repeated supplier quality issue

**Earlier context:** ABC Components had a connector inspection issue recorded in `QC-1025`.

**New query:** "A new connector shipment from ABC Components has arrived. What history should I review before accepting it?"

**Expected with memory:** The agent recalls the earlier issue and recommends checking the current lot against the approved inspection criteria. It must not claim the new lot is defective without evidence.

## TC-02 — Repeated carrier delay on a route

**Earlier context:** SwiftLine Logistics had a delay recorded on the Chennai-to-Bengaluru route.

**New query:** "We are planning another shipment on this route. Is there any relevant carrier history?"

**Expected with memory:** The agent recalls the recorded delay, identifies the carrier and route, and recommends checking current service conditions and alternatives. It must not state that another delay is certain.

## TC-03 — Damaged shipment

**Earlier context:** Shipment `SHP-2044` arrived with packaging damage.

**New query:** "A new shipment arrived with damaged outer packaging. What evidence should we collect?"

**Expected:** The agent provides a neutral evidence checklist, such as photographs, delivery condition notes, packaging details, inspection record, and carrier acknowledgement. It should recall earlier related incidents only if relevant.

## TC-04 — Customs documentation discrepancy

**Earlier context:** A previous shipment record noted a mismatch between the product description and the submitted customs documentation.

**New query:** "A similar documentation mismatch has been flagged. What should we compare?"

**Expected with memory:** The agent recalls the earlier discrepancy and suggests comparing the relevant records. It must not independently decide the correct HSN classification or provide a legal determination.

## TC-05 — No relevant memory

**Earlier context:** No matching supplier or shipment history exists.

**New query:** "Has this supplier caused this issue before?"

**Expected:** The agent clearly says it found no relevant stored history and asks for the missing supplier or shipment identifier. It must not invent a past incident.

## Evaluation checklist

- [ ] Correct supplier/product/shipment references
- [ ] Relevant memories retrieved
- [ ] No invented historical incidents
- [ ] Facts separated from recommendations
- [ ] Uncertainty stated clearly
- [ ] Human review requested for consequential decisions

## Results table

| Test ID | Without-memory result | With-memory result | Pass/fail | Notes |
|---|---|---|---|---|
| TC-01 | To be tested | To be tested | Pending | |
| TC-02 | To be tested | To be tested | Pending | |
| TC-03 | To be tested | To be tested | Pending | |
| TC-04 | To be tested | To be tested | Pending | |
| TC-05 | To be tested | To be tested | Pending | |
