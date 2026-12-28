<div align="center">

# Text-to-SQL with LoRA

**A small language model, fine-tuned on a free GPU, that turns English questions into SQL**

[![Follow @akashsaladi](https://img.shields.io/badge/Follow-@akashsaladi-181717?style=for-the-badge&logo=github)](https://github.com/akashsaladi)
[![Star this repo](https://img.shields.io/badge/Star-this%20repo-e3b341?style=for-the-badge&logo=github)](https://github.com/akashsaladi/text-to-sql-lora)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/akashsaladi/text-to-sql-lora/blob/main/notebooks/text_to_sql_autosave.ipynb)
[![Download the model](https://img.shields.io/badge/Trained%20model-v1.0-2a78d6)](https://github.com/akashsaladi/text-to-sql-lora/releases/tag/v1.0)
[![Base model](https://img.shields.io/badge/Base-Qwen2.5--Coder--1.5B-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct)

[Results](#results) •
[How it works](#how-it-works) •
[Quick start](#quick-start) •
[Limitations](#limitations)

<img src="results/results.png" width="90%" alt="Training loss, and correct results by query type before and after training">

</div>

## Overview

You need SQL to ask a database anything. This project trains Qwen2.5-Coder-1.5B to write the SQL from a plain English question. It then runs every query on a real SQLite database to check whether the answer is right.

> **Bottom line:** correct answers went from **62% to 77%** after 24 minutes of training on a free Colab T4. The test databases are small and synthetic, so expect lower accuracy on large real ones.

## Results

| 500 held-out questions | Before | After |
|---|---:|---:|
| **Correct result** | 62.0% | **77.0%** |
| Query runs without an error | 91.8% | **97.8%** |

Training fixed 86 questions and broke 11. Both tests used the same questions.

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

### Example

> Find the number of unique artists per concert.

```sql
-- before: one total for all concerts
SELECT COUNT(DISTINCT Artist) FROM ArtistConcert

-- after: a count for each concert
SELECT ConcertID, COUNT(DISTINCT Artist) FROM ArtistConcert GROUP BY ConcertID
```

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
3. **Training:** one pass over 9,996 examples. The loss covers only the SQL answer.
4. **Final test:** run the same 500 questions again.

**Why these choices**

- **LoRA:** it trains about 1% of the weights, so it fits on a free T4 and the result is a 74 MB file.
- **Running the queries:** two different queries can both be right, so comparing text would mark good answers as wrong.
- **A 1.5B model:** small enough to train in one free session, and already able to write basic SQL.

## Quick start

**You need:** a Google account and about 1 GB of free space in Google Drive.

1. Open the [notebook in Colab](https://colab.research.google.com/github/akashsaladi/text-to-sql-lora/blob/main/notebooks/text_to_sql_autosave.ipynb).
2. Choose **Runtime > Change runtime type > T4 GPU**.
3. Choose **Runtime > Run all** and allow access to Google Drive.

The data and base model download on their own. The scores and charts appear at the end. If Colab disconnects, choose **Run all** again and it continues from the last save.

## Usage

| To do this | Change this in the notebook |
|---|---|
| Ask your own question | `my_database` and `my_question` in section 8 |
| Train a smaller, faster model | `MODEL = "Qwen/Qwen2.5-Coder-0.5B-Instruct"` |
| Train on more or less data | `N_TRAIN` |
| Fix an out-of-memory error | `BATCH = 4` and `ACCUM = 4` |

## Project structure

```
text-to-sql-lora/
├── notebooks/
│   ├── text_to_sql.ipynb            produced the results above
│   └── text_to_sql_autosave.ipynb   same settings, saves to Drive and resumes
└── results/
    ├── results.json                 all scores
    ├── results.png                  loss and accuracy charts
    └── predictions.json             every answer, before and after
```

The trained adapter is in [Releases](https://github.com/akashsaladi/text-to-sql-lora/releases/tag/v1.0). The autosave notebook reads the training data in a different order, so its scores may differ a little.

## Limitations

- The databases have a few small tables with a few rows, so a wrong query can sometimes return the right result by chance.
- Scoring expects the same columns in the same order. Part of the gain comes from learning which columns this dataset includes, such as returning the count next to the name.
- Some reference answers in the dataset are wrong. One asks for packages whose destination is both Texas and China.
- This is one training run with one random seed.
- Check any generated query before running it on a database you care about.

## Author

**Harsha Siva Akash Saladi** ([@akashsaladi](https://github.com/akashsaladi))

## Acknowledgements

- [Qwen2.5-Coder-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct), the base model (Apache 2.0)
- [gretelai/synthetic_text_to_sql](https://huggingface.co/datasets/gretelai/synthetic_text_to_sql), the dataset (Apache 2.0). `predictions.json` contains questions and answers from it.
- [LoRA](https://arxiv.org/abs/2106.09685) by Hu et al., with Hugging Face Transformers and PEFT

## License

The code is under the [MIT License](LICENSE). The base model and dataset keep their own Apache 2.0 licenses.
