# Lab 2: Four ideas, one pod — first pass

**ClaimPilot constraints applied (from Lab 1):** production needs ClaimsCore/system integration, compliance and success criteria before payment automation, human sign-off on pays, explicit exclusion rules (e.g. river flooding), and a narrow use case—not broad auto-approve or feature sprawl.

---

## Step 1. Simpler alternative per idea

| Idea | Simpler answer |
|---|---|
| **A. Storm FAQ chatbot** | An updated FAQ or policy finder on the website (existing CMS / plain content), unless Marketing only needs static storm wording—not an agent. |
| **B. Emergency advance triage** | Plain integration code to pull the same fields handlers copy today could shrink steps 1–4; judgment and memo still need an agent (or agent-assisted) workflow with a human signer. |
| **C. Storm fraud score** | A prediction model trained on "five years of labeled claims history" fits better than a general agent. |
| **D. Auto-approve small claims** | A rules engine on policy-active + amount threshold is plain code—unless you also need document judgment, which the files say ClaimPilot got wrong on exclusions. |

---

## Step 2. Ten checks per idea

### A. Storm FAQ chatbot (Marketing)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | No | `candidate-use-cases.md`: answers on "the website and in the app"—not the six-system advance path in shadowing. |
| Judgment on context or policy | Unsure | Files do not define how coverage Q&A would handle exclusions (shadowing highlights river flooding). |
| Steerability from a written procedure | Unsure | No FAQ or chatbot SOP in the kit. |
| Verifiable output | Unsure | No success metric for FAQ answers in the files. |
| Definable trigger | Yes | `candidate-use-cases.md`: policyholder asks "is my damage covered?" on web/app. |
| Inputs and done | Unsure | Trigger is clear; inputs/done for coverage answers are not specified. |
| Measurable business value | Unsure | Not linked in files to the 24-hour emergency advance promise in `00-START-HERE.md`. |
| Volume and frequency | Unsure | Storm volume is high (`00-START-HERE.md`: 38,400 storm claims in ten days) but FAQ demand is not counted in telemetry. |
| Error tolerance | Unsure | Wrong coverage guidance is risky; files do not state tolerance. |
| Compensating controls | Unsure | No controls described for chatbot answers. |
| Durability over the next year | Unsure | Not discussed in the files. |

### B. Emergency advance triage (Head of Claims)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | Yes | `shadowing-notes.md`: steps 1–4 copy facts across ClaimsCore, policy, storm map, household—"six systems"; telemetry `systems_opened_per_advance_case` 5–7. |
| Judgment on context or policy | Yes | `shadowing-notes.md`: step 5 uninhabitable judgment; "river flooding (excluded unless the add-on was bought)" and vulnerable households. |
| Steerability from a written procedure | Yes | `shadowing-notes.md` lists steps 1–7 for one emergency advance case. |
| Verifiable output | Yes | `candidate-use-cases.md`: "draft an advance decision memo for a handler to sign"; shadowing step 7 requires team lead signature. |
| Definable trigger | Yes | `candidate-use-cases.md`: "every storm claim that says the home is uninhabitable." |
| Inputs and done | Yes | Inputs: "policy, storm footprint, household flags and evidence"; done: drafted memo ready for handler/lead sign-off. |
| Measurable business value | Yes | `00-START-HERE.md`: 24-hour advance promise vs "median wait … **11 days**"; telemetry `median_days_to_emergency_advance` rises from 1.0 to 13.9 over the period. |
| Volume and frequency | Yes | `hub-telemetry-daily.csv`: **2,549** claims flagging uninhabitable over 21 days (see Step 3). |
| Error tolerance | No | Lab 1 / interviews: paying excluded river flooding would be wrong; shadowing: "Nobody measures how many advances were paid to the wrong household." |
| Compensating controls | Yes | `shadowing-notes.md`: "team lead, **who must sign every payment**." |
| Durability over the next year | Yes | `00-START-HERE.md` board question on paying the right families within 24 hours without paying the wrong ones—core storm operating model. |

