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

## 3. Work and results

## 4. My conclusion ✍️

## 5. Still open

## 6. AI use ✍️

## 7. Presentation
