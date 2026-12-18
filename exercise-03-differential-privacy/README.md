*UROP Week 11 · 2026-12-14 → 2026-12-18*

# Exercise 3 — Differential privacy in practice

**Type:** coding exercise (Python, blank notebook) · **Reading:** Near & Abuah, *Programming Differential Privacy*, Ch. 3 ("The Laplace Mechanism" to "The Unit of Privacy") and Ch. 5 ("Calculating Sensitivity" to "Counting Queries")

## 0. The task
*[AI-assisted]*

A fictional screening dataset is split into four linked tables. Instead of generalising the data (exercises 1–2),
this exercise releases noisy counts: each count gets Laplace noise with scale = sensitivity / ε.

| File | One row per | Joins on |
|---|---|---|
| `patients.csv` | patient (`patient_id`, age, `home_district`; names can repeat) | — |
| `facilities.csv` | site (`facility_id`, `facility_district`) | — |
| `encounters.csv` | visit (`encounter_id`) | `patient_id`, `facility_id` |
| `screening_results.csv` | screen (`result_id`); a visit can have zero or several | `encounter_id` |

Two copies of the data: a development sample of 12,000 fictional patients for testing, and the full set of
1 million patients for the final results. The sample is part of the full set.

**Three counts.** A patient counts once per query if any of their screening results is "Detected" (all dates and
screen codes; a later result does not cancel a detection; blanks mean unknown).

- **Q1** all qualifying patients
- **Q2** qualifying patients under 25 (missing ages excluded only here)
- **Q3** qualifying patients whose `home_district` is D050, a small district

**Experiment.** Justify the sensitivity of each count (adding or removing one patient with all their visits and
results; facilities fixed). For each ε in 0.1, 0.5, 1, 5, simulate 100 releases of each count with one Laplace draw
each, record the seed, keep negative values. Report mean absolute error (MAE) and mean relative error
(100 × MAE / exact count).

**Parts.** Mine: explain ε, noise and neighbouring datasets using a patient with repeat visits, and compare with
exercise 2. Teammate B: table keys, joins, exact counts, one repeat visit, and the number of facilities that saw at
least one patient from another district. Teammate A: check counts with Teammate B, add the noise, run the trials,
plot the errors.

**To hand in.** One runnable notebook or script started from a blank file, a 12-row results table
(query, exact count, ε, both errors), at least one plot, and 5–6 slides in the shared deck.

**Meeting questions.** What does differential privacy protect beyond exercise 2's checks? How would counting
screens instead of patients change sensitivity? Would you use the same ε for Q1 and Q3? What is the privacy cost
of repeated releases?

How it continues from [exercise 2](../exercise-02-k-l-t-checks/): the same three Detected counts in spirit, but
now on linked tables with repeat visits, and protected by noise instead of by grouping.

### Who wrote what
<!-- Fill in once the work is done. -->

## 1. Before I start ✍️

## 2. First pass: understood / stuck ✍️

Initial understanding:
Apparently differential privacy is a stronger method to protect privacy than traditional anonymization, which are the properties provided in exercise 2 (t-closeness, k-anonymity, l-diversity). I have not understood why this new concept is stronger and fully acknowledge the limit of traditional anonymization. I reckon it relates to the open question from exercise 2 that slightly changing an info still makes both analyst and attacker unrecognized? After reading chapter 3: Differential privacy of the book "Programming Differential Privacy", I guess this method is basically adding random noise to protect privacy but to maintain the utility it has to satisfy the epsilon criteria. I think I quite grasp the concept of "neighbours", which are datasets that are slightly different from each other for an individual record or more, which is the result of the process of manipulating data (creating noise)

After asking LLM for explanation:
I now understand the limit of traditional anonymization, that is the method was assuming what the attacker knows and which quasi-identifiers they would use to create linkage attack and we measure the privacy of the released table by simulation, while usually the attacker can get more information from somewhere else. *[AI-assisted]* Example: they know Alice is not "Inconclusive", so a group with ℓ = 2 now reveals her result.
I have to correct here that epsilon is not chosen to maintain utility but it is in fact the limit of privacy loss we are willing to give (the trade-off mentioned in exercise 2).

## 3. Work and results

### My notes on the concepts

Anonymization problem: sensitive attribute inference

k-anonymity, l-diversity, t-closeness → traditional anonymization.
- measures: privacy of released tables
- protects: sensitive attribute of target.
- limit:
  - assumes attacker's knowledge.
  - assumes which quasi-identifiers can be used.

Differential privacy: a different problem: membership inference.

Neighbouring datasets: datasets that differ by adding or removing one patient and all their visits and results.
If we only remove one row, it can still reveal membership (a person can have repeated visits)

Comparing to exercise 2:
Exercise 2 measures privacy from released tables, this exercise "decides" the level of privacy by picking ε as a trade-off (privacy-utility trade-off).

DP wants to make sure a membership does not substantially change the output.

Epsilon (ε): the privacy parameter, the smaller ε is, the higher the level of privacy.
ε measures the effect of changing the data to the proportion of the output.

Sensitivity: the maximum variation between two neighbours on an output function (Δf).

Noise: added to published output through Laplace mechanism.

The size of noise = sensitivity / ε

## 4. My conclusion ✍️

## 5. Still open

## 6. AI use ✍️

## 7. Presentation
