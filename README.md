# Third Year Grind: 3rd MBBS Part 1 Frequency Map

Sister site to [2nd-Prof-Grind](https://github.com/LongJumpingWolf/2nd-Prof-Grind), same layout and behaviour, new indigo theme.

**Subjects:** Forensic Medicine & Toxicology, Community Medicine (PSM), ENT, Ophthalmology, Paediatrics, General Medicine, OBG, General Surgery.

**Sources (Source filter):**
- **In-house**: LTMMC Sion papers (tag `LTMMC-26`, March 2026).
- **MUHS**: university papers (S = Summer, W = Winter, two-digit year), full papers 2019 to 2023.

Questions are grouped by chapter and topic, with how many sittings each has appeared in, a recent-surge flag, a recency slider, bullet mode, checkboxes with saved progress, and export.

## Data
`data.json` is a static frequency map built from OCR'd papers. Only short and long answer questions are included so far (the MCQ button is hidden until MCQs are added). OCR and topic classification are automated, so spot-check a question against the original paper when it matters.

Data shape: `meta` (`minYear`, `maxYear`, `subjects`), `chapters[]` with `num`, `label`, `title`, `paper` (the subject key), and `topics[]` holding `mcq`, `saq`, `laq` arrays of items (`q`, `codes`, `years`, `occurrences`, `recent_occurrences`, `trending`).

## Run
No build step. Serve the folder with any static server, for example `python3 -m http.server`, or deploy to Vercel as is.
