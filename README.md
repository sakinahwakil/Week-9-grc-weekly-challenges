# Smart Reminders Launch: GRC Review

Dec 6, 2026 · Sakinah Wakil

**Recommendation: go with conditions.** Smart Reminders can launch on 15 January 2027 once five conditions are met; three more follow within 90 days.

## 1. Data review

PredictAI only needs what helps it score a no-show; anything needed only to send the text stays with Northwind and TextFlow.

| Data element | Decision | Reason |
| --- | --- | --- |
| Patient name | Remove | Not needed to predict a no-show; Northwind adds it back before the reminder is sent. |
| Date of birth | Remove | A birthday doesn't help predict a no-show and directly identifies the patient. |
| Mobile number | Remove | Not needed for scoring; only TextFlow needs it to send the reminder. |
| Appointment date and time | Keep | Needed to score each appointment and time the reminder. |
| Clinic | Keep | Location helps show attendance patterns across clinics. |
| Appointment type | Keep | Some appointment types have lower turnout, which helps the prediction. |
| Free-text clinician notes | Remove | Not needed, and may contain highly sensitive details no one has checked. |

**Missing data that would help the prediction**

- The patient's appointment history, including past no-shows
- Whether the patient responds to texts and calls from the clinic

**Matching scores back to patients:** Northwind replaces names with a patient ID number that only Northwind can link back to the person, so PredictAI never sees names or birthdays.

## 2. Top five risks

Three risks are rated High; each has a launch condition in section 3.

| # | Risk | Rating |
| --- | --- | --- |
| 1 | Patient health information for 1.2 million patients could be shared unlawfully, bringing HIPAA penalties, lawsuits and reputational damage, because Northwind would send it to PredictAI with no BAA in place. | High |
| 2 | A patient's private health information could be exposed to a partner or family member, putting their safety at risk in abusive situations, because the reminder text names the reason for the visit ("test results") on a phone others may see. | High |
| 3 | Patient data could be reused to train PredictAI's models and exposed in any breach for up to two years, putting Northwind in breach of its clinic contracts and HIPAA, because PredictAI's standard terms keep customer data for 24 months "to improve our models." | High |
| 4 | Patient health information could be viewed or leaked by PredictAI support staff in the US and India, leading to a HIPAA breach, because Northwind has no BAA or tested controls limiting who at PredictAI can access the data. | Medium |
| 5 | Data for 1.2 million patients could be breached without detection because PredictAI's controls have only been checked on one day (SOC 2 Type I, March 2026) and never tested over time (no Type II). | Medium |

## 3. Launch conditions

Five conditions must be met before launch; three can follow within 90 days.

**Must be true before 15 January 2027**

1. **BAA signed:** Northwind and PredictAI both sign a Business Associate Agreement.
2. **Data minimized:** PredictAI receives only patient ID numbers and the approved fields from section 1, so neither the model nor PredictAI's support staff ever see names, phone numbers or clinician notes.
3. **Retention terms agreed:** PredictAI deletes data within a set short period after scoring (e.g. 30 days) and contractually agrees not to use it for model training.
4. **Text wording approved:** reminders mention only the clinic, date and time, never the appointment type or "test results".
5. **Vendor security review completed:** PredictAI provides evidence of encryption, access controls and MFA.

**Can follow within 90 days**

1. **SOC 2 Type II:** PredictAI provides a written date for its Type II report, or evidence the audit has started.
2. **Fairness check:** Northwind reviews the scores to confirm the model doesn't unfairly flag certain groups (e.g. by age or clinic location).
3. **Patient opt-out:** patients can opt out of reminder texts.

## 4. Five questions for PredictAI

Each question asks for evidence, not a promise.

| # | Question | Evidence expected |
| --- | --- | --- |
| 1 | Provide your standard Business Associate Agreement for our legal team to review, and confirm the date you can sign it. | Standard BAA document and a confirmed signing date |
| 2 | Provide your data retention policy, an example deletion log or certificate, and the contract terms showing that customer data is excluded from model training. | Retention policy, a sample deletion log or certificate, and contract terms ruling out model training |
| 3 | Provide a list of roles with access to Northwind data, including staff locations, and a sample of recent access logs. | Role-based access list with locations, and a sample of access logs |
| 4 | Provide the engagement letter from your audit firm showing when your SOC 2 Type II observation period started. | Auditor engagement letter with the observation period's start date |
| 5 | Provide the executive summary of your most recent third-party penetration test (within the last 12 months) and the status of any findings. | Pen test executive summary and a list of findings with their fix status |

## 5. Note to the Head of Product

**Decision: go with conditions.** Clinics will benefit from Smart Reminders, but a few changes are needed before launch to protect our patients and Northwind.

**Before 15 January:**

- PredictAI signs a BAA
- Only patient IDs and minimized data are sent
- PredictAI deletes data promptly and doesn't use it to train its models
- Reminder texts don't mention appointment type or "test results"

**Within 90 days:** SOC 2 Type II date confirmed, a fairness check on the scores, and a patient opt-out.

We're also pausing Marketing's "unreliable patients" report, since our clinic contracts don't allow that use.

**Next step:** Legal sends PredictAI our BAA and evidence requests this week.

## Bonus: the "unreliable patients" report

The report would label patients for circumstances outside their control, use their data for a purpose nobody agreed to, and push clinics to treat them worse.

- **Fairness and bias:** The people most likely to miss appointments are often shift workers, carers, or people without reliable transport or phone access. Labelling them "unreliable" punishes their circumstances, not their behaviour, and the model could build that bias in against certain groups.
- **Purpose and contract:** Northwind's clinic contracts only allow patient data to be used "to provide the services." Selling a report that rates patients is a new purpose the clinics never agreed to, so it would break those contracts, risk a HIPAA violation, and damage trust with clinics and patients.
- **Patient trust and harm:** A clinic that sees a patient labelled "unreliable" may treat them differently: worse appointment slots, extra fees, or turning them away. That feels like punishment to patients who need care, and could stop them coming back at all.

**A better way to frame it:** Use the scores to help patients, not label them. Patients who often struggle to attend could be offered support, like flexible appointment times, an extra reminder, or transport information, and the model should be checked for bias before anything is shared with clinics.
