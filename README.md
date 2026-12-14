# My-NER-Dataset

## Project Overview
A custom Named Entity Recognition (NER) dataset annotated using **Label Studio**. This project demonstrates end-to-end data annotation workflow design, entity schema definition, and quality control for NLP model training.

* **Annotation Tool:** Label Studio
* **Export Format:** JSON-MIN (Character-level spans)
* **Dataset Size:** 100 annotated sentences

---

## Annotation Preview
![Label Studio Annotation Preview](examples/NER-Screenshot.png)

---

## Entity Schema

| Entity Label | Description | 
| :--- | :--- |
| **`PER`** | Names of people 
| **`ORG`** | companies, institutions, agencies.
| **`LOC`** | countries, cities, rivers, lakes, parks, buildings and landmarks.
| **`DATE`** | specific dates, days, months, years, date ranges.


---

## Key Annotation Guidelines
Full labeling rules can be found in [`docs/annotation_guide.md`](docs/annotation_guide.md). Key consistency decisions include:
* **Rule 1:** e.g., Excluded titles (like "Dr." or "Mr.") from `PERSON` spans.
* **Rule 2:** e.g., Excluded nationality words, vague words like company, recently,... 
* **Rule 3:** e.g., Used the context for a name that could be two types (for example Amazon).

---

## Repository Structure
* `data/annotations.json` — Clean `JSON-MIN` export containing text and character-level entity spans.
* `docs/annotation_guide.md` — Detailed annotation rules and edge-case resolutions.
* `examples/preview.png` — Visual sample of annotated text inside Label Studio.
