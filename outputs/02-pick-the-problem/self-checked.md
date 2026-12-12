# Four ideas, one pod

Constraints from Lab 1, applied to every idea. `outputs/01-pilot-autopsy/self-checked.md` ends with "MODEL reasons: 1 · DEPLOYMENT reasons: 38". The one MODEL reason is a wrong approve: "When it said 'approve' on a case I knew was wrong, I didn't know who to tell." The deployment constraints I will not repeat are: ClaimPilot was not in ClaimsCore, the test set dropped incomplete files, river flooding was paid without the add-on, nobody owned it, compliance never wrote what it may never do, "71% of what?" had no agreed bar, and steering approved a fraud score and a chatbot while use was falling. `outputs/01-pilot-autopsy/my-call.md` has the four headings and no sentence under them, so the learner's own call is not in the files.

## Step 1. Would a simpler answer do the job better?

**A. Storm FAQ chatbot.** Plain code would do this job better: "is my damage covered?" is a coverage rule, and the notes already say river flooding is excluded unless the add-on was bought. An existing product is not named in the files.

**B. Emergency advance triage.** A simpler answer would not do this whole job better. Plain code can copy steps 1 to 4 between systems, and it cannot draft the memo, because "Step 5 is judgment." A prediction model does not gather the policy, the storm footprint, the household flags and the evidence. An existing product is not named in the files.

**C. Storm fraud score.** A prediction model would do this job better. The request is already "Score every storm claim from 0 to 100 for fraud risk using five years of labeled claims history."

**D. Auto-approve small claims.** Plain code would do this job better. "Approve every storm claim under €10,000 automatically if the policy is active" is one rule.

## Step 2. Ten checks

### A. Storm FAQ chatbot (Marketing)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | No | candidate-use-cases.md: "Answers "is my damage covered?" questions on the website and in the app." |
| Judgment on context or policy | Unsure | shadowing-notes.md: "Handlers say the hardest cases are river flooding (excluded unless the add-on was bought) and households where someone is vulnerable." That shows the judgment is hard for handlers. The files do not show an agent making that call well. |
| Steerability from a written procedure | Unsure | The written steps in shadowing-notes.md are for one emergency advance case, not for a policyholder question. A chatbot procedure is not in the files. |
| Verifiable output | Unsure | The files do not say who checks an answer before a policyholder sees it. |
| Definable trigger, inputs and done | Unsure | The idea names the question and the website and app. It does not name the inputs or what done is. |
| Measurable business value | Unsure | The measured gap in lab-kit/00-START-HERE.md is "Today the median wait for that advance is 11 days." No file gives a count or a target for coverage questions. |
| Volume and frequency | Unsure | hub-telemetry-daily.csv counts storm claims and uninhabitable flags. It does not count "is my damage covered?" questions. |
| Error tolerance | No | adjuster-interviews.md, quoted in self-checked.md: "It didn't know that river flooding is excluded unless you bought the add-on. It would have paid those." A coverage answer is that same rule, said to the policyholder. |
| Compensating controls | No | shadowing-notes.md gives a signer for payments: "who must sign every payment." No file names a person who checks a chatbot answer. |
| Durability over the next year | Unsure | Not in the files. |

