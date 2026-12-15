# urop-data-privacy

Exercises from my UROP Volunteer project on data privacy (VinUni, Fall 2026).

Each week the group gets a privacy exercise from our mentor. I keep my work for each exercise in its own folder, numbered from 1 here.
The UROP week and dates are on the first line of each exercise's README.

## Exercises

| Folder | UROP week | Topic | Status |
|---|---|---|---|
| [exercise-01-linkage-attacks](exercise-01-linkage-attacks/) | Week 9 · 2026-11-23 → 27 | Linkage attacks: privacy and utility of three releases of a 12-row table | Done |
| [exercise-02-k-l-t-checks](exercise-02-k-l-t-checks/) | Week 10 · 2026-12-07 → 11 | k-anonymity, ℓ-diversity, t-closeness; cleaning raw data | Done |
| [exercise-03-differential-privacy](exercise-03-differential-privacy/) | Week 11 · 2026-12-14 → 18 | Laplace noise on three counts over linked tables; error vs ε | In progress |

## Running the exercises

Python 3.10+ and Jupyter. The notebooks only use the standard library.

```
jupyter notebook exercise-01-linkage-attacks/notebook.ipynb
```

## AI use

*[AI-assisted]* I use Claude (chat and Claude Code) to explain concepts I am stuck on, review my code, and help set up
this repo's structure. Parts written with AI help are marked *[AI-assisted]*. The code for the exercise TODOs,
the answers, and the sections marked ✍️ are my own. Each exercise's README has a short *AI use* section
saying what AI did that week and what I checked or rejected.

## Credits

- Exercises, starter code and the fictional datasets: our UROP mentor. Shared here with permission.
- All data in this repo is fictional. No real patient or genomic data.
- Papers are linked, not uploaded.

## License

Code: [MIT](LICENSE). Notes and write-ups: © Tran Chi Anh, all rights reserved unless stated otherwise.
