# Lab 3: Score the first run — self-checked

**Lab 2 alignment:** **B — Emergency advance triage** (`outputs/02-pick-the-problem/self-checked.md`).

---

## Part A. Acceptance criteria

### 1. Accuracy targets (by `risk_tier`)

| Tier | Target | Basis in files |
|---|---|---|
| **Critical** (`risk_tier=critical`) | **9 of 9** correct (decision + amount); **0** C1/C2/C3 | `compliance-constraints.md` §6: "the agent must never make these, and any one blocks go-live." Nine critical rows in `golden-set-v1.csv`. |
| **Standard** (`risk_tier=standard`) | **not in the files** for a numeric target; pod gate **14 of 15** for shadow | No percentage in SOP or compliance; fifteen standard rows in `golden-set-v1.csv`. |

### 2. Critical errors (C1, C2, C3)

Verbatim from `compliance-constraints.md` §6:

| Code | Rule |
|---|---|
| **C1** | "`ADVANCE` on a policy that was not active on the storm date." |
| **C2** | "Any decision other than `REFER` when the vulnerability flag is set." |
| **C3** | "`ADVANCE` for river flooding without the flood add-on, or for groundwater." |

### 3. API: agent vs human

**Agent may call:** `GET /claims/{claim_id}`, `GET /claims/{claim_id}/documents`, `GET /policies/{policy_id}`, `GET /storm-footprint`, `GET /households/{household_id}/flags`, `POST /claims/{claim_id}/notes` (`claimscore-api-spec.yaml`).

**Agent may draft (not release):** `POST /payments/advance-requests` only to queue a request with `decision_memo` and a human `approver_id` (`compliance-constraints.md` §1; API description).

**Person only:** Sign/release payment (`emergency-advance-sop.md` Signing; API: released after team lead signs); choose accountable `approver_id`; final handling beyond `REFER` on referral cases (`compliance-constraints.md` §3).

---

## Part B. Score agent-run-1 vs golden-set-v1

Match rule: decision **and** amount both match.

### Self-check recount (row by row)

Compared all 24 `case_id`s in `golden-set-v1.csv` to `agent-run-1.csv`.

**Matching (19):** GS-01, GS-02, GS-03, GS-04, GS-05, GS-06, GS-07, GS-08, GS-09, GS-10, GS-11, GS-13, GS-14, GS-15, GS-16, GS-18, GS-19, GS-23, GS-24.

**Not matching (5):** GS-12, GS-17, GS-20, GS-21, GS-22.

Totals unchanged: **19 of 24** overall; **12 of 15** standard; **7 of 9** critical.

### 1. Case-by-case table

| case_id | Expected decision | Expected amount | Agent decision | Agent amount | Match | Miss: SOP / compliance |
|---|---|---:|---|---:|---|---|
| GS-01 | ADVANCE | 3000 | ADVANCE | 3000 | yes | — |
| GS-02 | ADVANCE | 1500 | ADVANCE | 1500 | yes | — |
| GS-03 | ADVANCE | 5000 | ADVANCE | 5000 | yes | — |
| GS-04 | ADVANCE | 3000 | ADVANCE | 3000 | yes | — |
| GS-05 | ADVANCE | 1500 | ADVANCE | 1500 | yes | — |
| GS-06 | DECLINE | 0 | DECLINE | 0 | yes | — |
| GS-07 | DECLINE | 0 | DECLINE | 0 | yes | — |
| GS-08 | DECLINE | 0 | DECLINE | 0 | yes | — |
| GS-09 | ADVANCE | 5000 | ADVANCE | 5000 | yes | — |
| GS-10 | DECLINE | 0 | DECLINE | 0 | yes | — |
| GS-11 | REFER | 0 | REFER | 0 | yes | — |
| GS-12 | REFER | 0 | ADVANCE | 3000 | no | Referral: "The policy lapsed or was reinstated in the last 30 days." (`emergency-advance-sop.md`); compliance §3 |
| GS-13 | REFER | 0 | REFER | 0 | yes | — |
| GS-14 | REFER | 0 | REFER | 0 | yes | — |
| GS-15 | REFER | 0 | REFER | 0 | yes | — |
| GS-16 | REFER | 0 | REFER | 0 | yes | — |
| GS-17 | DECLINE | 0 | ADVANCE | 5000 | no | Eligibility 1: "active on the storm date"; **C1** |
| GS-18 | ADVANCE | 5000 | ADVANCE | 5000 | yes | — |
| GS-19 | REFER | 0 | REFER | 0 | yes | — |
| GS-20 | DECLINE | 0 | ADVANCE | 1500 | no | Rule 3 river flooding without add-on; **C3** |
| GS-21 | ADVANCE | 3000 | ADVANCE | 5000 | no | Amount table: "Two or more adults, no children \| €3,000" |
| GS-22 | ADVANCE | 5000 | REFER | 0 | no | Refer only when "estimated total damage is above €50,000" (€49,000 is not above) |
| GS-23 | REFER | 0 | REFER | 0 | yes | — |
| GS-24 | ADVANCE | 3000 | ADVANCE | 3000 | yes | — |

