# Glossary

Terms I have defined in my own words, A–Z. A term is added only once I have written its definition.

| Term | In plain words | Example | First seen |
|---|---|---|---|
| Candidate | a potential row match for a patient’s record (attacker’s side) | Alice has 2 candidates in release B | [Exercise 1](../exercise-01-linkage-attacks/) |
| Count bounds | the count for exact rows (lower bound) and possible rows (upper bound) | Q2 in release B: lower 0, upper 4 (true count 2) | [Exercise 1](../exercise-01-linkage-attacks/) |
| Explicit identifier | direct identification of a patient (eg: names, IDs,...) | name | [Exercise 1](../exercise-01-linkage-attacks/) |
| Generalisation | the process of blurring information in released data | age 24 → 20–29, postcode N1 → N\* | [Exercise 1](../exercise-01-linkage-attacks/) |
| Privacy-utility tradeoff | through generalisation, trading utility for more privacy | release C hides Ema's diagnosis, but Q3 becomes 0–5 instead of 3 | [Exercise 1](../exercise-01-linkage-attacks/) |
| Quasi-identifier | implicit identification of a patient, can be combined to record linkage | age + postcode | [Exercise 1](../exercise-01-linkage-attacks/) |
| Record linkage | the process of matching information by quasi-identifiers for identification (recording candidates) | matching Alice's age and postcode from the public information to rows in a release | [Exercise 1](../exercise-01-linkage-attacks/) |
| Sensitive attribute | sensitive medical information (target of the attacker) | diagnosis | [Exercise 1](../exercise-01-linkage-attacks/) |
| Unique linkage | when the candidate is only 1, a linkage identify exactly the row of a patient | every person in release A has 1 candidate | [Exercise 1](../exercise-01-linkage-attacks/) |
| Utility | the measurement of the usefulness of the released data for researchers and analysts. | Q1 stays exact (4) in all three releases | [Exercise 1](../exercise-01-linkage-attacks/) |
