*UROP Week 9 · 2026-11-23 → 2026-11-27*

# Week 1 — Linkage attacks: privacy and utility of three data releases

**Type:** coding exercise (Python) · **Paper:** Fung et al. 2010, see [notes/papers](../notes/papers/README.md) (Table II, §§2.1–2.2, §4)

## 0. The task
*[AI-assisted]*

A fictional hospital holds 12 patient records (name, age, postcode, diagnosis) and wants to publish
data that researchers can use to count flu cases. The exercise compares three released versions of
the table. All of them remove names and keep the diagnosis:

| Release | Age | Location |
|---|---|---|
| A | exact | exact postcode (e.g. N1) |
| B | 10-year band (e.g. 20–29) | exact postcode |
| C | 10-year band | district only (e.g. N\*) |

Two roles use the releases:
- **Attacker:** knows each person's name, age and postcode, and that the person is in the hospital
  data. Tries to find the person's row and diagnosis in one release (privacy risk).
- **Analyst:** sees only a release and answers three counting questions, Q1–Q3 (utility).

The notebook had four functions to complete. My assigned part was TODO 2 (`candidate_rows`) and
TODO 3 (`diagnosis_options`). I chose to do all four so I could understand the whole exercise.

Files: [notebook.ipynb](notebook.ipynb) · [data/](data/) · [results/attack_results.csv](results/attack_results.csv) ·
[results/utility_results.csv](results/utility_results.csv)

### Who wrote what

| Part | Author |
|---|---|
| Exercise text, scenario, starter code, the three CSV files in `data/`, discussion questions | Mentor (fictional data) |
| Code for all four TODOs (`age_bounds`, `candidate_rows`, `diagnosis_options`, `query_bounds`) | Me |
| Cells titled **CHI ANH's NOTES**, answers written into the exercise prompts, the data flow diagram | Me |
| The CSV text pasted into the first code cell, so the notebook runs without uploading files | Me (same content as `data/`) |
| Parts of this README marked *[AI-assisted]* | Me, with AI help |

My data flow diagram (answer to "Draw a short collection → storage → transformation → release diagram"):

![Data flow diagram: collection, storage, transformation, release](img/data-flow.png)

## 1. Before I start ✍️

> Disclaimer of my decisions: There are 3 people in charge of this exercise and the tasks are divided equally by my mentor, but I will try to do all 3 since it requires all the work to fully understand and to conclude the final step, and also furthermore help me to understand the task of others and the big picture.

Initial understanding and concern before doing my task and asking LLM for explanation:

- Patients_fictional: patients info including their diagnosis
- Public_info_fictional: patients info w/o diagnosis
- ~~Queries: questions attacker uses to get info~~ → used by the analyst, not the attacker *[AI-assisted correction note]*
- Attacker's knowledge: membership of a person, their name, age and postcode.

## 2. First pass: understood / stuck ✍️

**I got stuck on:**
1. The scenario says an attacker knows the patient's exact name and age and they belong to the data. But in the query section the questions only ask for quantity, so I wonder what is that for and how they can use that info to attack
2. It says here the attacker uses only one person's public information and one released table, so what does it mean by the person public info, because i dont see it displayed as a file csv like the released table or hospital table or anything? It means their name and age as mentioned in 1.
3. It says released tables omit names and identifiers but the public_info_fictional still state names
4. It says here I assume there are different released tables, but here I only have one public_info_fictional file
5. What does it mean by each version is independently shuffled and row positions cannot be used as a linkage key, what is a linkage key?

**After asking AI** *[AI-assisted edit: grammar and points 2, 3 and 6 revised after feedback]*

The main reason I misunderstood things here is that I had only looked at the CSV files provided by my mentor, which made it confusing to identify which one is the released table and what the roles in this exercise are.

