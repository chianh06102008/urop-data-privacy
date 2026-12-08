# Glossary

Terms I have defined in my own words, A–Z. A term is added only once I have written its definition.

| Term | In plain words | Example | First seen |
|---|---|---|---|
| Candidate | a potential row match for a patient’s record (attacker’s side) | Alice has 2 candidates in release B (Alice, Cora) | [Week 1](../week-01-linkage-attacks/) |
| Count bounds | the count for exact rows (lower bound) and possible rows (upper bound) | Q2 in release B: lower 0, upper 4 (true count 2) | [Week 1](../week-01-linkage-attacks/) |
| Explicit identifier | direct identification of a patient (eg: names, IDs,...) | name | [Week 1](../week-01-linkage-attacks/) |
| Generalisation | the process of blurring information in released data | age 24 → 20–29, postcode N1 → N\* | [Week 1](../week-01-linkage-attacks/) |
| Privacy-utility tradeoff | through generalisation, trading utility for more privacy | release C hides Ema's diagnosis, but Q3 becomes 0–5 instead of 3 | [Week 1](../week-01-linkage-attacks/) |
| Quasi-identifier | implicit identification of a patient, can be combined to record linkage | age + postcode | [Week 1](../week-01-linkage-attacks/) |
| Record linkage | the process of matching information by quasi-identifiers for identification (recording candidates) | matching Alice's age and postcode from the public information to rows in a release | [Week 1](../week-01-linkage-attacks/) |
| Sensitive attribute | sensitive medical information (target of the attacker) | diagnosis | [Week 1](../week-01-linkage-attacks/) |
| Unique linkage | when the candidate is only 1, a linkage identify exactly the row of a patient | every person in release A has 1 candidate | [Week 1](../week-01-linkage-attacks/) |
| Utility | the measurement of the usefulness of the released data for researchers and analysts. | Q1 stays exact (4) in all three releases | [Week 1](../week-01-linkage-attacks/) |
