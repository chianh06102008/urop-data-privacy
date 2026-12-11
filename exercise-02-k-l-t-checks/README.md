*UROP Week 10 · 2026-12-07 → 2026-12-11*

# Exercise 2 — k-anonymity, ℓ-diversity and t-closeness checks

**Type:** coding exercise (Python) · **Paper:** Li, Li & Venkatasubramanian 2007, see [notes/papers](../notes/papers/README.md) (§§2–4, Equal Distance in §5.2)

## 0. The task
*[AI-assisted]*

A fictional screening dataset of 60 patients (age, postcode, screening result) is published in four versions.
The screening result (Detected / Not detected / Inconclusive) is the sensitive attribute.

| Release | Age | Location |
|---|---|---|
| A | exact | exact postcode (e.g. N1) |
| B | 10-year band | exact postcode |
| C | 10-year band | district only (e.g. N\*) |
| D | under 25 / 25 and over | district only |

Rows with the same published age bounds and area form a group (equivalence class). Each release is checked
with three measures, using the thresholds set for this exercise:

- **k**: size of the smallest group (k ≥ 2)
- **ℓ**: smallest number of different results in a group (distinct ℓ ≥ 2)
- **t**: largest distance between a group's mix of results and the whole table's mix (t ≤ 0.30)

Utility is measured with the same three counting queries as exercise 1 (Q1–Q3, counting Detected results).
The 60-row table was cleaned from a raw intake of 76 rows from three fictional clinics: exact duplicates
removed, then the latest valid encounter per patient kept.

The notebook had three functions to complete: TODO 1 `min_group_size` (Teammate A), TODO 2
`min_distinct_results` (my part) and TODO 3 `distance` (Teammate B). My part also included finding a group
with at least two patients that still reveals one result. As in exercise 1, I did all three TODOs.

How it continues from [exercise 1](../exercise-01-linkage-attacks/): same releases A–C plus a new release D,
same queries Q1–Q3, 60 patients instead of 12, and a raw table that needs cleaning first.

Files: [notebook.ipynb](notebook.ipynb) · [data/](data/)

### Who wrote what

| Part | Author |
|---|---|
| Exercise text, starter code (releases, grouping, `query_bounds`, comparison cell, demo check), the two CSV files in `data/`, meeting questions | Mentor (fictional data) |
| Code for all three TODOs, comments on the starter code | Me |
| Loop that lists groups with at least 2 patients and one result; the worked example and trade-off cells | Me |
| Parts of this README marked *[AI-assisted]* | Me, with AI help |

## 1. Before I start ✍️

Disclaimer of my decisions: There are 3 people in charge of this exercise and the tasks are divided equally by my mentor, but I will try to do all 3 since it requires all the work to fully understand and to conclude the final step, and also furthermore help me to understand the task of others and the big picture.

Step one: Understanding the scenario:

Week 10: Privacy checks for a fictional screening dataset
(Privacy models for data release)

My concern before asking LLM for explanation:
Reading the instructions from the docs:

1. I wonder what does PROMPT-style screening data means
2. how the raw intake differ from the analysis table, is it the same as released table?

The after part from “Exact duplicates are removed…share a full name” I have not understood the context so I’m going to read the notebook and take a look at the data first

## 2. First pass: understood / stuck ✍️

Looking at the data:
There are 7 other fields in the raw intake, the 8th field is screening_result, i reckon this is the sensitive attribute. In contrast to week 9, the sensitive attribute is now divided into 3 classes Not detected, Detected and Inconclusive -> I wonder how is Not Detected different from Inconclusive

As described in the first cell of the notebook, there are four releases, looking at the way these released versions generalise, I think they are the same as A, B, C tables in week 9, the only new one is table D, and the fact that the CSVs have more fields now and the data is scaled from 12 to 60 patients, but still stay fictional

After recognizing the sentence “ the companion CSVs let you inspect the 76 raw intake rows and the cleaned table independently.”, I have inspect the two csvs and read the docs again and now I have partly know the answer for my question 2:
The raw intake is the raw data of the hospital, and the analysis table is the table used to make different released versions, by cleaning the raw intake, so it is indeed different from the released table.

