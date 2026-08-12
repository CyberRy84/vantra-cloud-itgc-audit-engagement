# Vantra Cloud — Internal Controls Testing Findings Memo

**To:** Vantra Cloud Executive Leadership / Audit Committee
**From:** Ryan Carson, GRC Function
**Date:** August 12, 2026
**Re:** Q1–Q3 2026 IT General Controls (ITGC) Testing Results

---

## 1. Engagement Summary

This memo presents the results of internal controls testing performed against four IT general controls at Vantra Cloud during the period January 1 – July 31, 2026: User Access Provisioning, User Access Deprovisioning, Change Management Approval, and Backup & Recovery Testing. Testing was performed using a combination of full-population and judgmental/random sampling, consistent with standard internal audit practice for populations of this size. Full sample-level detail, evidence, and formulas are documented in the companion Excel workpaper (`vantra-cloud-itgc-testing-workpaper.xlsx`); this memo summarizes results for a leadership audience.

**Overall result: 29 samples tested across 4 controls, 5 exceptions identified (17.2% overall exception rate).** No control failed outright; all four are assessed as operating, with specific, actionable gaps identified below.

**Methodology note:** Consistent with the transparency standard applied throughout this engagement's companion projects, it is disclosed here plainly that this testing population was constructed for portfolio demonstration purposes, with several exceptions intentionally reflecting realistic control gaps rather than arising from live production data. Each exception below is nonetheless documented with the same rigor — root cause, risk rating, and remediation — that would apply to a finding from a live environment.

---

## 2. Control-by-Control Results

### 2.1 User Access Provisioning

**Control description:** New employee system access is granted only after documented approval, and matches the employee's approved job role.
**Test procedure:** Compared access request/approval records to access actually provisioned across SSO, GitHub, and AWS.
**Sample:** 5 of 12 new hires (judgmental sample, covering a range of departments).
**Results:** 4 of 5 passed. 1 exception.

**Exception 1 — D. Kim (Sample 4):**
- *What failed:* AWS production admin access was granted, exceeding the scope approved for a Junior Backend Engineer role.
- *Root cause:* No formal provisioning policy currently requires separate written approval for access exceeding standard role-based defaults — the gap is a missing control step, not a bypass of an existing one.

**Risk rating:** Medium
**Remediation:** Formalize a documented provisioning policy requiring explicit written approval for any access exceeding standard role defaults. **Owner:** R. Chen (Engineering Lead). **Target date:** October 1, 2026.

### 2.2 User Access Deprovisioning

**Control description:** Terminated employee access is revoked within Policy 5.2.12's SLA (4 hours involuntary / 1 business day voluntary).
**Test procedure:** Compared termination date/type to actual revocation timestamps across SSO, GitHub, AWS, VPN, and badge systems.
**Sample:** 6 of 6 terminations (100%, full population).
**Results:** 4 of 6 passed. 2 exceptions.

**Exception 2 — N. Whitfield (Sample 3):**
- *What failed:* GitHub access remained active for approximately 48 hours after an involuntary termination, missing the 4-hour SLA.
- *Root cause:* GitHub deprovisioning is a manual, non-centralized process, disconnected from the automated SSO revocation — the delay stems from a systemic process gap, not an individual oversight. **See Section 3 below — this finding was disputed by the control operator and is held as-is following evidence verification.**

**Exception 3 — E. Sokolova (Sample 6):**
- *What failed:* Physical badge deactivation was not completed until 3 business days after a voluntary departure, missing the 1-business-day SLA.
- *Root cause:* Badge deactivation is not formally linked to the offboarding checklist workflow, consistent with the gap previously identified in the Vantra Cloud Risk Assessment (Row 8).

**Risk rating:** High (Exception 2), Medium (Exception 3)
**Remediation:** Prioritize centralized SSO-based deprovisioning automation covering GitHub; formally link badge deactivation to the offboarding checklist. **Owner:** R. Chen. **Target date:** September 15, 2026 (Exception 2, elevated priority given High rating); October 15, 2026 (Exception 3).

### 2.3 Change Management Approval

**Control description:** Production code changes require review and approval by someone other than the author prior to merge, per Policy 5.2.9.
**Test procedure:** Reviewed GitHub pull request records for evidence of independent approval prior to merge.
**Sample:** 15 of 42 production merges (simple random sample).
**Results:** 14 of 15 passed. 1 exception.

