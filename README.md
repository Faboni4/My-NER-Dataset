# My-NER-Dataset

## Project Overview
A custom Named Entity Recognition (NER) dataset annotated using **Label Studio**. This project demonstrates end-to-end data annotation workflow design, entity schema definition, and quality control for NLP model training.

* **Annotation Tool:** Label Studio
* **Export Format:** JSON-MIN (Character-level spans)
* **Dataset Size:** [X] sentences / documents

---

## Annotation Preview
![Label Studio Annotation Preview](examples/preview.png)

---

## Entity Schema

| Entity Label | Description | Example |
| :--- | :--- | :--- |
| **`LABEL_1`** | Brief description of what this tag covers | *"Example text"* |
| **`LABEL_2`** | Brief description of what this tag covers | *"Example text"* |
| **`LABEL_3`** | Brief description of what this tag covers | *"Example text"* |

---

## Key Annotation Guidelines
Full labeling rules can be found in [`docs/annotation_guide.md`](docs/annotation_guide.md). Key consistency decisions include:
* **Rule 1:** e.g., Excluded titles (like "Dr." or "Mr.") from `PERSON` spans.
* **Rule 2:** e.g., Included currency symbols inside `MONEY` spans.
* **Rule 3:** e.g., Tagged full official organization names rather than abbreviations when both appear together.

---

## Repository Structure
* `data/annotations.json` — Clean `JSON-MIN` export containing text and character-level entity spans.
* `docs/annotation_guide.md` — Detailed annotation rules and edge-case resolutions.
* `examples/preview.png` — Visual sample of annotated text inside Label Studio.
