# Third Year Grind: 3rd MBBS Frequency Map

Sister site to [2nd-Prof-Grind](https://github.com/LongJumpingWolf/2nd-Prof-Grind), same layout and behaviour, new indigo theme.

**Subjects:** Forensic Medicine & Toxicology, Community Medicine (PSM), ENT, Ophthalmology, Paediatrics, General Medicine, OBG, General Surgery.

**Chapters:** PSM, ENT and Ophthalmology follow the official chapter index of Unique's Companion III MBBS Part-I (4th ed.). FMT uses a keyword-based chapter list. Paediatrics, General Medicine, OBG and General Surgery follow a standard textbook-style layout that was assigned automatically, not taken from a book index.

**Sources (Source filter):**
- **In-house**: LTMMC Sion papers (tag `LTMMC-26`, March 2026).
- **MUHS**: university questions (S = Summer, W = Winter, two-digit year). PSM, ENT and Ophthalmology go back to 1999 via the Unique book (to W-19) plus full papers 2019 to 2023. Short and long answer questions from the W-24 papers (PSM, ENT, FMT) and the S-24 papers (FMT supplementary, Ophthalmology old batch) were added from scans; their MCQs are not included because the papers carry no official key. Paediatrics, General Medicine, OBG and General Surgery have short and long answer questions from S-15 to W-24, transcribed from scans (W-24 covers both the January and May 2025 sittings). Coverage is incomplete: some sessions and papers were not available, and S-24 comes only from a student's retyped compilation.

Questions are grouped by chapter and topic, with how many sittings each has appeared in, a recent-surge flag, a recency slider, bullet mode, checkboxes with saved progress, and export.

## Data
`data.json` is a static frequency map built from OCR'd papers. MCQs (PSM, ENT, Ophthalmology) come from the Unique book; the correct option is read from the book's bold key, so a wrong key in the book is carried over. Other subjects have short and long answer questions only. OCR and topic classification are automated, so spot-check a question against the original paper when it matters.

Data shape: `meta` (`minYear`, `maxYear`, `subjects`), `chapters[]` with `num`, `label`, `title`, `paper` (the subject key), and `topics[]` holding `mcq`, `saq`, `laq` arrays of items (`q`, `codes`, `years`, `occurrences`, `recent_occurrences`, `trending`).

## Run
No build step. Serve the folder with any static server, for example `python3 -m http.server`, or deploy to Vercel as is.
