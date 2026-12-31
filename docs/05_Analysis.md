# Analysis and recommendations

## Evidence and method
This review used the November 2026 scenario, business requirements, software specification, process diagram, stories and test designs. The analysis compared the current and proposed steps, traced each functional requirement to a test and checked the business rules against the examples. No interviews, field observations, production records or executed tests are claimed.

## Tools and materials
Markdown holds the specifications. SVG and PNG show the process. CSV supports test recording in a spreadsheet. Git tracks the documentation and PDF provides a reading copy. These are documentation tools. The project does not specify a production stack.

## Worked example
A clerk records 25 units against a known SKU. INV-FR-01 defines the fields, INV-US-01 describes the clerk’s goal and INV-UAT-01 expects an increase of 25. A retry with the same reference needs a separate duplicate check.

## Process decision
Post a validated receipt once. If an issue exceeds stock, reject it without changing either record. For adjustments, require a reason and supervisor approval before posting. This adds an approval step where the risk of unexplained changes is highest.

## Gaps to settle before a pilot
- Define whether stock on hand includes reserved units. Until this is agreed, do not promise that every displayed unit is available for sale.
- Decide who can override a duplicate reference and how a clerk reconciles receipts entered after an outage.
- Agree operating hours, workload, the starting timestamp for latency and who signs off the SKU list.

## How to interpret the measures
Sum absolute differences for each counted SKU before dividing by total physical units. Multiply the result of one minus that fraction by 100. Mark a zero denominator as undefined and investigate it separately. The score can be negative for large discrepancies. Report raw variance alongside the rate. Pair receipt confirmation and visibility events by transaction ID.

## Recommended next step
Walk a clerk, a supervisor and a sales coordinator through one normal receipt, one duplicate and two simultaneous issues. Compare ledger and screen balances after each step before discussing targets.

## Additional checks for discussion
These examples extend the original eight scenarios. Inputs are hypothetical and the expected behaviour is proposed. IDs below use the INV prefix.

| Link | Illustrative input | Expected behaviour |
|---|---|---|
|FR-01|Repeat one supplier, SKU and receipt reference|No second posting without recorded exception approval|
|FR-02|Submit zero, then an unknown SKU|Both rejected with a specific reason|
|FR-03|Two users each issue 7 of 10 units|Only one succeeds and 3 units remain|
|FR-06|Clerk attempts self-approval|No movement or approval recorded|
|NFR-04|Interrupt a posting between writes|Ledger and balance both remain unchanged|