The way of cleaning data:

1. Exact duplicates/ exactly same rows were removed.
2. Invalid rows are removed
3. Use patients ID to identify repeats, then the latest valid date encounter per patient is retained, I think this means if it satisfies criteria 2 then choose the latest visit date to retain; if the latest date has two conflicting rows, the patient is excluded

-> I can infer that patient ID is the explicit identifier. The reason why I was confused is because I did not look clearly at the data at first, the code also does not include functions to clean from raw intake to analysis data, so maybe I could try writing the function to transform raw intake -> analysis

After asking LLM for explanation:
I have corrected my wordings and exclude wrong assumptions, and know PROMPT is not defined in the materials, so I will ask my mentor

## 3. Work and results

### What each check means (after the TODOs)

K: the minimum length of each group, grouped by same age bound and area (quasi-identifiers)
If K is one, which means there is a group with only one row -> there exists unique linkage -> attacker can infer sensitive attribute, assuming they know the patient’s age, postcode and membership (I cannot verify this assumption by since I did not find where it is stated in the notebook or the docs)
Therefore, the threshold proposed is K >= 2

L: the minimum distinct results within each group
even if there is no unique linkage, sensitive attribute can still be inferred (from week 1), therefore L is a second threshold to check the privacy of each released table. If L is one, there is one group which have the same result -> result can be inferred.
Therefore, the threshold proposed is L >= 2

T: the maximum distance between the result distribution of a group and the result distribution of the whole table, over all groups
even if a group has at least two distinct results (L >= 2), the proportions in that group can be very different from the whole table -> the attacker can infer the patient’s sensitive attribute more confidently just by knowing which group the patient is in. This works both ways: a group with much more Detected than the whole table, or with no Detected at all, both tell the attacker something.
The whole table’s distribution is the same in every release (generalisation only blurs age and area, not the results), so it is treated as what everyone already knows, and T measures how much more the attacker learns from the group.
The distance is the total variation distance: for each result, take the absolute difference between the group’s proportion and the whole table’s proportion, add them and divide by 2. It is 0 when the group looks like the whole table and 1 when it is completely different. Results with zero count in the group are still counted.
Therefore, the threshold proposed is T <= 0.30

-> in week 1, we check each case to see if the attacker side can infer patient’s diagnosis, in week 2, we combine them to turn into thresholds that can measure the privacy of each released table

## 4. My conclusion ✍️

this week linked directly to the previous week, where each personal case we looked at (Alice, Ema in week 1) turned into measurable thresholds for testing each released versions. k-anonymity looks for unique linkage (k >= 2), and l-diversity looks for diversity in each group, assuring that the sensitive attribute cannot be inferred with certainty (l >= 2). a new concept is introduced: t-closeness: a mixture of results is not enough, the attacker can still find which result is likely if the group proportions are not close to the overall proportion. these 3 concepts are the basic before getting to data privacy related research work.

## 5. Still open

- [ ] the thresholds were provided for k,l,t in this exercise by my mentor, but they can vary for different purposes in different circumstances
- [ ] I suggest to myself to write the code to clean the csv files provided by identifying repeated patients ID and conflicting latest-date to understand more about the preprocessing data part, which was not demonstrated specifically in this exercise

## 6. AI use ✍️

In the beginning I asked AI to briefly tell me the concept and what my task is for the week, and how it links to week 1. Then, for coding TO-DO functions in the notebook, I write the code myself and then ask AI to verify it, and the same goes on with my notes and concluding. AI pointed out some limitations of my implementation and that two of my comments were not accurate, which I fixed myself. I also used AI to turn this exercise from a notebook and data into a structured section for the repo, to write parts of the explanations in this README and to make my slides from my notebook, and also to check for grammar mistakes or summarize way of illustrating in my answers and takeaways.

## 7. Presentation
Presented at the weekly group meeting on 2026-12-11. My slides: two catch-up slides for exercise 1 (linking and
inferring, attack results) and one slide for this exercise (groups with at least 2 patients that still reveal one
result, compared with a smaller group that has two results).
