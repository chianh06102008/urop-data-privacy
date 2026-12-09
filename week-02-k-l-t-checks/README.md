*UROP Week 10 · started 2026-12-07*

# Week 2 — k-anonymity, ℓ-diversity and t-closeness checks

**Type:** coding exercise (Python) · **Paper:** Li, Li & Venkatasubramanian 2007, see [notes/papers](../notes/papers/README.md) (§§2–4, Equal Distance in §5.2)

## 0. The task
<!-- What the exercise asks, which part is mine. Thresholds in the exercise: k ≥ 2, ℓ ≥ 2, t ≤ 0.30. -->

How it continues from [week 1](../week-01-linkage-attacks/): same releases A–C plus a new release D,
same queries Q1–Q3, 60 patients instead of 12, and a raw table that needs cleaning first.

### Who wrote what
<!-- Fill in once the work is done. -->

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

As described in the first cell of the notebook, there are four releases, looking at the way these released versions generalise, I think they are the same as A, B, C tables in week 9, the only new one is table D, and the fact that the raw intake has more fields now and the data is scaled from 12 to 60 patients, but still stay fictional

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

## 4. My conclusion ✍️

## 5. Still open

## 6. AI use ✍️

## 7. Presentation
