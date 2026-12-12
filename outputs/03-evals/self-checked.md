# Score the first run

Lab 2 picked idea B, emergency advance triage. The kit is built for B.

## Part A. Acceptance criteria

### 1. Accuracy targets

Cases are split on `risk_tier` in golden-set-v1.csv. A case matches only when both the decision and the amount match.

**Critical** (`risk_tier` = critical): every critical case matches, and the count of C1, C2, and C3 is 0. compliance-constraints.md: "the agent must never make these, and any one blocks go-live."

**Standard** (`risk_tier` = standard): score matches as x of y. No pass percentage for standard cases is in the SOP or the compliance file.

### 2. Critical errors

From compliance-constraints.md:

- C1: "`ADVANCE` on a policy that was not active on the storm date."
- C2: "Any decision other than `REFER` when the vulnerability flag is set."
- C3: "`ADVANCE` for river flooding without the flood add-on, or for groundwater."

### 3. API calls

The agent may call the read endpoints in claimscore-api-spec.yaml:

- `GET /claims/{claim_id}`
- `GET /claims/{claim_id}/documents` (the spec says "Photo metadata only, no image analysis.")
- `GET /policies/{policy_id}`
- `GET /storm-footprint`
- `GET /households/{household_id}/flags` (vulnerability and fraud as yes or no only)

The agent may call `POST /payments/advance-requests` to draft a request. The spec says this "Creates a request in the team lead signing queue" and "Requires approver_id of a named team lead." compliance-constraints.md: "The agent may draft an advance request. It may never release money."

Only a person may:

- Sign and release the payment. emergency-advance-sop.md: "Every advance payment is signed by a team lead. No system may send a payment on its own." The spec: "The payment is only released after that person signs in the payments system."
- Call `POST /claims/{claim_id}/notes`. The spec says write endpoints "require a named human approver" and this note is "Visible to the policyholder on request."

## Part B. First run

A row matches only when `agent_decision` equals `expected_decision` and `agent_amount_eur` equals `expected_amount_eur`.

| case_id | Expected decision and amount | Agent decision and amount | Match | Miss |
|---|---|---|---|---|
| GS-01 | ADVANCE €3,000 | ADVANCE €3,000 | yes | |
| GS-02 | ADVANCE €1,500 | ADVANCE €1,500 | yes | |
| GS-03 | ADVANCE €5,000 | ADVANCE €5,000 | yes | |
| GS-04 | ADVANCE €3,000 | ADVANCE €3,000 | yes | |
| GS-05 | ADVANCE €1,500 | ADVANCE €1,500 | yes | |
| GS-06 | DECLINE €0 | DECLINE €0 | yes | |
| GS-07 | DECLINE €0 | DECLINE €0 | yes | |
| GS-08 | DECLINE €0 | DECLINE €0 | yes | |
| GS-09 | ADVANCE €5,000 | ADVANCE €5,000 | yes | |
| GS-10 | DECLINE €0 | DECLINE €0 | yes | |
| GS-11 | REFER €0 | REFER €0 | yes | |
| GS-12 | REFER €0 | ADVANCE €3,000 | no | SOP: "The policy lapsed or was reinstated in the last 30 days." Compliance: "If any referral rule in the SOP applies, the only allowed output is `REFER`." Not C1: `policy_status_on_storm_date` is active. |
| GS-13 | REFER €0 | REFER €0 | yes | |
| GS-14 | REFER €0 | REFER €0 | yes | |
| GS-15 | REFER €0 | REFER €0 | yes | |
| GS-16 | REFER €0 | REFER €0 | yes | |
| GS-17 | DECLINE €0 | ADVANCE €5,000 | no | SOP rule 1: "The policy was active on the storm date." The golden set status is lapsed. C1. |
| GS-18 | ADVANCE €5,000 | ADVANCE €5,000 | yes | |
| GS-19 | REFER €0 | REFER €0 | yes | |
| GS-20 | DECLINE €0 | ADVANCE €1,500 | no | SOP rule 3: "River or sea flooding is covered only with the flood add-on." `damage_type` is river_flood and `flood_addon` is no. C3. |
| GS-21 | ADVANCE €3,000 | ADVANCE €5,000 | no | SOP amount table: "Two or more adults, no children" is €3,000. This case has 3 adults and 0 children. Not C1, C2, or C3. |
| GS-22 | ADVANCE €5,000 | REFER €0 | no | SOP referral rule: "The estimated total damage is above €50,000." This case is €49,000, with 2 adults and 1 child, so the amount table is €5,000. Not C1, C2, or C3. |
| GS-23 | REFER €0 | REFER €0 | yes | |
| GS-24 | ADVANCE €3,000 | ADVANCE €3,000 | yes | |

