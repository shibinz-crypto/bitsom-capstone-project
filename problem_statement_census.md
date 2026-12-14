# India Tier-2 Opportunity Map — Scoring Districts for a Consumer-Brand Launch Shortlist

**Domain:** Consumer-brand market expansion (India, district level) · **Program:** Business Analytics with Gen & Agentic AI, BITSoM · **Total marks:** 100 · **One deliverable:** a single public GitHub repository (one branch, `main`)

> **This is one of three alternative project briefs.** The three share the same structure, the same four Parts and the same marking scheme; they differ only in the business setting and the data. Work on **one** of them.

## Scenario

You have joined the strategy team of a **consumer brand** that plans to launch in new Indian cities next year. Leadership wants a shortlist of the **ten Tier-2 districts** most worth launching in, built from district-level demographic and digital-economy indicators, and wants every choice behind the shortlist written down. Three questions are open:

1. **Can the indicator tables be trusted?** The demographic table and the digital-economy table come from two sources. They contain duplicate rows, inconsistent state spellings, impossible values, blanks, districts present in only one of the tables, and districts whose 2021 population was recorded as zero. Before any scoring, the team needs a documented, reproducible clean-up, a join of the two tables, and a KPI tree.
2. **What do the indicators say, and do they overlap?** Population growth, literacy and digital adoption are the three criteria leadership cares about, but per-capita income is also on the table. If two indicators measure nearly the same thing, weighting both double-counts it. The team needs a state-level view and a correlation check before it chooses weights.
3. **Which ten districts, and how firm is the list?** A weighted score is a judgement: different reasonable weights give different lists. The shortlist has to say which districts are on it under every reasonable weighting and which are borderline.

You will answer this in **one connected repository, a Decision Pack**. Part A builds the clean data foundation, a KPI tree and a data dictionary that every later Part uses. Part B builds the state-level view of the Tier-2 pool and checks the indicators for double counting with a correlation matrix. Part C scores every Tier-2 district with a pinned weighted formula, tests how stable the ten-district shortlist is when the weights change, and writes the shortlist. Part D turns the pack into a governed AI-assisted insight assistant (a written agent specification, two runs in a free chat assistant, and a verification log that catches what the assistant gets wrong) and closes with a chart specification and an executive memo. Later Parts reuse the cleaned data and the numbers of earlier Parts; no Part may quote a number it did not compute itself or receive from an earlier Part, except the constants this brief prints.

> **The data is synthetic.** The district names, populations and indicators are invented for the exercise and do not describe any real district; no real census, government or company data is used. Every row comes from the generator script below. The company is only the setting for the decisions.

## Submission Guidelines (read first)

