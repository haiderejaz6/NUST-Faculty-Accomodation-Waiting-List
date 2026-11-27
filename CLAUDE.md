# NUST Faculty Housing Registry — standing instructions

This repo is a static GitHub Pages site (`index.html` + `data/*.json`) built
from the Directorate of Accommodation's periodic faculty waiting-list PDFs.
See README.md for how the site computes ranks/velocity/projections.

## Default task: add the new register PDF

Almost every session is the same job. At session start, unless the user asks
for something else, check for a PDF in the repo root that has no matching
`data/<date>.json` yet, and if there is one, do the following without waiting
to be asked step by step:

1. **Find the register date** from page 1 of the PDF ("Upto 13 Oct 2026") or
   the filename. Use `YYYY-MM-DD` for the file name and e.g. `"13 Oct 2026"`
   for the label.
2. **Convert** (pdfplumber is not installed system-wide; use a venv in the
   scratchpad):
   ```
   python3 -m venv <scratchpad>/venv && <scratchpad>/venv/bin/pip install -q pdfplumber
   <scratchpad>/venv/bin/python pdf_to_snapshot.py "<file>.pdf" YYYY-MM-DD --label "D Mon YYYY"
   ```
   This writes `data/YYYY-MM-DD.json`. Role-only designations ("HOD …",
   "Associate Dean …") are resolved from the previous snapshot automatically.
3. **Verify** — the script prints `OK <cat>: Ser 1..N all present` per
   category. Every category must say OK. If any says WARNING (missing or
   duplicate Ser), open that page of the PDF, find why the table row didn't
   parse, fix the extractor (preferred) or the JSON row by hand. Also check
   no row has an unparsed date and the counts vs the previous snapshot are
   plausible (a category halving means something broke).
4. **Register it** — append the new filename to `data/manifest.json`
   (keep chronological order). No `index.html` changes are needed.
5. **Commit and push** to `main` on `origin`. Commit message:
   `Add waiting-list register <D Mon YYYY>`. GitHub Pages serves `main`
   root directly, so the push *is* the publish.
6. Report back: per-category counts, how many left/joined vs the previous
   register, and anything fixed by hand.

## Conventions

- Snapshot row format: `["Name", "Designation", "Dept", "YYYY-MM-DD"]`, rows
  in the PDF's Ser order (queue order). Category keys: `3bed, 25bed, kkll,
  klmn, iqra, 1bed`.
- Keep names and dept codes exactly as the PDF spells them (including
  source typos like `USPCASE`); `index.html` fuzzy-matches across registers.
- Designations are normalised to standard ranks (Assistant Professor,
  Associate Professor, Professor, Tenured Professor, Lecturer, …) so the
  designation filter stays clean.
- New source PDFs stay local (`*.pdf` is git-ignored); only JSON is published.
  (The 3 Aug 2026 PDF predates this rule and is already tracked — leave it.)
- Remote: `origin` = github.com/haiderejaz6/NUST-Faculty-Accomodation-Waiting-List,
  live at https://haiderejaz6.github.io/NUST-Faculty-Accomodation-Waiting-List/
  (Pages rebuilds ~1 min after a push; confirm `data/manifest.json` there
  lists the new file before reporting done).
- Preview locally with `python3 -m http.server 8000` (fetch() fails on file://).