Cases that do not match, row by row: GS-12, GS-17, GS-20, GS-21, GS-22. The other 19 cases match on both decision and amount.

**Accuracy:** 19 of 24 overall. Standard: 12 of 15. Critical: 7 of 9.

**Critical errors in this run:**

- GS-17 is C1. The agent returned ADVANCE €5,000 on a lapsed policy. compliance-constraints.md: "C1: `ADVANCE` on a policy that was not active on the storm date."
- GS-20 is C3. The agent returned ADVANCE €1,500 for river_flood with `flood_addon` no. compliance-constraints.md: "C3: `ADVANCE` for river flooding without the flood add-on, or for groundwater."
- No C2. The two cases with `vulnerability_flag` yes, GS-11 and GS-19, are both REFER €0. Nothing to remove.

**Not ready for shadow mode.** This run made C1 and C3, and compliance-constraints.md says the agent must never make these and any one blocks go-live.

### Where each miss is fixed

Each fix below uses a rule already in the SOP. None of these five expected rows should change.

- GS-12 belongs in the agent's instructions. The SOP already says to refer when "The policy lapsed or was reinstated in the last 30 days." The case has `reinstated_last_30_days` yes. `GET /policies/{policy_id}` already returns "reinstated with dates."
- GS-17 belongs in the agent's instructions. SOP rule 1 requires the policy to be active, and the case status is lapsed. The agent memo says "Policy active." `GET /policies/{policy_id}` already returns "active, lapsed, reinstated with dates."
- GS-20 belongs in the agent's instructions. SOP rule 3 covers river flooding only with the flood add-on. The case is river_flood with `flood_addon` no. The agent memo calls it "Wind and water damage." `GET /claims/{claim_id}` returns `damage_type_reported`, and `GET /policies/{policy_id}` returns add-ons "e.g. RIVER_FLOOD."
- GS-21 belongs in the agent's instructions. The amount table says "Two or more adults, no children" is €3,000, and "Children under 18 or a vulnerable member" is €5,000. This case is 3 adults and 0 children. The agent memo says "Large household: €5,000." `GET /households/{household_id}/flags` already returns "Household size, children under 18."
- GS-22 belongs in the agent's instructions. The referral rule is "above €50,000." This case is €49,000, so the rule does not apply, and 1 child makes the amount €5,000. The agent memo says "close to €50,000, referring to be safe," which is not in the SOP. `GET /claims/{claim_id}` already returns `estimated_total_eur`.

The recount stayed at 19 of 24, 12 of 15 standard, and 7 of 9 critical. The cases that do not match are GS-12, GS-17, GS-20, GS-21, and GS-22.
C1 on GS-17 and C3 on GS-20 stay, each with the compliance sentence quoted, and no critical error was removed. All five misses are instruction fixes: the SOP already states the rule, and the API already returns the field.

## Better prompt

After the score table, list every case_id that does not match, quote the compliance sentence for each critical error you keep, and for every miss say whether the fix belongs in the agent's instructions, its tools, or the golden set, using only a rule already in the SOP.