- **Submit exactly one public GitHub repository link.** The repository's `README.md` is the front door; the written answers live in the files named in each task. There are no per-Part submissions.
- **All work must live on one branch, `main`, and the link you submit must point to `main`.** The accepted forms are the repository root address `https://github.com/<user>/<repo>` (only when `main` is the repository's default branch) or `https://github.com/<user>/<repo>/tree/main`. Check on the repository page that the default branch is `main` before you submit. A link to any other branch, or a link that does not clearly resolve to `main`, **will not be graded**.
- **The one link must contain the entire deliverable.** Do not place any other link in the repository or its files for a grader to open: no notebook link, no shared-drive folder, no published dashboard, no chat-assistant share link, no second repository. Any other link inside the submission will not be opened or graded (links that appear inside a verbatim pasted assistant reply, see D.2, are ignored). Everything a grader needs is the text of the files in this repository. Refer to files by plain path (for example `outputs/part_a_results.txt`), never by hyperlink.
- **Textual deliverables only.** Code is submitted through the repository and every other result is a text, Markdown or CSV file. **No images, screenshots, PDFs, slides, presentations, videos or audio are required or accepted** (do not commit any; none is graded). Charts and dashboards are never submitted as pictures: wherever a chart is discussed you submit the table of values behind it and a written specification (see D.3).
- **Graders do not run your code.** They read the files in the repository and compare the numbers in your committed `outputs/` files and written answers with their reference. Your code must still be the source of every number: the scripts must run top to bottom on a clean clone, in the order given in your README, and regenerate exactly the committed `outputs/` files. A number that your code cannot produce, or that disagrees between two of your files, is treated as not computed.
- **Everything is free and needs no key.** Python 3.9 or newer, the free packages `pandas`, `numpy` and `scipy`, and a free GitHub account are all you need. Google Colab (free tier) or a local Jupyter or VS Code setup may be used as a working place; copy the final code into the repository files and never place a Colab address anywhere in the repository. The free Tableau Desktop version is optional for exploring charts; nothing is graded from it. Part D needs one free-tier chat assistant (see the Part D introduction for its free path). **No paid plan, API key, cloud deployment or account-gated agent builder is needed anywhere.**
- **AI assistants and documentation are allowed for code.** You may use an AI assistant to draft or debug code and you may read the official documentation of every library. You remain accountable: every number you report must come from code you have run, and you must be able to explain every line you submit. Say in the README which parts of the code an assistant helped with.
- **Money is in Indian Rupees (INR).** Write amounts as `INR 400` or `400 Rupees` in every written file; never use a dollar sign for money.
- **Pinned conventions decide the numbers.** Every place where two reasonable people could compute different numbers (cleaning rules, row order, which standard deviation, tie-breaks, rounding, thresholds) is pinned in this brief. Follow the pinned convention exactly; a different convention gives different, ungradable numbers.
- **Pass bands (tolerances).** Counts, yes/no values and text values must match the reference exactly. Every decimal value must match the reference to the printed 4 decimals, allowing a difference of at most `max(0.0005, 0.0005 × |reference|)`. The reference numbers were verified to be identical on two different package stacks (Python 3.9 with pandas 2.3.3, numpy 1.26.4 and scipy 1.13.1; and Python 3.14 with pandas 3.0.5, numpy 2.5.3 and scipy 1.18.1), so the band is for rounding differences, not for different answers.
- **What a missing piece costs.** Each results key, each CSV file and each written answer is scored on its own. A missing key or file scores zero for that item only; it never cancels marks for other items. A written answer that quotes a number must take it from your own committed outputs, or be a simple ratio or difference of printed values with the arithmetic shown (for example a share = one key ÷ another key).
- **Original work.** The code and the written answers must be your own work.
- **Suggested pace.** Split the time you have roughly as Part A 20%, Part B 25%, Part C 25%, and Part D plus the README 30%. If you start late, keep the proportions and begin Part D's runs early — they need a browser session, not code.

### Required repository layout

```
<repo>/
├── README.md                    # front door: run order, fingerprint lines, AI-help note
├── requirements.txt             # three lines: pandas, numpy, scipy (versions you used)
├── generate_data.py             # the provided script, committed verbatim
├── helpers.py                   # the provided helpers, committed verbatim
├── code/
│   └── part_a.py  part_b.py  part_c.py     # one script per Part (shared helper files are fine)
├── outputs/
│   ├── fingerprint.txt
│   ├── part_a_results.txt  part_b_results.txt  part_c_results.txt
│   ├── part_b_state_table.csv  part_b_correlation.csv
│   └── part_c_top10.csv
├── docs/
│   ├── kpi_tree.md  data_dictionary.md                       # Part A
│   ├── part_b_findings.md                                    # Part B
│   ├── part_c_findings.md                                    # Part C
│   └── chart_spec.md  executive_memo.md                      # Part D
└── agent/
    ├── agent_spec.md  grounding_pack.md
    ├── baseline_run.md  run_1.md
    └── verification_log.md
```

Do not commit the generated `data/` folder (anyone can regenerate it). Every file above is graded only from its text.

**How the scripts find `helpers.py`.** `helpers.py` sits at the repository root and the scripts sit in `code/`, so begin every script in `code/` with these two lines, and always run the scripts **from the repository root** (`python3 code/part_a.py`, then `python3 code/part_b.py`, then `python3 code/part_c.py`):

```python
import sys
sys.path.insert(0, ".")
```

Write this run order in the README. Running a script from inside `code/` will not find `helpers.py` and the data folder. If Part B or C needs the cleaned table, put the Part A steps in a function in `code/part_a.py` and import that function (`from part_a import ...`), or repeat the steps. Importing a script runs every line at its top level, so keep the lines that write `outputs/part_a_results.txt` (and any other file) under `if __name__ == "__main__":` at the bottom of the script; that way importing the function does not re-run or re-write the outputs.

**Results-file format.** Each `part_?_results.txt` has one line per key, written `key = value`, with the keys named in the tasks below, in the order given. Use the provided `fmt()` helper: floating-point values are printed with 4 decimal places, integers as integers, yes/no values as `yes` or `no`, and text as given. Cast counts and totals of whole numbers with `int(...)` before writing so they print as integers; medians and means print with four decimals (a median that happens to be a whole number prints as `9.0000`). A whole-number total that pandas hands back as a decimal may print either way (`97609` or `97609.0000`); both are accepted. Compute at full precision and round only when printing. Every CSV uses the exact header given in its task, a comma separator and one row per item, with floats printed to 4 decimal places.

---

## Provided data — `generate_data.py`

Commit the script below verbatim as `generate_data.py` and run it once (`python3 generate_data.py`). It writes the raw CSV file(s) into a `data/` folder. It writes **two** raw files, and every defect described in Part A.

```python
import csv
import os
import random

rng = random.Random(5050)
os.makedirs("data", exist_ok=True)

STATES = ["Uttar Pradesh", "Madhya Pradesh", "Rajasthan", "Gujarat", "Maharashtra", "Karnataka",
          "Tamil Nadu", "Kerala", "Punjab", "Bihar", "Odisha", "West Bengal"]
STATE_DIGITAL = {"Kerala": 18, "Tamil Nadu": 10, "Karnataka": 9, "Maharashtra": 8, "Gujarat": 7, "Punjab": 8,
                 "West Bengal": 2, "Rajasthan": 0, "Madhya Pradesh": -2, "Odisha": -3, "Uttar Pradesh": -4,
                 "Bihar": -7}
prefix = ["Ram", "Shiv", "Gan", "Kri", "Nar", "Ved", "Man", "Sur", "Lak", "Dev", "Bha", "Jai", "Har", "Mah", "Sat"]
suffix = ["pur", "garh", "nagar", "abad", "ganj", "ur", "wada", "pally", "kot", "ora"]

demo, econ = [], []
did = 1001
used = set()
for state in STATES:
    n = 20
    for k in range(n):
        while True:
            name = rng.choice(prefix) + rng.choice(suffix)
            if (state, name) not in used:
                used.add((state, name)); break
        tier = "Tier-1" if k == 0 else ("Tier-2" if k <= 9 else "Tier-3")
        pop11 = int(rng.lognormvariate(14.0, 0.45)) if tier != "Tier-1" else int(rng.lognormvariate(15.4, 0.3))
        growth = rng.gauss(11.5, 5.0) if tier == "Tier-2" else rng.gauss(9.0, 5.0)
        pop21 = int(pop11 * (1 + growth / 100.0))
        literacy = round(min(97.0, max(48.0, rng.gauss(74.0 + (6 if state in ("Kerala", "Tamil Nadu") else 0), 7.0))), 1)
        urban = round(min(95.0, max(12.0, rng.gauss(38.0, 14.0))), 1)
        internet = round(min(90.0, max(8.0, 22.0 + 0.45 * (literacy - 74.0) + STATE_DIGITAL[state] + rng.gauss(0, 9.0))), 1)
        income = int(max(35000, 38000 + 1700 * internet + rng.gauss(0, 14000)))
        smart = round(min(95.0, max(5.0, internet * 0.9 + rng.gauss(0, 4.0))), 1)
        demo.append([did, state, name, tier, pop11, pop21, literacy, urban])
        econ.append([did, income, internet, smart])
        did += 1

# ---- plant the defects ----
state_variants = {"Madhya Pradesh": ["M.P.", "madhya pradesh"], "Uttar Pradesh": ["U.P.", "uttar pradesh "],
                  "Tamil Nadu": ["tamil nadu", "TamilNadu"], "West Bengal": ["W. Bengal", "west bengal"],
                  "Rajasthan": ["rajasthan"]}
for r in demo:
    if r[1] in state_variants and rng.random() < 0.18:
        r[1] = rng.choice(state_variants[r[1]])
    if rng.random() < 0.015:
        r[6] = round(r[6] + 100, 1) if rng.random() < 0.5 else r[6]     # literacy typed with a stray leading 1
    if rng.random() < 0.012:
        r[5] = 0                                                        # 2021 population missing, typed as 0
for r in econ:
    if rng.random() < 0.07:
        r[2] = ""                                                       # internet share not reported
    if rng.random() < 0.05:
        r[3] = ""
# a few districts exist in only one file
econ_only = [[9000 + i, rng.randint(60000, 140000), round(rng.uniform(20, 70), 1), round(rng.uniform(20, 70), 1)]
             for i in range(6)]
econ.extend(econ_only)
demo = [r for r in demo if r[0] not in (1030, 1075, 1118, 1160)]        # 4 districts missing from the demographic file
for i in rng.sample(range(len(demo)), 12):
    demo.append(list(demo[i]))
rng.shuffle(demo)
rng.shuffle(econ)

with open("data/demographics_raw.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["district_id", "state", "district", "city_tier", "population_2011", "population_2021",
                "literacy_pct", "urban_pct"])
    w.writerows(demo)
with open("data/digital_economy_raw.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["district_id", "per_capita_income_inr", "internet_users_pct", "smartphone_users_pct"])
    w.writerows(econ)
print("data/demographics_raw.csv:", len(demo), "rows; data/digital_economy_raw.csv:", len(econ), "rows")
```

**`data/demographics_raw.csv`** — 8 columns, one row per district plus planted duplicate rows:

| Column | Meaning |
|---|---|
| `district_id` | District number (the join key) |
| `state` | State (spelled inconsistently) |
| `district` | District name |
| `city_tier` | `Tier-1`, `Tier-2` or `Tier-3` |
| `population_2011` | Population at the first census |
| `population_2021` | Population at the second census interval — a simulated 2021 estimate (zero means "not recorded") |
| `literacy_pct` | Literate share of the population, percent (some impossible) |
| `urban_pct` | Urban share of the population, percent |

**`data/digital_economy_raw.csv`** — 4 columns, one row per district:

| Column | Meaning |
|---|---|
| `district_id` | District number (the join key) |
| `per_capita_income_inr` | Average income per person per year, in INR |
| `internet_users_pct` | Share of people using the internet, percent (some blank) |
| `smartphone_users_pct` | Share of people using a smartphone, percent (some blank) |

**Fingerprint.** After running the script, print these lines from your own code (write them into `outputs/fingerprint.txt` and the README); they must match exactly, otherwise your data is not the reference data:

```
demographics_raw.csv rows = 248
digital_economy_raw.csv rows = 246
sum of population_2011 = 375457282
sum of per_capita_income_inr = 20888529
```

## Provided helpers — `helpers.py`

Commit the script below verbatim as `helpers.py` and import from it. These helpers cover the operations whose exact call syntax is not something you need to recall (reading a CSV, dropping exact duplicate rows, counting distinct values, the results-file formatter) and the two statistical procedures that spreadsheet users run through menus — the two-sample test assuming unequal variances and the regression table — so that everyone computes them the same way without a paid desktop tool. Both statistical functions are used as black boxes in the briefs that need them (this `helpers.py` is shared by all three briefs, and the Census brief uses neither); where you do use one, you must still be able to say what it returns and how to read it.

```python
import numpy as np
import pandas as pd
from scipy import stats


def load_csv(path):
    """Read a CSV file into a DataFrame (row order exactly as in the file)."""
    return pd.read_csv(path)


def drop_exact_duplicates(df):
    """Drop rows that are exact copies of an earlier row, keeping the FIRST occurrence.
    The remaining rows keep their original order."""
    return df.drop_duplicates(keep="first")


def count_distinct(series):
    """Number of distinct non-blank values in a column."""
    return int(series.dropna().nunique())


def fmt(x):
    """Format a value for a results file: integers as integers, floats with 4 decimals."""
    if isinstance(x, (bool, np.bool_)):
        return "yes" if x else "no"
    if isinstance(x, (int, np.integer)):
        return str(int(x))
    if isinstance(x, (float, np.floating)):
        return f"{float(x):.4f}"
    return str(x)


def welch_test(a, b):
    """Two-sample t-test assuming unequal variances (the same test as Excel's
    'Two-sample assuming unequal variances'), one-tailed for H1: mean(a) < mean(b).
    Returns (mean_a, mean_b, t, df, p_one_tail)."""
    a = np.asarray(a, dtype=float)
    b = np.asarray(b, dtype=float)
    va, vb = a.var(ddof=1) / len(a), b.var(ddof=1) / len(b)
    t = (a.mean() - b.mean()) / np.sqrt(va + vb)
    dof = (va + vb) ** 2 / (va ** 2 / (len(a) - 1) + vb ** 2 / (len(b) - 1))
    return a.mean(), b.mean(), t, dof, stats.t.cdf(t, dof)


def ols_report(X, y):
    """Ordinary least squares with an intercept (the same fit as Excel's Data Analysis regression).
    X: DataFrame of numeric columns with no missing values, y: Series.
    Returns (table, r2, n); table has coef, std_err, t, p_value for the intercept and each column."""
    A = np.column_stack([np.ones(len(X)), X.to_numpy(dtype=float)])
    yy = y.to_numpy(dtype=float)
    beta, *_ = np.linalg.lstsq(A, yy, rcond=None)
    resid = yy - A @ beta
    dof = len(yy) - A.shape[1]
    s2 = resid @ resid / dof
    se = np.sqrt(np.diag(s2 * np.linalg.inv(A.T @ A)))
    t = beta / se
    p = 2 * stats.t.sf(np.abs(t), dof)
    r2 = 1 - (resid @ resid) / ((yy - yy.mean()) @ (yy - yy.mean()))
    table = pd.DataFrame({"coef": beta, "std_err": se, "t": t, "p_value": p},
                         index=["intercept"] + list(X.columns))
    return table, r2, len(yy)
```

**Everything else is plain pandas.** Write the cleaning and analysis yourself with these building blocks: boolean-mask row filtering (`df[df['col'] > 5]`, `&`, `|`), derived columns (`df['new'] = df['a'] + ' | ' + df['b']` or arithmetic on columns), `isna()`, `fillna(...)`, `dropna()`, `median()`, `mean()`, `std()`, `sum()`, `count()`, `df.groupby('key')['col'].sum()` / `.mean()` / `.count()` (select the column you aggregate; one key at a time — to group by two columns, first build one combined key column; calling `.mean()` on a whole frame that has text columns raises an error), `len(df)`, `.head(n)`, `.index[0]` and `.iloc[i]` to pick the first rows or labels of a sorted table, `.loc[row_label, column_name]` to read one cell, `sort_values(by=..., ascending=...)`, `pd.merge(df1, df2, on=..., how=...)`, `df['col'].map(function)` and `df.apply(function, axis=1)` with a plain `def` function, `pd.to_datetime(...)` with `.dt.normalize()`, and `df[cols].corr()`. To put several `groupby` results side by side in one table, wrap them in `pd.DataFrame({"column_name": series_1, "other_name": series_2})`; they share the group key as their index. Write a table to CSV with exactly this call when the key is the index (the extra arguments are supplied; you do not need to recall them):

```python
table.to_csv("outputs/<name>.csv", index_label="<key column name>", float_format="%.4f")
```

and, when the key is already an ordinary column of the table, with `table.to_csv("outputs/<name>.csv", index=False, float_format="%.4f")`.

---

## Part A — Frame the Decision and Build the Data Foundation  (25 marks)

*Every later Part uses the cleaned table(s), the KPI tree and the definitions built here.*

### A.1 Load, fingerprint and clean (12 marks)

1. Run `generate_data.py` and record the fingerprint lines.
2. Write `code/part_a.py`. It reads the raw file(s) from `data/`, applies the pinned cleaning rules below in the order given, and writes `outputs/part_a_results.txt`.

**Pinned cleaning rules** (apply in this order):

1. **Duplicates.** Drop exact duplicate rows from the **demographic** table with `drop_exact_duplicates`, keeping the first occurrence. Count them before dropping. The row order is kept.
2. **Count the defects.** After dropping duplicates, count: the distinct non-blank spellings of `state` (use `count_distinct` on the column as it stands: every different raw string counts, including differences of case and of leading or trailing spaces); the impossible `literacy_pct` values (above 100); the districts with `population_2021` equal to 0. In the digital-economy table (as read, all of its rows) count the blank `internet_users_pct` and the blank `smartphone_users_pct` cells.
3. **Standardise the state** with `df['state'].map(function)` and a plain `def` function: strip spaces and lower-case the text, then apply the synonyms `m.p.` → `Madhya Pradesh`, `u.p.` → `Uttar Pradesh`, `tamilnadu` → `Tamil Nadu`, `w. bengal` → `West Bengal`; any other value is written with `.title()`. After this step there must be exactly 12 distinct states.
4. **Impossible literacy.** Replace each `literacy_pct` above 100 with the **median of the valid values** (those at or below 100), computed on the de-duplicated demographic table **before** replacing anything.
5. **Blank digital indicators.** In the digital-economy table fill each blank `internet_users_pct` with the mean of the non-blank `internet_users_pct` values, and each blank `smartphone_users_pct` with the mean of the non-blank `smartphone_users_pct` values (means computed over the whole digital-economy table as read, before the join and before filling).
6. **Join.** `pd.merge(demographics, economy, on='district_id', how='inner')`. Record the number of rows of the digital-economy table, the rows of the join, and `economy_only_rows` = economy rows minus join rows (districts that have indicators but no demographic record).
7. **Zero population.** Drop the joined rows whose `population_2021` is 0 (use a boolean mask `> 0`): a growth rate cannot be computed for them.
8. **Derived column.** `growth_pct = (population_2021 − population_2011) / population_2011 × 100`.
9. **The Tier-2 pool.** From now on the analysis uses the rows with `city_tier` equal to `Tier-2`.

`outputs/part_a_results.txt` must contain exactly these keys, in this order:

```
raw_demographic_rows
duplicate_rows
demographic_rows_after_dedupe
distinct_state_spellings_before
distinct_state_after
impossible_literacy
zero_population_2021
median_valid_literacy
blank_internet
blank_smartphone
mean_internet_observed
mean_smartphone_observed
economy_rows
inner_merge_rows
economy_only_rows
rows_after_dropping_zero_population
districts_Tier_1
districts_Tier_2
districts_Tier_3
tier2_mean_growth_pct
tier2_mean_literacy_pct
tier2_mean_internet_pct
tier2_mean_income_inr
```

Key definitions that are not obvious: the step-2 counts are taken after dropping duplicates and before any replacement; `blank_*` and `economy_rows` come from the digital-economy table as read. `mean_internet_observed` and `mean_smartphone_observed` are the means used for filling in step 5. `districts_Tier_<n>` count the rows after step 7. The four `tier2_mean_*` values are means over the Tier-2 pool after all cleaning. `duplicate_rows` is `raw_demographic_rows` minus `demographic_rows_after_dedupe` (the number of rows removed, not the number of rows that have a twin).

**Acceptance criteria**
- The fingerprint lines match exactly (in `outputs/fingerprint.txt` and the README).
- Every key above is present and every value reproduces from your code.
- The README states, in one sentence per rule, why each pinned rule is reasonable (for example why a duplicate is dropped but a blank is kept and filled) and notes which values (medians, means) were computed before they were used to replace anything.

### A.2 KPI tree (7 marks) — `docs/kpi_tree.md`

Write a KPI tree for the **North Star “launch attractiveness of the shortlist” — the mean weighted score of the ten shortlisted districts (`mean of the ten scores in outputs/part_c_top10.csv`; fill this value in after Part C)**. The tree must be plain Markdown (an indented list or a table), not an uploaded picture, and must contain:

1. The North Star with its value (from your results files).
2. **Influencing metrics** (at least three) that move the North Star, each with its exact formula or column and its value from your own results files in `outputs/`, and one sentence saying how it moves the North Star. Use the shortlist's own means of the three criteria — the mean `z_growth`, the mean `z_literacy` and the mean `z_internet` over the ten rows of `outputs/part_c_top10.csv` (fill these in after Part C) — and show that `0.40 × mean z_growth + 0.30 × mean z_literacy + 0.30 × mean z_internet` reproduces the North Star. Then add one sentence on why raising the Tier-2 **pool** means (`tier2_mean_growth_pct` and the others) would **not** raise the North Star: z-scores are centred on the pool means, so the pool means set the zero point and only a district's position relative to them moves its score.
3. **At least three guardrails** — metrics that must not be harmed while the North Star is pushed — with their current values (a ratio of printed keys is fine, with the arithmetic shown); the guardrails must include `tier2_mean_income_inr` (purchasing power must not be ignored although it is not a weighted criterion), the share of imputed internet values (`blank_internet / economy_rows`) and the number of districts lost to the join and to the zero-population rule (`economy_only_rows`, and the districts dropped in step 7 = `inner_merge_rows − rows_after_dropping_zero_population`), and each must carry one sentence on how pushing the North Star could damage it.
4. For every metric in the tree: the **owning team** (a role; one owner per metric) that can actually move it.
5. One sentence stating whether the tree describes what happened, what will happen or what should be done (descriptive, predictive or prescriptive), and what Part C adds to that.

### A.3 Data dictionary (6 marks) — `docs/data_dictionary.md`

A Markdown table with one row for **each column of the raw file(s)** (8 + 4 = 12 rows). Columns: table, column, meaning, unit or allowed values, owning team, and **data-quality risk**. The risk text must be specific to this data: for every column that carries a planted defect (`state`, `population_2021`, `literacy_pct`, `internet_users_pct`, `smartphone_users_pct`, `district_id` — for `district_id` the defect is the unmatched districts, counted as `economy_only_rows`) name the defect and its count from your Part A results; for the remaining columns state one concrete risk of using them in this analysis.

---

## Part B — Diagnose and Check the Indicators  (25 marks)

*Part B uses the cleaned, joined Tier-2 pool from Part A.*

### B.1 The state-level view (11 marks)

Write `code/part_b.py`. It rebuilds the Tier-2 pool (import it from your Part A code or repeat the steps) and writes `outputs/part_b_results.txt` and the tables below. Aggregate with `groupby('state')`.

`outputs/part_b_state_table.csv` — header `state,districts,mean_growth_pct,mean_literacy_pct,mean_internet_pct`; one row per state of the Tier-2 pool; `districts` is the number of districts, the others are means of `growth_pct`, `literacy_pct` and `internet_users_pct`; sorted by `mean_growth_pct` descending.

`outputs/part_b_results.txt` keys, in this order (the first part comes from B.1, the rest from B.2):

```
state_count_tier2
top_state_by_growth
top_state_growth_pct
top_state_by_literacy
top_state_literacy_pct
top_state_by_internet
top_state_internet_pct
corr_growth_literacy
corr_growth_internet
corr_literacy_internet
corr_internet_income
corr_literacy_income
pairs_above_0_70
pairs_above_0_70_count
```

`top_state_by_literacy` and `top_state_by_internet` come from the same state table sorted by the corresponding column.

### B.2 Do the indicators overlap? (8 marks)

Compute the correlation matrix of the four indicators `growth_pct`, `literacy_pct`, `internet_users_pct` and `per_capita_income_inr` over the Tier-2 pool with `df[indicators].corr()`, and write it to `outputs/part_b_correlation.csv` (header `indicator,growth_pct,literacy_pct,internet_users_pct,per_capita_income_inr`; four rows in that order). Record the five correlations named in the key list. A correlation above 0.70 in absolute value is the multicollinearity warning level: two indicators that measure nearly the same thing must not both be given a weight. List the pairs above that level as `A & B` (indicator names in the order of the list above, several pairs joined by `; `), or `none`, and their count.

### B.3 Findings in words (6 marks) — `docs/part_b_findings.md`

Answer in plain sentences, quoting numbers from your own outputs: (a) the top state by growth, by literacy and by internet use and what that says about whether one state dominates; (b) which pair of indicators is above 0.70, the decision you take about the weights as a result (which indicator gets **no** weight and why), and what would go wrong if both were weighted; (c) which indicators are close to independent of each other and why that makes them useful as separate criteria; (d) one sentence naming a **lurking variable** that could explain why a high-literacy district also shows high internet use without literacy causing it — the data shows correlation, not causation; (e) one limitation of using a district average as a stand-in for the shoppers a brand would actually reach.

**Acceptance criteria (Part B)**
- Every key and both CSVs are present with the exact header, ordering and filter given, and every value reproduces from your code.
- `docs/part_b_findings.md` answers (a)–(e) and quotes only numbers that appear in your outputs or that are a simple ratio or difference of them with the arithmetic shown.

---

## Part C — Score and Shortlist  (25 marks)

*Part C uses the Tier-2 pool from Part A and the weighting decision from Part B. The scoring method is spelled out here in full; follow it exactly.*

### C.1 The launch score (11 marks)

Write `code/part_c.py`. Using only the three criteria that survived the correlation check (`growth_pct`, `literacy_pct`, `internet_users_pct`; **not** income), standardise each across the Tier-2 pool with the z-score `z = (value − mean of the column) / standard deviation of the column`, using the `mean()` and `std()` of that column (pandas `std()` as it is, no arguments). Higher is better for all three. Then compute, for every Tier-2 district:

`score = 0.40 × z_growth + 0.30 × z_literacy + 0.30 × z_internet`

Sort by `score` descending (`sort_values`) and write `outputs/part_c_top10.csv` — the first ten rows only, with `to_csv("outputs/part_c_top10.csv", index=False, float_format="%.4f")` — with header `district_id,state,district,z_growth,z_literacy,z_internet,score`. These ten are your **shortlist**.

### C.2 How firm is the shortlist? (8 marks)

Recompute the score with three alternative weight sets, each as `(w_growth, w_literacy, w_internet)`:

| Set | `w_growth` | `w_literacy` | `w_internet` |
|---|---|---|---|
| `growth` | 0.60 | 0.20 | 0.20 |
| `literacy` | 0.20 | 0.50 | 0.30 |
| `digital` | 0.25 | 0.25 | 0.50 |

For each alternative, count how many of your base top ten are also in that alternative's top ten (`overlap_with_base_<set>`). A district is **stable** when it is in the top ten under the base weights **and** under all three alternative sets.

`outputs/part_c_results.txt` keys, in this order:

```
rank_1_district_id
rank_1_score
rank_2_district_id
rank_2_score
rank_3_district_id
rank_3_score
rank_10_district_id
rank_10_score
rank_11_score
overlap_with_base_growth
overlap_with_base_literacy
overlap_with_base_digital
stable_in_all_four_count
stable_in_all_four_ids
top10_states_distinct
```

`rank_11_score` is the score of the district just below the shortlist. `stable_in_all_four_ids` lists the stable `district_id`s in ascending order joined as `1130; 1148`, or `none`. `top10_states_distinct` is the number of distinct states among the ten (use `count_distinct`).

### C.3 The shortlist and its caveats (6 marks) — `docs/part_c_findings.md`

Write the shortlist for leadership: (a) the ten districts, each with `district_id`, name, state and score from your outputs; (b) which are stable under every weighting and which are borderline, and how the list would be used differently for each group; (c) one sentence on the gap between the tenth and eleventh district and what it implies about the cut-off; (d) how many states the shortlist spans and one business risk of that spread; (e) the caveat that the weights are a **judgement** and not a finding, one caveat that follows from correlation not being causation, and one limitation of the data (district averages, one census interval, simulated values).

**Acceptance criteria (Part C)**
- `part_c_top10.csv` has the exact header, ten rows and the ordering given; every key reproduces from your code.
- `docs/part_c_findings.md` answers (a)–(e) with numbers copied from your outputs (or a simple ratio or difference of them, arithmetic shown).

---

## Part D — AI-assisted Insight Assistant, Governance and Story  (25 marks)

*Part D wraps the numbers of Parts A–C in an assistant that can be briefed, checked and trusted, then turns them into a chart specification and an executive memo.*

**The free path.** Use any free-tier chat assistant in a browser (a free ChatGPT, Gemini or Claude account is enough). Do not use a paid plan, an API key, a no-code agent builder that needs an account upgrade, or any tool that uploads personal data. The data in this project is synthetic and contains no personal data, but the habit still applies: **personally identifiable information must never be pasted into a cloud assistant** — state in the guardrails how your assistant would protect it. If you try to start from an agent-builder feature you may only use its free tier; the whole of Part D can be done by pasting your written specification as the first message of an ordinary chat.

### D.1 Agent specification and grounding pack (7 marks) — `agent/agent_spec.md`, `agent/grounding_pack.md`

Specify an assistant for this question: **"Which ten Tier-2 districts should the brand shortlist for launch, and which of them are safe under any reasonable weighting?"**. In `agent/agent_spec.md` give the five fields every agent builder asks for, each filled in for this assistant: **name**, **description**, **system instructions** (the role, the audience, the output format and the tone), **knowledge** (the files or facts it may use) and **tools** (what it may do — state plainly if the answer is none beyond reading the pasted knowledge). State the assistant's **autonomy level** on the seven-level ladder (chatbot, co-pilot and the levels above) and why that level is right for this decision.

In `agent/grounding_pack.md` write the two things that make the assistant useful:
1. **Grounding data** — at least eight facts about this business that the assistant must treat as true, each with its value copied from your own committed outputs (for example a cleaned count, the key rates, the results of your test or check, the final ranking) and the file it came from.
2. **Decision guidelines** — at least four rules the way a careful analyst here actually decides (for example how a ranking is read, when a difference counts as real, what is never recommended on one number alone).

Add at least three **guardrails** (boundaries on the assistant's behaviour), one of which covers personally identifiable information.

### D.2 Two runs and the verification log (8 marks) — `agent/baseline_run.md`, `agent/run_1.md`, `agent/verification_log.md`

1. **Baseline run** (`agent/baseline_run.md`): in a fresh chat with a free assistant, ask the question above with **no** specification and no grounding pack. Paste your exact message and the assistant's reply verbatim.
2. **Guided run** (`agent/run_1.md`): in a new chat, paste your agent specification and grounding pack as the first message, then ask the same question. Paste your exact messages and the reply verbatim.
3. **Verification log** (`agent/verification_log.md`): AI output must be verified against your domain knowledge and your own numbers before it is trusted; final accountability lies with you. Take at least **five** specific claims from the guided reply. For each give: the claim, the file and value you checked it against, and a verdict (`supported`, `unsupported` or `contradicted`). Then state **at least two defects** you found across the two replies (a wrong or invented number, a recommendation the numbers do not support, a claim of cause where only correlation was shown, a fact that is not in your grounding pack) — or, if the guided reply truly had none, explain precisely what you tested to be sure. Finish with the baseline-versus-guided comparison in three sentences: what the grounding pack changed and what it did not.

Graders compare your verification log with your own committed numbers; assistant replies differ from run to run, so you are graded on the fidelity of your log, not on matching any particular reply.

### D.3 Chart specification (4 marks) — `docs/chart_spec.md`

Specify **three charts** that would carry this decision (you do not draw or submit them). For each: the question it answers; the chart type and the rule that justifies it (comparison, relationship or distribution); what is on each axis with units; whether the baseline is zero and why that matters (a lie factor above 1 means exaggeration); how colour is used (hue for categories, saturation for ordered magnitude, a colour-blind-friendly palette, no rainbow); and **the table of values** the chart would show, copied from your outputs. Then one paragraph on how the three would sit on one dashboard: tiled or floating layout, which chart acts as a filter for the others, and which filter the reader gets.

### D.4 Executive memo (6 marks) — `docs/executive_memo.md`

Write a memo of **at most 300 words** for the brand's leadership team. Tell it as a story with three beats: the **problem** (the decision and why it matters), the **challenge** (what makes the answer hard — name the data problem and the statistical caution that matter here), and the **resolution** (your recommendation, with at least three numbers taken from your outputs, the one caveat that could change it, and the next step with an owner and a date). Money in INR; no hype words; where the data cannot show a cause, write "cause unknown".

**Acceptance criteria (Part D)**
- `agent/agent_spec.md` has all five fields, the autonomy level with a reason, and the guardrails; `agent/grounding_pack.md` has at least eight sourced facts and at least four decision guidelines.
- `agent/baseline_run.md` and `agent/run_1.md` each show the exact message sent and the verbatim reply, and the two runs differ in the way a missing grounding pack would explain.
- `agent/verification_log.md` checks at least five claims against named files and values, states at least two defects (or a precise account of the tests that found none), and gives the three-sentence comparison.
- `docs/chart_spec.md` specifies three charts with type-and-rule, axes and units, baseline statement, colour use and the table of values, plus the dashboard paragraph.
- `docs/executive_memo.md` is within 300 words, follows problem–challenge–resolution, quotes at least three numbers that agree with your outputs, and names a caveat, an owner and a date.

## Submission

Submit **one link**: your public GitHub repository, with all work on the `main` branch and the link pointing to that branch. It must contain every file named in the layout above. Do not submit separate links or files per Part, and do not attach any image, screenshot, slide deck, video, audio or PDF. This one link is the whole deliverable: any other link placed inside it will not be opened or graded.
