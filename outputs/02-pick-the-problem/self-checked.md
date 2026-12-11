# Lab 2: Four ideas, one pod — self-checked

**Learner call: build B — Emergency advance triage.**

**ClaimPilot constraints (Lab 1):** integrate with ClaimsCore and hub systems first; compliance and success criteria before payments; human sign-off; encode exclusions; one narrow production use case.

---

## Step 1. Simpler alternative per idea

| Idea | Simpler answer |
|---|---|
| **A. Storm FAQ chatbot** | An updated FAQ or policy finder on the website (existing CMS / plain content), unless Marketing only needs static storm wording—not an agent. |
| **B. Emergency advance triage** | Plain integration code to pull the same fields handlers copy today could shrink steps 1–4; judgment and memo still need an agent (or agent-assisted) workflow with a human signer. |
| **C. Storm fraud score** | A prediction model trained on "five years of labeled claims history" fits better than a general agent. |
| **D. Auto-approve small claims** | A rules engine on policy-active + amount threshold is plain code—unless you also need document judgment, which Lab 1 showed failed on exclusions. |

---

## Step 2. Ten checks per idea

### A. Storm FAQ chatbot (Marketing)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | No | `shadowing-notes.md`: handlers copy facts "between six systems" on an advance; FAQ is web/app only in `candidate-use-cases.md`. |
| Judgment on context or policy | Unsure | No chatbot procedure; shadowing notes river flooding exclusions for advances. |
| Steerability from a written procedure | Unsure | No FAQ SOP in the kit. |
| Verifiable output | Unsure | No answer-quality metric in the files. |
| Definable trigger | Yes | `candidate-use-cases.md`: Answers "is my damage covered?" on "the website and in the app." |
| Inputs and done | Unsure | Question text implied; done state not defined. |
| Measurable business value | Unsure | Not tied to `00-START-HERE.md` 24-hour advance vs 11-day median wait. |
| Volume and frequency | Unsure | `00-START-HERE.md` gives storm claim surge, not FAQ contacts. |
| Error tolerance | Unsure | Not in the files. |
| Compensating controls | Unsure | Not in the files. |
| Durability over the next year | Unsure | Not in the files. |

### B. Emergency advance triage (Head of Claims) — **selected**

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | Yes | `shadowing-notes.md` steps 1–4 across ClaimsCore, policy, storm map, household; "six systems"; `hub-telemetry-daily.csv` `systems_opened_per_advance_case` 5–7. |
| Judgment on context or policy | Yes | `shadowing-notes.md` step 5 uninhabitable; "river flooding (excluded unless the add-on was bought)" and vulnerable households. |
| Steerability from a written procedure | Yes | `shadowing-notes.md` steps 1–7 for one emergency advance case. |
| Verifiable output | Yes | `candidate-use-cases.md`: "draft an advance decision memo for a handler to sign." |
| Definable trigger | Yes | `candidate-use-cases.md`: "every storm claim that says the home is uninhabitable." |
| Inputs and done | Yes | `candidate-use-cases.md`: gather "policy, storm footprint, household flags and evidence," then draft memo; shadowing step 7 sends to team lead who "must sign every payment." |
| Measurable business value | Yes | `00-START-HERE.md`: emergency advance "within 24 hours" vs "median wait … 11 days"; `hub-telemetry-daily.csv` `median_days_to_emergency_advance` 1.0 on 2026-10-26 to 13.9 on 2026-11-06. |
| Volume and frequency | Yes | `hub-telemetry-daily.csv`: sum `claims_flagging_home_uninhabitable` = **2,549** over 21 days (Step 3). |
| Error tolerance | No | `shadowing-notes.md`: "Nobody measures how many advances were paid to the wrong household"; river-flood exclusion is a known hard case. |
| Compensating controls | Yes | `shadowing-notes.md`: team lead "must sign every payment." |
| Durability over the next year | Yes | `00-START-HERE.md`: board asks whether Kestrel can pay the right families within 24 hours "without paying the wrong ones." |

### C. Storm fraud score (SIU)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | No | `candidate-use-cases.md`: score from "five years of labeled claims history," not the multi-system advance steps in shadowing. |
| Judgment on context or policy | Unsure | Scoring method not proceduralized in the kit. |
| Steerability from a written procedure | Unsure | No SIU SOP in the files. |
| Verifiable output | Yes | `candidate-use-cases.md`: "Score every storm claim from 0 to 100." |
| Definable trigger | Yes | `candidate-use-cases.md`: "every storm claim." |
| Inputs and done | Unsure | History is input; investigator action after score not defined. |
| Measurable business value | Unsure | `shadowing-notes.md`: Finance thinks wrong pays are "low"; no fraud $ impact in files. |
| Volume and frequency | Yes | `candidate-use-cases.md`: "every storm claim"; `00-START-HERE.md`: "38,400 storm claims" in ten days of Ilse. |
| Error tolerance | Unsure | Not in the files. |
| Compensating controls | Unsure | Not in the files. |
| Durability over the next year | Unsure | Not in the files. |

