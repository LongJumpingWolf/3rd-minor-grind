# Third Year Grind: 3rd MBBS Frequency Map

Sister site to [2nd-Prof-Grind](https://github.com/LongJumpingWolf/2nd-Prof-Grind), same layout and behaviour, new indigo theme.

**Subjects:** Forensic Medicine & Toxicology, Community Medicine (PSM), ENT, Ophthalmology, Paediatrics, General Medicine, OBG, General Surgery.

**Chapters:** textbook order. Park (PSM), K.S. Narayan Reddy 33rd ed. (FMT), Dhingra 7th ed. (ENT), Thieme's Textbook of Ophthalmology, Ghai 8th ed. (Paediatrics), Archit Boloor 4th ed. (Medicine), Bailey & Love 28th ed. (Surgery and Orthopaedics), DC Dutta (Gynaecology). Obstetrics uses standard headings. Filing is automated. Within a chapter, topics follow the textbook sequence (approximate for scanned books and obstetrics) and questions are listed most asked first.

**Sources (Source filter):**
- **In-house**: LTMMC Sion papers (tag `LTMMC-26`, March 2026).
- **MUHS**: university questions (S = Summer, W = Winter, two-digit year). PSM, ENT and Ophthalmology go back to 1999 via Unique's Companion (to W-19) plus papers. Part 2 subjects have short and long answer questions transcribed from scanned papers, S-15 to W-24; coverage is incomplete and S-24 comes from a student's retyped compilation.
- **Topic list**: sittings with no paper available (some older years, 2020, 2021, W-25 and others) were added from a deduplicated topic list compiled by @rankawatpramod. These are matched by topic, not printed wording, and some tags may be wrong.

Questions are grouped by chapter and topic, with how many sittings each has appeared in, a recent-surge flag, a recency slider, bullet mode, checkboxes with saved progress, and export.

## Data
`data.json` is a static frequency map built from OCR'd papers. MCQs (PSM, ENT, Ophthalmology) come from the Unique book; the correct option is read from the book's bold key, so a wrong key in the book is carried over. Other subjects have short and long answer questions only. OCR and topic classification are automated, so spot-check a question against the original paper when it matters.

Questions that have moved chapter carry a `key` field, the tick id they had before, so saved progress follows them. Data shape: `meta` (`minYear`, `maxYear`, `subjects`), `chapters[]` with `num`, `label`, `title`, `paper` (the subject key), and `topics[]` holding `mcq`, `saq`, `laq` arrays of items (`q`, `codes`, `years`, `occurrences`, `recent_occurrences`, `trending`).

## Run
No build step. Serve the folder with any static server, for example `python3 -m http.server`, or deploy to Vercel as is.
