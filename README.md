<div align="center">

# Text-to-SQL with LoRA

**Fine-tuning a 1.5B language model to turn English questions into SQL, on a free Colab T4**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/akashsaladi/text-to-sql-lora/blob/main/notebooks/text_to_sql_autosave.ipynb)
[![PyTorch](https://img.shields.io/badge/PyTorch-LoRA-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Base model](https://img.shields.io/badge/Base%20model-Qwen2.5--Coder--1.5B-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct)

[Overview](#overview) •
[Results](#key-results) •
[How it works](#how-it-works) •
[Quick start](#quick-start) •
[Project structure](#project-structure) •
[Team](#team)

<img src="results/results.png" width="90%" alt="Training loss, and correct results by query type before and after training">

</div>

---

## Table of contents

- [Overview](#overview)
- [Key results](#key-results)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Output files](#output-files)
- [Troubleshooting](#troubleshooting)
- [Team](#team)
- [Acknowledgements](#acknowledgements)
- [License](#license)

---

## Overview

You need SQL to ask a database anything. This project trains a small open model to write the SQL from a plain English question, then checks the answers by running them.

- **Training:** Qwen2.5-Coder-1.5B-Instruct with LoRA on 9,996 examples, 24 minutes on a Tesla T4
- **Testing:** the same 500 held-out questions before and after training
- **Scoring:** each query runs on a real SQLite database and its result is compared with the expected result

> **Bottom line:** correct results went from 62.0% to 77.0%. The test databases are small and synthetic, so expect lower accuracy on large real ones.

---

## Key results

| Metric (500 test questions) | Before | After | Change |
|---|---:|---:|---:|
| **Correct result** | 62.0% (310) | **77.0% (385)** | +15.0 points |
| Query runs without an error | 91.8% (459) | **97.8% (489)** | +6.0 points |

After training, 86 questions became correct and 11 became wrong.

**Correct results by query type**

| Query type | Questions | Before | After |
|---|---:|---:|---:|
| Basic SQL | 286 | 78.3% | **87.1%** |
| Aggregation | 103 | 40.8% | **65.0%** |
| Single join | 58 | 48.3% | **74.1%** |
| Window functions | 18 | 5.6% | **27.8%** |
| Subqueries | 18 | 50.0% | **55.6%** |
| Multiple joins | 13 | 38.5% | **69.2%** |
| Set operations | 4 | 25.0% | **50.0%** |

The last four rows have few questions, so treat them as rough.

**One example from the test set**

> Find the number of unique artists per concert.

```sql
-- before: one total for all concerts
SELECT COUNT(DISTINCT Artist) FROM ArtistConcert
-- after: a count for each concert
SELECT ConcertID, COUNT(DISTINCT Artist) FROM ArtistConcert GROUP BY ConcertID
```

**Limits**

- The databases have a few small tables with a few rows, so a wrong query can sometimes return the right result by chance.
- Scoring expects the same columns in the same order. Part of the gain comes from learning which columns this dataset includes, such as returning the count next to the name.
- Some reference answers in the dataset are wrong. One asks for packages whose destination is both Texas and China.
- This is one training run with one random seed.

---

## How it works

```mermaid
flowchart LR
    A["Question + database"] --> B["Qwen2.5-Coder-1.5B<br/>+ LoRA adapter"]
    B --> C["SQL query"]
    C --> D["Run in SQLite"]
    D --> E["Compare with<br/>expected result"]
```

1. **Data:** keep read-only queries that run in SQLite and return something. Remove training questions that also appear in the test set.
2. **Baseline:** test the original model on 500 questions.
3. **Training:** freeze the original weights and train LoRA matrices (rank 16) for one pass over the data. The loss covers only the SQL answer.
4. **Final test:** run the same 500 questions again and compare.

---

## Quick start

### Prerequisites

- A Google account for [Colab](https://colab.research.google.com/). The free T4 GPU is enough.
- About 1 GB of free space in Google Drive, used to save progress

### Run it

1. Open the [notebook in Colab](https://colab.research.google.com/github/akashsaladi/text-to-sql-lora/blob/main/notebooks/text_to_sql_autosave.ipynb).
2. Choose **Runtime > Change runtime type > T4 GPU**.
3. Choose **Runtime > Run all** and allow access to Google Drive.

The dataset and base model download on their own. If Colab disconnects, choose **Run all** again and training continues from the last save.

To get the code on your computer (same commands on Windows, macOS and Linux):

```bash
git clone https://github.com/akashsaladi/text-to-sql-lora.git
cd text-to-sql-lora
```

---

## Usage

| Notebook | What it is for |
|---|---|
| [`text_to_sql.ipynb`](notebooks/text_to_sql.ipynb) | The version that produced the results above |
| [`text_to_sql_autosave.ipynb`](notebooks/text_to_sql_autosave.ipynb) | Same model and settings, but saves to Google Drive and resumes. It reads the training data in a different order, so scores may differ a little. |

**Your own question:** edit `my_database` and `my_question` in section 8 of the notebook.

**Settings:** the second code cell holds them all. For a smaller and faster model:

```python
MODEL = "Qwen/Qwen2.5-Coder-0.5B-Instruct"
```

---

## Project structure

```
text-to-sql-lora/
├── README.md
├── notebooks/
│   ├── text_to_sql.ipynb            ← original run
│   └── text_to_sql_autosave.ipynb   ← saves progress and resumes
└── results/
    ├── results.json                 ← all scores
    ├── results.png                  ← loss and accuracy charts
    └── predictions.json             ← every answer, before and after
```

---

## Output files

| File | What it contains |
|---|---|
| [`results/results.json`](results/results.json) | Scores, training time and accuracy by query type |
| [`results/predictions.json`](results/predictions.json) | The question, expected SQL and model SQL for all 500 tests |
| [`text2sql_output.zip`](https://github.com/akashsaladi/text-to-sql-lora/releases/latest) | The trained LoRA adapter with the same results (71 MB, in Releases) |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `No GPU` error in the first cell | Choose **Runtime > Change runtime type > T4 GPU**, then run again |
| Colab says the GPU limit is reached | Wait for it to reset, then choose **Run all** again |
| Out of memory | Lower `BATCH` to 4 and raise `ACCUM` to 4 |

---

## Team

| Name | GitHub |
|---|---|
| **Harsha Siva Akash Saladi** | [@akashsaladi](https://github.com/akashsaladi) |

---

## Acknowledgements

- [Qwen2.5-Coder](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct), the base model (Apache 2.0)
- [gretelai/synthetic_text_to_sql](https://huggingface.co/datasets/gretelai/synthetic_text_to_sql), the dataset (Apache 2.0). `predictions.json` contains questions and answers from it.
- [LoRA](https://arxiv.org/abs/2106.09685) by Hu et al., and the Hugging Face Transformers and PEFT libraries

---

## License

No license chosen yet for the code in this repo. Please ask before reusing it.