### D. Auto-approve small claims (COO)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | No | `candidate-use-cases.md`: auto-approve when "policy is active" and under €10,000. |
| Judgment on context or policy | No | `shadowing-notes.md`: river flood add-on and uninhabitable judgment are not in idea D; only active policy + amount. |
| Steerability from a written procedure | Yes | `candidate-use-cases.md`: rule stated in one sentence. |
| Verifiable output | Yes | Automatic approval is a binary outcome per claim. |
| Definable trigger | Yes | `candidate-use-cases.md`: "every storm claim under €10,000" with active policy. |
| Inputs and done | Yes | Inputs: claim amount and policy status per `candidate-use-cases.md`; done: automatic approval. |
| Measurable business value | Unsure | COO speed motive not quantified in telemetry. |
| Volume and frequency | Unsure | Under-€10k slice not in `hub-telemetry-daily.csv`. |
| Error tolerance | No | `shadowing-notes.md` + Lab 1 constraint: paying wrong households and excluded coverages is unacceptable; idea D has no exclusion checks. |
| Compensating controls | No | Idea D has no sign-off; `shadowing-notes.md` requires team lead signature on payments. |
| Durability over the next year | Unsure | Not in the files. |

---

## Step 3. Uninhabitable volume (recalculated)

Column `claims_flagging_home_uninhabitable`, dates 2026-10-26 → 2026-11-15 (21 rows):

| Date | Count |
|---|---|
| 2026-10-26 | 7 |
| 2026-10-27 | 6 |
| 2026-10-28 | 615 |
| 2026-10-29 | 511 |
| 2026-10-30 | 359 |
| 2026-10-31 | 264 |
| 2026-11-01 | 198 |
| 2026-11-02 | 153 |
| 2026-11-03 | 111 |
| 2026-11-04 | 89 |
| 2026-11-05 | 66 |
| 2026-11-06 | 47 |
| 2026-11-07 | 9 |
| 2026-11-08 | 9 |
| 2026-11-09 | 9 |
| 2026-11-10 | 20 |
| 2026-11-11 | 11 |
| 2026-11-12 | 20 |
| 2026-11-13 | 17 |
| 2026-11-14 | 15 |
| 2026-11-15 | 13 |

**Sum: 2,549** (unchanged from first pass).

---

## Step 4. Recommendation — **B. Emergency advance triage**

| | One sentence |
|---|---|
| **Trigger** | Every storm claim that says the home is uninhabitable (`candidate-use-cases.md`). |
| **Inputs** | Policy, storm footprint, household flags, and evidence (`candidate-use-cases.md`); shadowing steps 1–5 add ClaimsCore narrative, photos, vulnerability, and add-on checks. |
| **Done** | Draft advance decision memo ready for handler review and team lead signature before payment (`candidate-use-cases.md`; shadowing step 7). |

---

## Step 5. Notes to the other three requesters

**To Marketing (A):** A public FAQ could help policyholders, but the kit does not show it shortening the advance path where handlers already juggle six systems and a long sign-off queue (`shadowing-notes.md`: 212 unsigned requests). Let us revisit after B is live and we have data on coverage questions that still drive calls.

**To SIU (C):** Your score is a clear, verifiable output on every storm claim (`candidate-use-cases.md`), and storm volume is real (`00-START-HERE.md`). It does not, by itself, assemble the memo or reduce `median_days_to_emergency_advance` in the telemetry—so it stays second in line. Revisit once triage memos exist and scores can sit beside human sign-off as an extra control.

**To the COO (D):** Faster closure on sub-€10k claims is understandable, but the described rule skips the exclusion and sign-off patterns handlers rely on (`shadowing-notes.md`). Revisit when compliance sets a measured false-pay ceiling and auto-approval stays behind the same team-lead signature B uses.

---

## Second place: does **C** beat **B**?

**Case for C:** Trigger and output are crisp—score 0–100 on every storm claim with five years of labels (`candidate-use-cases.md`)—at Ilse-scale volume (`00-START-HERE.md`: 38,400 claims in ten days). SIU gets a durable analytic layer without asking handlers to chat.

**Why B still wins:** The board question and telemetry center on emergency advances within 24 hours (`00-START-HERE.md`; `median_days_to_emergency_advance` climbing past 11 days). Shadowing shows the binding work is gathering facts across systems, judging uninhabitable/exclusions, and clearing the lead sign-off queue—not ranking fraud risk first. Building C before B would repeat ClaimPilot’s pattern of adding a fraud score while the core payment path stays disconnected (`Lab 1` self-checked). C is a strong **next** bet, not the one pod build now.

**What changed:** Listed every daily uninhabitable count before the sum; tightened a few evidence lines to file-only quotes; softened the three “no” notes; added explicit second-place comparison for C vs B; locked learner choice on B.

**Why:** Self-check requires auditable CSV math and non-dismissive stakeholder notes; C is the best alternative but does not answer the advance bottleneck the board named.

## Better prompt

“After scoring, recalculate `claims_flagging_home_uninhabitable` with a dated table and sum. For every Yes, cite a verbatim phrase or CSV field. Argue the runner-up idea against your pick in five sentences. Draft each ‘no’ note as if the requester sits on the steering group.”