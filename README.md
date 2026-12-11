# data-privacy

Exercises from my UROP Volunteer project on data privacy (VinUni, Fall 2026), and a small tool that grows out of them.

Each week the group gets a privacy exercise from our mentor. I keep my work for each one in its own folder, numbered from 1 here.
The original UROP week and dates are on the first line of each week's README.

## Weeks

| Folder | UROP week | Topic | Status |
|---|---|---|---|
| [week-01-linkage-attacks](week-01-linkage-attacks/) | Week 9 · 2026-11-23 → 27 | Linkage attacks: privacy and utility of three releases of a 12-row table | Done |
| [week-02-k-l-t-checks](week-02-k-l-t-checks/) | Week 10 · 2026-12-07 → 11 | k-anonymity, ℓ-diversity, t-closeness; cleaning raw data | Presented 2026-12-11; write-up in progress |

## The tool (planned)

A pre-release check for tabular data. Input: a table and a generalisation setting
(for example, age in 10-year bands, postcode cut to the district).
Output: k, ℓ and t, how many people can be linked or have their sensitive value inferred,
how precisely counting queries can still be answered, and a chart of the trade-off.

Nothing is built yet. Each exercise adds one module; see [tool/README.md](tool/README.md) for the order.

## Running the exercises

Python 3.10+ and Jupyter. The notebooks only use the standard library.

```
jupyter notebook week-01-linkage-attacks/notebook.ipynb
```

## AI use

*[AI-assisted]* I use Claude (chat and Claude Code) to explain concepts I am stuck on, review my code, and help set up
this repo's structure. Parts written with AI help are marked *[AI-assisted]*. The code for the exercise TODOs,
the answers, and the sections marked ✍️ are my own. Each week's README has a short *AI use* section
saying what AI did that week and what I checked or rejected.

## Credits

- Exercises, starter code and the fictional datasets: our UROP mentor. Shared here with permission.
- All data in this repo is fictional. No real patient or genomic data.
- Papers are linked, not uploaded.

## License

Code: [MIT](LICENSE). Notes and write-ups: © Tran Chi Anh, all rights reserved unless stated otherwise.
