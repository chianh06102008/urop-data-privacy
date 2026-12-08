# Glossary

Terms I have defined in my own words, A–Z. A term is added only once I have written its definition.

*Week 1 terms: [AI-assisted edit] grammar, plus wording fixes to explicit identifier, sensitive attribute and privacy–utility trade-off after review.*

| Term | In plain words | Example | First seen |
|---|---|---|---|
| Candidate | A row in the released table that could belong to the target person (attacker's side). | Alice has 2 candidates in release B | [Week 1](../week-01-linkage-attacks/) |
| Count bounds | Lower bound: rows that certainly match a query. Upper bound: rows that certainly or possibly match. | Q2 in release B: 0–4 | [Week 1](../week-01-linkage-attacks/) |
| Explicit identifier | A field that identifies a person on its own. | name, ID | [Week 1](../week-01-linkage-attacks/) |
| Generalisation | Making values in the released data less precise. | age 24 → 20–29, N1 → N\* | [Week 1](../week-01-linkage-attacks/) |
| Privacy–utility trade-off | More generalisation usually lowers the risk but also makes the data less useful. |  | [Week 1](../week-01-linkage-attacks/) |
| Quasi-identifier | A field that does not identify a person on its own, but can when combined with others and matched with outside data. | age + postcode | [Week 1](../week-01-linkage-attacks/) |
| Record linkage | Matching rows across two tables using the fields they share (quasi-identifiers). | public info ↔ released table | [Week 1](../week-01-linkage-attacks/) |
| Sensitive attribute | The information about a person that should not be revealed; the attacker's target. | diagnosis | [Week 1](../week-01-linkage-attacks/) |
| Unique linkage | Only one candidate is left, so the attacker finds the person's exact row. | every person in release A | [Week 1](../week-01-linkage-attacks/) |
| Utility | How useful the released data is for researchers and analysts. | exact count vs a range | [Week 1](../week-01-linkage-attacks/) |