### B. Emergency advance triage (Head of Claims)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | Yes | candidate-use-cases.md: "gather the policy, storm footprint, household flags and evidence". shadowing-notes.md: "Steps 1 to 4 are copying the same facts between six systems." hub-telemetry-daily.csv: `2026-10-26,281,7,1.0,120,5` and `2026-10-27,316,6,1.0,130,7`, so `systems_opened_per_advance_case` is 5 and 7 on those days. |
| Judgment on context or policy | Yes | shadowing-notes.md: "Step 5 is judgment. Senior handlers disagree on maybe 1 case in 10." The idea stops at a memo "for a handler to sign." |
| Steerability from a written procedure | Yes | shadowing-notes.md lists seven steps, and "Handlers keep a paper checklist taped to the monitor." |
| Verifiable output | Yes | candidate-use-cases.md: "draft an advance decision memo for a handler to sign." shadowing-notes.md: "who must sign every payment." |
| Definable trigger, inputs and done | Yes | candidate-use-cases.md states all three: "For every storm claim that says the home is uninhabitable, gather the policy, storm footprint, household flags and evidence, then draft an advance decision memo for a handler to sign." |
| Measurable business value | Yes | lab-kit/00-START-HERE.md: the promise is "within 24 hours" and "Today the median wait for that advance is 11 days." hub-telemetry-daily.csv: `2026-10-26,281,7,1.0,120,5` and `2026-11-06,858,47,13.9,133,6`. shadowing-notes.md: "One team lead had 212 unsigned requests on Thursday." |
| Volume and frequency | Yes | Step 3: 2,549 claims flagged the home uninhabitable over these 21 days, with 615 on 2026-10-28. |
| Error tolerance | No | lab-kit/00-START-HERE.md: "without paying the wrong ones". shadowing-notes.md: "Nobody measures how many advances were paid to the wrong household. Finance thinks it is "low"." |
| Compensating controls | Yes | The handler signs the memo, and shadowing-notes.md says the team lead "must sign every payment." |
| Durability over the next year | Unsure | The 24-hour promise is stated as current. The files do not say the volume over the next year. |

### C. Storm fraud score (Special Investigations Unit)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | No | candidate-use-cases.md asks for one score from "five years of labeled claims history", not the six-system advance path. |
| Judgment on context or policy | Unsure | The files do not say a 0 to 100 score applies the river-flood rule or the uninhabitable judgment. |
| Steerability from a written procedure | Unsure | No written fraud procedure is in the files. |
| Verifiable output | Unsure | The idea says the history is labeled. The files do not show a check a handler runs on a score. |
| Definable trigger, inputs and done | Yes | candidate-use-cases.md: "Score every storm claim from 0 to 100 for fraud risk using five years of labeled claims history." |
| Measurable business value | Unsure | No fraud-loss figure is in the files. Finance's "low" is about advances paid to the wrong household, not about fraud. |
| Volume and frequency | Unsure | The CSV counts storm claims. It does not count fraud. |
| Error tolerance | Unsure | The files do not say what a false fraud flag costs. |
| Compensating controls | Unsure | The Special Investigations Unit requested it. The files do not say a person reviews the score before it changes a payment. |
| Durability over the next year | Unsure | Not in the files. |

### D. Auto-approve small claims (COO)

| Check | Answer | Evidence |
|---|---|---|
| Orchestration across steps and systems | No | candidate-use-cases.md uses two facts, amount and "if the policy is active." It does not gather the storm footprint, household flags or evidence. |
| Judgment on context or policy | No | "automatically" skips the judgment in shadowing-notes.md: "Senior handlers disagree on maybe 1 case in 10." |
| Steerability from a written procedure | Yes | The rule is one sentence in candidate-use-cases.md: "Approve every storm claim under €10,000 automatically if the policy is active." |
| Verifiable output | Yes | shadowing-notes.md step 2: "Checks the policy was active on the storm date". The €10,000 line is in the idea, so those two facts can be checked. |
| Definable trigger, inputs and done | Yes | Trigger: a storm claim under €10,000. Input: policy active. Done: approve. All three are in the idea sentence. |
| Measurable business value | Yes | The wait is measured at 11 days against 24 hours, and lab-kit/00-START-HERE.md prices the advance at "€1,500 for one person, €3,000 for two adults, €5,000 for a household with children or a vulnerable member", all under €10,000. |
| Volume and frequency | Unsure | The files do not say how many storm claims are under €10,000. |
| Error tolerance | No | A policy can be active and the claim still be river flooding without the add-on, which "would have paid those." The board line is "without paying the wrong ones." |
| Compensating controls | No | "automatically" removes the team lead who "must sign every payment." The Lab 1 MODEL row is a wrong "approve" with nobody to tell. |
| Durability over the next year | Unsure | Not in the files. |

## Step 3. Uninhabitable claims over 21 days

Column `claims_flagging_home_uninhabitable` in hub-telemetry-daily.csv, one number per day:

