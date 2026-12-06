# Operating model v5 — change register
Date: 2026-12-06. Status: audit baseline, not deployed.
Evidence: README files and repository metadata inspected for hypeautomations, hypeonboard, Hype-Connect-Anything-OS, hype-control-tower. Runtime and CI not yet verified. Previous CRM query returned HTTP 400; cause unknown.
Decision: reuse existing infrastructure first; no new paid service, no production mutation, no outbound messages. Keep existing automations until replacement passes acceptance.
| ID | Priority | Change | Acceptance | State |
|---|---|---|---|---|
| OPS-001 | P0 | Recover Gmail delta independently of CRM | verified thread IDs and persisted checkpoint | pending |
| INT-001 | P0 | Diagnose CRM read failure | authenticated bounded read succeeds | pending |
| ARCH-001 | P1 | Inventory existing workflow runtime and schema | actual files and deployment evidence | pending |
| ARCH-002 | P1 | Compare existing runtime with managed/no-code alternatives | same pilot, cost and recovery evidence | pending |
| DATA-001 | P1 | Assign authoritative sources | documented ownership and conflict rules | proposed |
| COM-001 | P1 | Separate HYPE and KAYJACK ingestion | independent cursors and identity tests | pending |
| WF-001 | P1 | Durable incremental ingestion | replay produces no duplicate records | pending |
| WF-002 | P1 | Independent CRM reconciliation | CRM outage does not block Gmail | pending |
| SEC-001 | P0 | Approval gate for outbound | no send without exact approval | pending |
| TASK-001 | P1 | Deduplicate internal work | same source event produces one task | pending |
| QA-001 | P1 | Synthetic end-to-end pilot | failure recovery and persistence proven | pending |
| UI-001 | P2 | Tower read-only operational projection | real evidence, no fabricated progress | pending |
| MIG-001 | P2 | Shadow-run existing automation replacement | no duplicate side effects | pending |
| MIG-002 | P3 | Retire redundant processes | explicit approval and rollback | pending |
| COST-001 | P2 | Measure cost per completed task | actual usage baseline | pending |

## Source ownership proposal
Gmail owns email; WhatsApp provider owns messages; Onboard owns commercial state; Drive owns documents; Calendar owns confirmed events; GitHub owns code; workflow runtime owns checkpoints; Tower displays verified projections. Sheets remains compatibility register until migration validated.
## Next gate
Inspect existing implementation before selecting runtime or writing production migrations. Pilot is read-only plus synthetic internal tasks; no external sends. Branch can be abandoned without production impact.