### C. Storm fraud score (SIU)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | No | `candidate-use-cases.md`: "Score every storm claim" from history—scoring, not multi-step gather across hub systems. |
| Judgment on context or policy | Unsure | Uses labeled history; how scores drive actions is not in the files. |
| Steerability from a written procedure | Unsure | No SIU procedure in the kit. |
| Verifiable output | Yes | `candidate-use-cases.md`: score 0–100 per claim. |
| Definable trigger | Yes | `candidate-use-cases.md`: every storm claim. |
| Inputs and done | Unsure | "Five years of labeled claims history" is input; done state for investigators not defined. |
| Measurable business value | Unsure | Finance thinks wrong pays are "low" (`shadowing-notes.md`) but fraud ROI is not quantified. |
| Volume and frequency | Yes | All storm claims—high volume in `00-START-HERE.md` storm surge. |
| Error tolerance | Unsure | Not stated for fraud scoring. |
| Compensating controls | Unsure | Not described for how scores gate payments. |
| Durability over the next year | Unsure | Not in the files beyond SIU request. |

### D. Auto-approve small claims (COO)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | No | `candidate-use-cases.md`: single auto-approve if policy active and under €10,000. |
| Judgment on context or policy | No | Shadowing/Lab 1: river flood add-on and uninhabitable judgment are not captured by policy-active + amount alone. |
| Steerability from a written procedure | Yes | Rule is explicit in `candidate-use-cases.md`. |
| Verifiable output | Yes | Approve/deny per claim. |
| Definable trigger | Yes | Storm claim under €10,000 with active policy. |
| Inputs and done | Yes | Inputs: claim amount and policy status; done: automatic approval. |
| Measurable business value | Unsure | Speed for COO; files do not size €10k-and-under volume. |
| Volume and frequency | Unsure | Under-€10k count not in telemetry. |
| Error tolerance | No | Lab 1: wrong `approve` on known-bad cases; excluded flooding "would have paid those." |
| Compensating controls | No | No human sign-off in idea D; shadowing requires team lead signature on every payment. |
| Durability over the next year | Unsure | Not discussed beyond COO request. |

---

## Step 3. Uninhabitable volume (21 days)

Sum of `claims_flagging_home_uninhabitable` in `hub-telemetry-daily.csv` (2026-10-26 through 2026-11-15):

**2,549** claims (21 daily values: 7, 6, 615, 511, 359, 264, 198, 153, 111, 89, 66, 47, 9, 9, 9, 20, 11, 20, 17, 15, 13).

---

## Step 4. Recommendation — **B. Emergency advance triage**

| | One sentence |
|---|---|
| **Trigger** | A storm claim is opened or updated with the home flagged uninhabitable (`candidate-use-cases.md`). |
| **Inputs** | Policy (active date, river flood add-on), storm footprint for the postcode, household vulnerability and size, photos/description from ClaimsCore and evidence on file (`candidate-use-cases.md`; shadowing steps 1–5). |
| **Done** | A draft advance decision memo is in ClaimsCore for the handler to review and the team lead to sign before payment (`candidate-use-cases.md`; shadowing step 7). |

---

## Step 5. Notes to the other three requesters

**To Marketing (A):** Storm FAQ does not connect to the hub systems or the 24-hour advance bottleneck the board set (`00-START-HERE.md`; shadowing queue of 212 unsigned requests). Revisit when advance triage is in production and you have measured FAQ volume that handlers still answer by phone.

**To SIU (C):** A fraud score is a strong batch model problem, but it does not fix copying facts across six systems or median days to advance now at 11+ (`hub-telemetry-daily.csv`). Revisit when triage memos flow and you can plug scores in as a compensating control before sign-off.

**To the COO (D):** Auto-approve without add-on and uninhabitable checks repeats ClaimPilot failure modes (wrong pay on excluded river flooding; no mandatory lead signature in your idea). Revisit only if compliance signs explicit caps and every auto-pay stays under human-audited rules with measured false-pay rate.