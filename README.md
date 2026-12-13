# Data and Decision Making

[![CI](https://github.com/Erinda27/Data-and-Decision-making-/actions/workflows/ci.yml/badge.svg)](https://github.com/Erinda27/Data-and-Decision-making-/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Applied analytics notebooks covering HR workforce attrition and social media NLP — written in Python on Google Colab.

**Author:** Erinda Simakaj · **GitHub:** [@Erinda27](https://github.com/Erinda27)

---

## Notebooks

| Notebook | Topic | What it covers |
|---|---|---|
| [`Unit_5_HR_CSV.ipynb`](Unit_5_HR_CSV.ipynb) | HR workforce attrition | Derives active/terminated status from termination dates, then segments turnover rates by gender, race and department. Surfaces department-level attrition patterns through comparative bar charts and reports overall headcount loss — the same analysis a people analytics team runs before a workforce planning cycle. |
| [`unit_7_consolidate.ipynb`](unit_7_consolidate.ipynb) | Social media NLP (Bitcoin marketing) | Consolidates multi-source Excel exports of social media posts, runs data quality checks, then applies a full NLP preprocessing pipeline: URL and mention removal, stop-word filtering, tokenisation, stemming and lemmatisation. Outputs term-frequency distributions and a word cloud to surface the dominant messaging themes across the dataset. |

---

## Key findings

**Unit 5 — HR attrition:**
- Derives active/terminated headcount from raw hire and termination dates rather than relying on a pre-labelled column — the same pre-processing step a people analytics team applies before a workforce planning cycle.
- Attrition rate varies significantly by department and demographic group. Bar charts make the highest-risk departments immediately visible to a non-technical manager without additional tooling.
- The analysis is intentionally descriptive — it surfaces patterns for investigation, not causal claims. A regression or survival model would be the natural next step.

**Unit 7 — Social media NLP:**
- Consolidates posts from multiple Excel exports into a single DataFrame, handling schema mismatches and missing values before any text processing begins.
- Full preprocessing pipeline: URL and @mention stripping, stop-word removal, tokenisation, Porter stemming, lemmatisation. Each stage is a separate function so any step can be swapped out.
- Term-frequency output and word cloud reveal which messaging themes dominate the Bitcoin marketing dataset (price, investment, trading) and which appear only in certain sub-sources.

---

## How to run

**On Colab (no local setup):** open a notebook on GitHub and click the **Open in Colab** badge. Upload the data file when prompted:

- Unit 5: the HR employee CSV
- Unit 7: the Excel exports of social media posts

Cells run top to bottom; outputs appear inline.

**Locally:**
```bash
pip install -r requirements.txt
```
Then swap the `google.colab` upload cell for a standard `pd.read_csv(...)` or `pd.read_excel(...)` call pointing at the local file.

---

## Data

Datasets are not included in this repository. Both notebooks use a `google.colab` file-upload widget so data is provided at runtime and never committed.

- **Unit 5:** a structured HR employee CSV with hire dates, termination dates, department, gender and race columns. Any similarly structured workforce export will work.
- **Unit 7:** one or more Excel files containing social media post exports (text, date, source columns). Column names are normalised inside the notebook.

No personal data or proprietary data is committed to this repository.

---

## Licence

MIT. See [`LICENSE`](LICENSE).

The datasets are uploaded at runtime and are not committed to this repository. Each dataset is governed by its own licence — verify before redistributing.