1. The queries file is not used by the attacker. It is used by the analyst to measure the utility of each released table: how precisely the counts can still be answered (an exact number or only a range). The attacker uses the public information and one released table, which measures the privacy risk.
2. "One person's public information" is one row of public_info_fictional (name, age, postcode). The attacker targets one person at a time.
3. The released tables and public_info_fictional are held by different parties. The hospital publishes the released tables, which have no names. public_info_fictional is outside knowledge the attacker already has, including names. The attack links the two tables through the columns they share: age and postcode (quasi-identifiers).
4. The released tables are not CSV files. They are created later in the notebook by `make_release()` from the patients table. The three CSV files are: patients_fictional = the hospital's private table, public_info_fictional = the attacker's knowledge, queries = the analyst's questions.
5. A linkage key is one or more columns used to match rows between the public information (the attacker's source) and the released table. Once a row is matched, its diagnosis can be read. If the rows were not shuffled, the row order itself would become a linkage key.
6. The released tables drop names but keep the diagnosis, because researchers need it to count flu cases. Removing names alone is not enough.

## 3. Work and results
*[AI-assisted]*

I answered Q1–Q3 by hand for all three releases before reading the code, then wrote the four
functions and compared. My hand answers matched the notebook output. Details and my notes are in
the notebook.

**Privacy: what the attacker learns about the 12 people**

| Release | Candidate rows per person | Unique linkages | Diagnosis inferred |
|---|---|---|---|
| A | 1 | 12 / 12 | 12 / 12 |
| B | 2 | 0 / 12 | 8 / 12 |
| C | 4 | 0 / 12 | 4 / 12 |

Example from my part (TODO 2–3): in release B and C, Alice can no longer be matched to one row, but
all her candidate rows have Flu, so her diagnosis is still inferred. In release C, Ema's four
candidate rows have three different diagnoses, so hers is not.

**Utility: how precisely the analyst can count** (true count, then the range from the release)

| Release | Q1: aged 20–29 with Flu (true 4) | Q2: under 25 with Flu (true 2) | Q3: postcode N1 with Flu (true 3) |
|---|---|---|---|
| A | 4 | 2 | 3 |
| B | 4 | 0–4 | 3 |
| C | 4 | 0–4 | 0–5 |

## 4. Discussion ✍️
*[AI-assisted] Questions and answers summarised from my answers in the last section of the
[notebook](notebook.ipynb) ("5. Discuss your evidence"), which has the full questions and my original wording.*

**Q1. What can the attacker learn?** Follow Alice through A, B and C, and compare her with Ema.

The attacker can learn a person's exact row when the linkage is unique, or their diagnosis when all candidates share it. So losing a unique match does not hide the diagnosis: Alice loses her unique row in B and C but her diagnosis is still inferred, while Ema in C has candidates with different diagnoses, so hers cannot be inferred.

**Q2. What useful information changes?** Why can a release keep one count exact while another becomes a range?

Each question targets different fields, so blurring a field makes only the questions that use it less certain: Q2 (age under 25) becomes a range from A to B, and Q3 (postcode N1) becomes a range from B to C. Q1 stays exact (4) in all three releases because its 20–29 range matches one age band exactly.

**Q3. What changes with one input?** Alice's age 24 → 25: effect on Q2 and on her candidate counts.

If Alice's age changes from 24 to 25, her exact age changes but her band stays 20–29, so only release A changes: Q2 changes in A and stays the same in B and C. If the attacker does not know she is in the dataset, they cannot conclude her diagnosis even from a unique linkage (see §6).

## 5. My conclusion ✍️
*[AI-assisted edit: grammar; Ema example corrected from "B and C" to "C" after checking attack_results.csv]*

Removing direct identifiers, or even breaking unique linkage, does not guarantee that a diagnosis cannot be
inferred from quasi-identifiers (Alice in B and C). When a person's candidates have different diagnoses, the
person is protected (Ema in C). Generalisation reduces utility but does not guarantee privacy for everyone:
B makes Q2 less exact while still revealing Alice's diagnosis. A release can also hide a change in the data
from both the attacker and the analyst: if Alice's age changes from 24 to 25, she stays in the 20–29 band,
so B and C do not change.

→ Generalising protects some people but makes some counts less useful (the privacy–utility trade-off).

## 6. Still open
<!-- From my answers to the discussion questions in the notebook. -->

- [x] What would change if the attacker did not know the person was in the hospital dataset?
  If the attacker does not know the person is in the hospital records, they cannot conclude the person's
  diagnosis, even with a unique linkage or when every candidate has the same diagnosis: the matching rows
  may belong to someone else. Knowing that a person is in the records is itself sensitive information;
  finding it out is called membership inference. *[AI-assisted edit: grammar]*

## 7. AI use ✍️
*[AI-assisted edit: grammar]*

At the start I asked AI to briefly explain the concepts and what my task was for the week. For the TODO
functions, I wrote the code myself and then asked AI to check it; I did the same for my discussion answers
and conclusion. I also used AI to turn the notebook and data into a structured section for this repo, and to
check grammar and suggest clearer wording in my answers.

## 8. Presentation
Presented at the weekly group meeting on 2026-12-04. I had not made slides for my part, so I shared
my screen and explained my code for TODO 2–3 live.

---
**Terms met this week** (see the [glossary](../notes/glossary.md)): explicit identifier · quasi-identifier · sensitive attribute · record linkage · candidate · unique linkage · utility · privacy–utility trade-off · count bounds · generalisation
