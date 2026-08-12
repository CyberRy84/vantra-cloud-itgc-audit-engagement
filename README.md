# Vantra Cloud Internal Controls Testing / Audit Engagement

A GRC/internal audit portfolio project: a full IT General Controls (ITGC) testing engagement against Vantra Cloud, combining a self-hosted open-source GRC platform (Eramba Community Edition) with a detailed Excel audit workpaper — reflecting how real internal audit work actually gets done, across both a formal control-tracking tool and the granular sample-testing mechanics that even mature GRC programs still run in spreadsheets.

## What This Demonstrates

- Real-world audit test design: control objective, test procedure, sample size and selection method (100% population testing vs. random/judgmental sampling), and defined pass/fail criteria for four IT general controls
- Hands-on operation of a real, self-hosted GRC platform — including diagnosing and working around several genuine platform bugs in a pre-release UI, rather than abandoning the tool at the first obstacle
- Two-part exception documentation (what failed, and its root cause) for every finding, rather than surface-level pass/fail reporting
- Defending a finding under real stakeholder pushback — one exception held after evidence verification, one exception's risk rating and remediation timeline adjusted after a legitimate counterpoint, demonstrating professional judgment rather than a one-sided "auditor is always right" narrative
- A closed-loop connection to this portfolio's earlier Risk Assessment: three of five exceptions identified through testing trace directly back to risks flagged on paper in an earlier engagement, validating that risk identification and control testing are complementary, not redundant

## Scenario

This engagement continues the Vantra Cloud narrative from this portfolio's first two projects. Following the earlier Risk Assessment and Security Policy work, this project performs actual internal controls testing against four IT general controls: User Access Provisioning, User Access Deprovisioning, Change Management Approval, and Backup & Recovery Testing — each tested against Vantra Cloud's own documented Information Security Policy.

## Documents in This Repository

| Document | What It Is | What It Proves |
|---|---|---|
| [`vantra-cloud-itgc-findings-memo.md`](./vantra-cloud-itgc-findings-memo.md) | The polished audit deliverable: control-by-control results, two-part exceptions with root cause, risk ratings, remediation with owner/target date, and the stakeholder pushback discussion | Professional audit reporting for a leadership/audit-committee audience |
| [`vantra-cloud-itgc-testing-workpaper.xlsx`](./vantra-cloud-itgc-testing-workpaper.xlsx) | The underlying audit workpaper: sample-by-sample testing detail across all 4 controls, with live formulas rolling up totals and exception rates | Granular, auditable testing evidence — the actual mechanics of control testing |
| [`evidence/`](./evidence) | Screenshots of the Eramba control library, test methodology detail, logged test results, and the workpaper's exception log | Verifiable evidence that testing was actually designed and executed, not just described |

## Methodology Notes

**Intentional findings disclosure:** This is a self-directed portfolio project using a simulated test population built specifically for this engagement. Several exceptions — including specific access provisioning, deprovisioning, change management, and backup testing gaps — were intentionally constructed to produce realistic, well-documented findings, consistent with the same transparency standard applied throughout this portfolio's earlier projects. Each exception is nonetheless documented with the rigor that would apply to a finding from a live environment: root cause, risk rating, and a specific remediation with owner and target date.

**Eramba platform limitations:** Eramba Community Edition v3.30.1's current interface has confirmed limitations affecting this engagement. One audit record's Conclusion field could not be corrected after initial save — this matches an independently reported bug on Eramba's own community forum, ["BUG - Controls in Design can not be set in community edition"](https://discussions.eramba.org/t/bug-controls-in-design-can-not-be-set-in-community-edition/9021), describing the same "new interface prevents editing certain saved field values" pattern. Separately, the Audit date picker in the Internal Controls module consistently set dates one year off from the intended year (e.g., 2027 instead of 2026); this was observed directly during this engagement and was not independently corroborated against a specific forum report at the time of writing. Both are documented here transparently rather than hidden. The Excel workpaper and Findings Memo are the authoritative source for all actual test dates, sample-level results, and conclusions; Eramba's control library and audit records serve as platform-operation evidence.