- 2026-10-26: 7
- 2026-10-27: 6
- 2026-10-28: 615
- 2026-10-29: 511
- 2026-10-30: 359
- 2026-10-31: 264
- 2026-11-01: 198
- 2026-11-02: 153
- 2026-11-03: 111
- 2026-11-04: 89
- 2026-11-05: 66
- 2026-11-06: 47
- 2026-11-07: 9
- 2026-11-08: 9
- 2026-11-09: 9
- 2026-11-10: 20
- 2026-11-11: 11
- 2026-11-12: 20
- 2026-11-13: 17
- 2026-11-14: 15
- 2026-11-15: 13

7 + 6 + 615 + 511 + 359 + 264 + 198 + 153 + 111 + 89 + 66 + 47 + 9 + 9 + 9 + 20 + 11 + 20 + 17 + 15 + 13 = 2,549.

The total did not change. The largest day is still 615 on 2026-10-28.

## Step 4. Recommendation

Build **B. Emergency advance triage**, for the Head of Claims.

Trigger: The trigger is each storm claim that says the home is uninhabitable.

Inputs: The inputs are the claim in ClaimsCore, including thin evidence, the policy (active on the storm date, and whether the river flood add-on was bought), the postcode on the storm footprint map, and the household size and vulnerability flag.

Done: Done is a draft advance memo a handler checks and a team lead signs, no payment goes out without that signature, and the memo refuses river flooding when the add-on was not bought.

### Second place

The strongest second is **D. Auto-approve small claims**. It is the only other idea tied to a measured wait: "Today the median wait for that advance is 11 days" against "within 24 hours", the advance amounts are €1,500, €3,000 and €5,000, and all three are under €10,000. Plain code could apply "if the policy is active" from the written rule, and "One team lead had 212 unsigned requests on Thursday," so dropping that signature is the fastest-looking way to empty the queue.

D does not beat B. Auto-approve never gathers the storm footprint, the household flags or the photos, senior handlers "disagree on maybe 1 case in 10" on whether the home is uninhabitable, and an active policy is not the river-flood add-on. The team lead "must sign every payment," and the board question is "without paying the wrong ones." B writes the memo and leaves that signature in place.

## Step 5. Why not the other three

**To Marketing, on the storm FAQ chatbot.** Policyholders do ask "is my damage covered?", and that question sits on the river-flood add-on, which handlers call one of the hardest cases. This pod can build one thing, and the counted queue is 2,549 uninhabitable claims, while a count of those website questions is not in the files.
We should open this with you when there is a count of the questions, a written answer that includes the add-on rule, and a named person who checks the reply before a policyholder sees it.

**To the Special Investigations Unit, on the storm fraud score.** A score from 0 to 100 on five years of labeled history is a prediction model, and it is a fair SIU tool once the labels and the review are there. The delay written down from the shifts is handlers copying the same facts between six systems, and one team lead holding 212 unsigned advance requests.
We should take this up when handlers are using the advance memo, and when you can show the labeled history, the check a person runs on a score, and that the score does not approve or refuse a payment on its own.

**To the COO, on auto-approve under €10,000.** The wait you are pointing at is real: 11 days against a 24-hour promise, and one team lead had 212 unsigned requests on Thursday. The advance amounts of €1,500, €3,000 and €5,000 are all under €10,000, so a rule at that line would pay those households as soon as the policy is active.
That payment would go out without the photo check handlers still split on about 1 case in 10, without the river-flood add-on, and without the signature the notes require on every payment. We should bring a small-claim rule back when compliance has written what the system may never do, Finance has a counted wrong-payment number instead of "low", and the team lead still signs.

The uninhabitable total stayed 2,549 after the 21 daily counts were listed again, and the chatbot judgment check moved from Yes to Unsure because the files show a hard handler judgment and do not show an agent doing it well.
Auto-approve is the strongest second and it does not beat emergency advance triage, because it would pay without the team lead's signature; the three notes now say what would have to be true to reopen them.

## Better prompt

Keep a Yes only when the quoted line shows that check is true, and answer Unsure when the quote is a related fact. Then make the strongest case for the second-place idea, say whether it beats the pick, and write each no note as the person who asked for it would hear it.