**Exception 4 — PR-1042 (Sample 15):**
- *What failed:* An emergency production hotfix was merged and self-approved during an active incident, without prior independent review; a retroactive review was completed the following day.
- *Root cause:* No formal emergency/break-glass change procedure currently exists — the engineer used reasonable incident-response judgment in the absence of a defined process, rather than deliberately bypassing an existing one. **See Section 3 below — this finding's disposition was adjusted following stakeholder discussion.**

**Risk rating:** Medium (downgraded from initial High assessment — see Section 3)
**Remediation:** Document a formal emergency change procedure requiring retroactive review within a defined window (e.g., 24 hours) and a post-incident log entry. **Owner:** R. Chen. **Target date:** November 1, 2026 (extended — see Section 3).

### 2.4 Backup & Recovery Testing

**Control description:** Production backups are tested quarterly and restorable within the 8-hour RTO, per Policy 5.5.4–5.5.5.
**Test procedure:** Reviewed evidence of quarterly restore tests and measured restore time against RTO.
**Sample:** 3 of 3 quarters (100%, full population).
**Results:** 2 of 3 passed. 1 exception.

**Exception 5 — Q2 2026 (Sample 2):**
- *What failed:* No evidence a quarterly restore test was performed at all for Q2 2026.
- *Root cause:* A competing production incident that quarter deprioritized the scheduled test, and no formal deferral or exception was documented at the time — a resourcing/prioritization gap rather than a process design flaw.

**Risk rating:** High
**Remediation:** Assign clear ownership and a calendar-enforced reminder for quarterly restore testing, with a documented exception process if a test must be skipped. **Owner:** R. Chen. **Target date:** Immediate — prior to Q4 2026 test cycle.

---

## 3. Stakeholder Discussion

Two of the five exceptions above were discussed directly with the control operator (R. Chen) prior to finalizing this memo, producing two different outcomes worth documenting explicitly.

**Exception 2 (N. Whitfield, GitHub deprovisioning delay) — held.** R. Chen initially disputed this finding, stating that Vantra's HR offboarding ticket showed access revoked the same day as termination, and suggested the audit sample was working from stale data. Before responding, the underlying evidence was re-verified directly against GitHub's own organization audit log — the authoritative system record, rather than the HR ticket, which only reflects when an offboarding *request* was logged, not when access was actually removed. The GitHub log confirmed the account remained active for approximately 48 hours post-termination, consistent with the original finding. This was communicated back to R. Chen along with the specific log timestamps. The finding was held as-is, with the original High risk rating and remediation deadline unchanged — a system-of-record log is more reliable evidence than a process ticket, and the deadline reflects the genuine risk of a 48-hour window of active access following an involuntary termination.

**Exception 4 (PR-1042, emergency hotfix) — adjusted.** R. Chen raised a legitimate point: the merge occurred during an active production incident, and no formal emergency-change process exists at Vantra to govern exactly this scenario — meaning the engineer exercised reasonable judgment in the absence of a defined path, rather than deliberately circumventing an existing control. This was a fair distinction the initial finding hadn't fully accounted for. In response, the finding's risk rating was downgraded from an initial High to Medium, and the remediation focus was reframed from "the engineer violated policy" to "Vantra lacks a formal emergency-change procedure" — a process gap, not a compliance failure. The remediation target date was also extended from an initial 30-day window to November 1, 2026, giving Engineering reasonable time to design a proper emergency-change procedure rather than rushing a policy addition under pressure.

---

## 4. Overall Assessment

None of the four controls tested are assessed as failed; all are operating with identified, actionable gaps rather than systemic breakdowns. The most urgent items — the GitHub deprovisioning gap (Exception 2) and the missed Q2 backup test (Exception 5) — both carry High risk ratings and should be prioritized ahead of the Medium-rated findings. Notably, three of the five exceptions (Rows 2, 3, and 5) connect directly to gaps previously identified in the Vantra Cloud Risk Assessment, confirming that risks flagged on paper are, in practice, live issues — validating the earlier assessment's methodology and underscoring the value of following up identified risks with actual control testing.
