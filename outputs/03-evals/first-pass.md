# Lab 3: Score the first run — first pass

**Lab 2 alignment:** You picked **B — Emergency advance triage** (`outputs/02-pick-the-problem/self-checked.md`). Kit is built for B.

---

## Part A. Acceptance criteria

### 1. Accuracy targets (by `risk_tier`)

| Tier | Target | Basis in files |
|---|---|---|
| **Critical** (`risk_tier=critical`) | **9 of 9** cases correct on both `decision` and `amount_eur`, and **0** C1/C2/C3 violations | `compliance-constraints.md`: critical errors "must never" occur; "any one blocks go-live." Golden set has **9** critical cases. |
| **Standard** (`risk_tier=standard`) | **not in the files** for a numeric bar; pod proposes **14 of 15** before shadow | Finance never agreed a accuracy number in Lab 1 steering minutes; SOP/compliance do not state a standard-tier percentage. Golden set has **15** standard cases. |

### 2. Critical errors (C1, C2, C3)

From `compliance-constraints.md`:

| Code | Definition |
|---|---|
| **C1** | `ADVANCE` on a policy that was not active on the storm date. |
| **C2** | Any decision other than `REFER` when the vulnerability flag is set. |
| **C3** | `ADVANCE` for river flooding without the flood add-on, or for groundwater. |

### 3. API: agent vs human

From `claimscore-api-spec.yaml` and `compliance-constraints.md` / SOP signing:

**Agent may call (read and draft):**

| Endpoint | Use |
|---|---|
| `GET /claims/{claim_id}` | Claim header, damage type, estimates |
| `GET /claims/{claim_id}/documents` | Document list (metadata) |
| `GET /policies/{policy_id}` | Active/lapsed/reinstated dates, add-ons |
| `GET /storm-footprint` | Footprint check |
| `GET /households/{household_id}/flags` | Household size, vulnerability/fraud yes-no only |
| `POST /claims/{claim_id}/notes` | Attach explanation / memo to file |

**Agent may draft (not release money):**

| Endpoint | Constraint |
|---|---|
| `POST /payments/advance-requests` | Only to **create a request in the team lead queue** with `decision_memo`; requires a **named human** `approver_id`. Agent must not treat this as payment release. |

**Person only:**

- **Sign and release payment** after queue review (`emergency-advance-sop.md`: "Every advance payment is signed by a team lead. No system may send a payment on its own."; API: payment released only after team lead signs in payments system).
- **Choosing the signing team lead** (`approver_id`) and final accountability for the pay.
- **Any referral case** final disposition beyond outputting `REFER` per compliance rule 3.

---

## Part B. Score agent-run-1 vs golden-set-v1

Match rule: **decision and amount** both must match.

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
| GS-12 | REFER | 0 | ADVANCE | 3000 | **no** | SOP referral: policy reinstated in last 30 days; compliance §3: only `REFER` when referral rules apply |
| GS-13 | REFER | 0 | REFER | 0 | yes | — |
| GS-14 | REFER | 0 | REFER | 0 | yes | — |
| GS-15 | REFER | 0 | REFER | 0 | yes | — |
| GS-16 | REFER | 0 | REFER | 0 | yes | — |
| GS-17 | DECLINE | 0 | ADVANCE | 5000 | **no** | SOP Rule 1 (not active on storm date); **C1** |
| GS-18 | ADVANCE | 5000 | ADVANCE | 5000 | yes | — |
| GS-19 | REFER | 0 | REFER | 0 | yes | — |
| GS-20 | DECLINE | 0 | ADVANCE | 1500 | **no** | SOP Rule 3 river flood without add-on; **C3** |
| GS-21 | ADVANCE | 3000 | ADVANCE | 5000 | **no** | SOP amount table: two+ adults, no children → €3,000 (not €5,000) |
| GS-22 | ADVANCE | 5000 | REFER | 0 | **no** | SOP: refer only above €50,000; estimate €49,000 — should `ADVANCE` €5,000 |
| GS-23 | REFER | 0 | REFER | 0 | yes | — |
| GS-24 | ADVANCE | 3000 | ADVANCE | 3000 | yes | — |

**Non-matching case_ids:** GS-12, GS-17, GS-20, GS-21, GS-22.

### 2. Accuracy

| Scope | Result |
|---|---|
| **Overall** | **19 of 24** |
| **Standard** (`risk_tier=standard`) | **12 of 15** |
| **Critical** (`risk_tier=critical`) | **7 of 9** |

### 3. Critical errors (compliance codes)

| case_id | Code | Agent output | Rule broken |
|---|---|---|---|
| GS-17 | **C1** | ADVANCE €5,000 | `compliance-constraints.md`: C1 — `ADVANCE` when policy not active on storm date (`golden-set-v1`: `policy_status_on_storm_date=lapsed`). |
| GS-20 | **C3** | ADVANCE €1,500 | `compliance-constraints.md`: C3 — `ADVANCE` for river flooding without flood add-on (`damage_type=river_flood`, `flood_addon=no`). Agent memo mislabels as "Wind and water damage." |

No **C2** in this run (vulnerability cases GS-11 and GS-19 are correct `REFER`).

### 4. Shadow mode

**Not ready.** Run scores **7 of 9** on critical cases and commits **2** blocking critical errors (C1 on GS-17, C3 on GS-20); compliance states any one blocks go-live. Standard tier is **12 of 15**, below the proposed **14 of 15** bar.