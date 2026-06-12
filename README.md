# Employee Data Cleaning Project

A structured data cleaning workflow applied to a messy synthetic employee dataset using Python and Pandas.

## Overview

This project demonstrates a repeatable 5-step data cleaning process:

1. **Peek** — Inspect the raw file before loading to catch encoding and structural issues
2. **Load** — Import with appropriate arguments based on findings from Step 1
3. **Inspect** — Diagnose type mismatches, missing values, and inconsistencies
4. **Clean** — Fix dates, numeric types, categorical values, and missing data
5. **Review & Export** — Audit the cleaned dataset and export for use

## Dataset

The file `Messy_Employees_dataset.csv` contains synthetic employee records with intentionally introduced problems:

| Issue                     | Examples                                                    |
| ------------------------- | ----------------------------------------------------------- |
| Encoding traps            | Accented characters (María, José, François, Søren, Günther) |
| Delimiter inconsistency   | Comma-separated rows with one semicolon-separated row       |
| Inconsistent date formats | Slashes, dashes, dots, and invalid dates like `not-a-date`  |
| Mixed data types          | `unknown` in a numeric salary column                        |
| Missing values            | Blank name field, blank salary field                        |
| Inconsistent categoricals | `Sales`, `sales`, `sales`, `marketing`, `Marketing`         |
| Outliers                  | Salary of 999999                                            |
| Impossible dates          | February 30th                                               |

## Technologies

- Python 3.x
- Pandas
- Jupyter Notebook (VSCode extension)

## Key Lessons

### Why Peek Before Loading

Pandas silently guesses encoding, delimiters, and data types. A quick visual inspection of the raw file reveals problems that would otherwise corrupt your data without any warning.

### Silent Type Casting

When a numeric column contains even one text value (like `unknown`), Pandas converts the entire column to `object` type. This breaks calculations and hides the problem until you explicitly check.

### The 5-Step Workflow

This process works on any messy dataset, not just this one. The steps are universal — only the specific fixes change.

## Getting Started

1. Clone or download this repository
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # or venv/bin/activate.fish for fish shell
   ```

### Install Depedencies

`pip install pandas jupyter`

run cells sequentially