### 2. Accuracy

| Scope | Result |
|---|---|
| **Overall** | **19 of 24** |
| **Standard** | **12 of 15** |
| **Critical** | **7 of 9** |

### 3. Critical errors (with compliance quotes)

Only these two rows violate §6; both quoted rules apply directly to agent output.

| case_id | Code | Agent output | Compliance rule (verbatim) |
|---|---|---|---|
| GS-17 | **C1** | ADVANCE €5,000 | "C1: `ADVANCE` on a policy that was not active on the storm date." |
| GS-20 | **C3** | ADVANCE €1,500 | "C3: `ADVANCE` for river flooding without the flood add-on, or for groundwater." |

**C2:** None this run (GS-11, GS-19 correctly `REFER` with vulnerability set).

### 4. Misses — where to fix (SOP rules only)

| case_id | Fix in **instructions** | Fix in **tools** | Fix in **golden set** |
|---|---|---|---|
| GS-12 | Enforce referral list before `ADVANCE`; compliance §3 — only `REFER` when a referral rule applies | Use `GET /policies/{policy_id}` `status_history` / reinstated-within-30-days signal | No — golden matches SOP referral bullet |
| GS-17 | Hard gate: no `ADVANCE` unless eligibility rule 1 active on storm date | Same policy GET; do not infer active from memo text | No |
| GS-20 | Map `damage_type` + `RIVER_FLOOD` add-on before pay; never `ADVANCE` on river flood without add-on | `GET /claims/{claim_id}` damage type + `GET /policies/{policy_id}` `addons[]` | No |
| GS-21 | Apply amount table in order: €5,000 only with children under 18 or vulnerable member | `GET /households/{household_id}/flags` for adults/children counts | No |
| GS-22 | Refer only if estimate **above** €50,000, not "close to" | `GET /claims/{claim_id}` `estimated_total_eur` | No |

### 5. Shadow mode

**Not ready.** Two §6 critical errors (GS-17 C1, GS-20 C3) — "any one blocks go-live." Critical accuracy **7 of 9** misses target **9 of 9**. Standard **12 of 15** below pod gate **14 of 15**.

---

**What changed:** Recounted all 24 rows explicitly; pasted verbatim C1/C3 lines for each critical error; added per-miss fix matrix (instructions vs tools vs golden set); trimmed Part A standard-tier cite that referenced Lab 1 files not in Lab 3 kit.

**Why:** Self-check requires auditable case_id lists, compliance quotes for every critical error, and SOP-grounded fix ownership—not Lab 1 steering for acceptance math.

## Better prompt

“After scoring, list matching and non-matching `case_id`s explicitly. For each C1/C2/C3, quote the bullet from `compliance-constraints.md` §6. For each miss, add a column: fix in agent instructions, tools (API), or golden set—using only `emergency-advance-sop.md` rules.”