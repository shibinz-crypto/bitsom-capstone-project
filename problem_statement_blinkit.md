# Blinkit Delivery SLA Diagnostic — Where the 10-Minute Promise Breaks, Why, and the Three Fixes to Make First

**Domain:** Quick commerce (Blinkit) · **Program:** Business Analytics with Gen & Agentic AI, BITSoM · **Total marks:** 100 · **One deliverable:** a single public GitHub repository (one branch, `main`)

> **This is one of three alternative project briefs.** The three share the same structure, the same four Parts and the same marking scheme; they differ only in the business setting and the data. Work on **one** of them.

## Scenario

You have joined the operations analytics team at **Blinkit**. The regional operations director sees the share of orders delivered within **10 minutes** slipping, most visibly in Bengaluru. The number she reads each week is one city-wide average, so it says that something is wrong but not where. Three questions are open:

1. **Can the order extract be trusted?** It arrives with duplicate rows, blank delivery times, typing errors that make a delivery take over 100 minutes or a distance over 10 km, and inconsistent cluster and category spellings. Before any diagnosis the team needs a documented, reproducible clean-up and a KPI tree that says which numbers matter and who owns them.
2. **Where does the promise break?** Is it a particular dark-store cluster, a particular hour of the day, a particular product category — or a combination? And is a pattern real, or is it noise in a four-week sample?
3. **What should operations fix first?** The director can fund three fixes. Each candidate fix has to be sized in minutes saved, and the analysis has to be honest about what the model can and cannot explain.

You will answer this in **one connected repository, a Decision Pack**. Part A builds the clean data foundation, a KPI tree and a data dictionary that every later Part uses. Part B finds the bottleneck patterns — which cluster, at which hours, for which category — and tests whether they are real. Part C finds what drives delivery time with a multiple regression, ranks three candidate fixes by the minutes they would save, and checks what the model misses. Part D turns the pack into a governed AI-assisted insight assistant (a written agent specification, two runs in a free chat assistant, and a verification log that catches what the assistant gets wrong) and closes with a chart specification and an executive memo. Later Parts reuse the cleaned data and the numbers of earlier Parts; no Part may quote a number it did not compute itself or receive from an earlier Part, except the constants this brief prints.

> **The data is synthetic.** Blinkit's real records are never used and nothing here reflects its actual dark stores, riders, delivery times or performance. Every row comes from the generator script below. The company is only the setting for the decisions.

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
│   ├── part_b_cell_table.csv  part_b_band_table.csv  part_b_category_table.csv  part_b_cluster_table.csv
│   └── part_c_regression.csv  part_c_residual_by_cluster.csv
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

Commit the script below verbatim as `generate_data.py` and run it once (`python3 generate_data.py`). It writes the raw CSV file(s) into a `data/` folder. It also contains every defect described in Part A.

```python
import csv
import os
import random
from datetime import datetime, timedelta

rng = random.Random(4040)
os.makedirs("data", exist_ok=True)

STORES = [  # store_id, cluster, city
    (1, "Andheri", "Mumbai"), (2, "Andheri", "Mumbai"), (3, "Powai", "Mumbai"), (4, "Powai", "Mumbai"),
    (5, "Thane", "Mumbai"), (6, "Thane", "Mumbai"),
    (7, "Koramangala", "Bengaluru"), (8, "Koramangala", "Bengaluru"), (9, "Whitefield", "Bengaluru"),
    (10, "Whitefield", "Bengaluru"), (11, "HSR Layout", "Bengaluru"), (12, "HSR Layout", "Bengaluru"),
]
CATEGORIES = ["Dairy & Bread", "Fruits & Vegetables", "Snacks & Beverages", "Personal Care", "Household"]
CAT_W = [0.30, 0.22, 0.24, 0.12, 0.12]
HOURS = list(range(6, 23))
HOUR_W = [0.04, 0.05, 0.05, 0.04, 0.04, 0.07, 0.07, 0.06, 0.06, 0.05, 0.05, 0.05, 0.05, 0.08, 0.09, 0.09, 0.06]
START = datetime(2026, 10, 5)

rows = []
for oid in range(1, 9001):
    sid, cluster, city = rng.choice(STORES)
    day = rng.randint(0, 27)
    hour = rng.choices(HOURS, weights=HOUR_W, k=1)[0]
    ts = START + timedelta(days=day, hours=hour, minutes=rng.randint(0, 59), seconds=rng.randint(0, 59))
    category = rng.choices(CATEGORIES, weights=CAT_W, k=1)[0]
    items = max(1, int(round(rng.gauss(4.0, 2.0))))
    distance = round(min(6.0, max(0.3, rng.gauss(1.8, 0.8))), 1)
    peak = 1 if 19 <= hour <= 22 else 0
    riders = round(max(0.2, 1.4 - 0.9 * peak + rng.gauss(0, 0.12)), 2)   # riders online per open order
    ramp = day / 27.0
    pick = 1.2 + 0.35 * items + (1.6 if category == "Fruits & Vegetables" else 0.0)
    ride = 1.0 + 2.1 * distance
    queue = 0.0
    if peak:
        queue += 1.5
        if cluster == "Andheri":
            queue += 3.0 + 3.0 * ramp
        if cluster == "Koramangala":
            queue += 1.5 + 2.0 * ramp
    if cluster == "Whitefield" and 11 <= hour <= 14:
        queue += 2.0 + 1.5 * ramp
    minutes = pick + ride + queue + rng.gauss(0, 0.9)
    rows.append([oid, sid, cluster, city, category, ts.strftime("%Y-%m-%d %H:%M:%S"), items, distance,
                 riders, int(round(max(3, minutes)))])

cluster_variants = {"Andheri": ["andheri", "Andheri W"], "Powai": ["powai ", "POWAI"], "Thane": ["thane"],
                    "Koramangala": ["koramangala", "Kormangala"], "Whitefield": ["whitefield", "White Field"],
                    "HSR Layout": ["HSR", "hsr layout"]}
cat_variants = {"Fruits & Vegetables": ["fruits & vegetables", "Fruits and Vegetables"],
                "Dairy & Bread": ["dairy & bread", "Dairy and Bread"], "Snacks & Beverages": ["snacks & beverages"]}
for r in rows:
    if rng.random() < 0.08:
        r[2] = rng.choice(cluster_variants[r[2]])
    if r[4] in cat_variants and rng.random() < 0.06:
        r[4] = rng.choice(cat_variants[r[4]])
    if rng.random() < 0.03:
        r[9] = ""                        # delivery time not recorded
    if r[9] != "" and r[9] >= 10 and rng.random() < 0.006:
        r[9] = r[9] * 10                 # extra zero typed
    if r[7] >= 1.2 and rng.random() < 0.006:
        r[7] = round(r[7] * 10, 1)       # distance typed in the wrong unit
dups = rng.sample(range(len(rows)), 60)
for i in dups:
    rows.append(list(rows[i]))
rng.shuffle(rows)

with open("data/orders_raw.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["order_id", "store_id", "cluster", "city", "category", "order_ts", "items", "distance_km",
                "riders_per_open_order", "delivery_min"])
    w.writerows(rows)
print("data/orders_raw.csv written:", len(rows), "rows")
```

**`data/orders_raw.csv`** — 10 columns, one row per order (four weeks, 5 October to 1 November 2026):

| Column | Meaning |
|---|---|
| `order_id` | Order number |
| `store_id` | Dark store that served the order |
| `cluster` | Dark-store cluster (spelled inconsistently) |
| `city` | `Mumbai` or `Bengaluru` |
| `category` | Product category of the order (spelled inconsistently) |
| `order_ts` | Order timestamp, text `YYYY-MM-DD HH:MM:SS` |
| `items` | Number of items in the order |
| `distance_km` | Distance from the dark store to the customer, in km |
| `riders_per_open_order` | Riders online per open order when the order was placed |
| `delivery_min` | Minutes from order to delivery (some blank, some impossible) |

**Fingerprint.** After running the script, print these lines from your own code (write them into `outputs/fingerprint.txt` and the README); they must match exactly, otherwise your data is not the reference data:

```
orders_raw.csv rows = 9060
sum of items = 37016
sum of store_id = 59229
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

**The SLA rule (fixed):** an order is **on time** when `delivery_min <= 10` (an order that takes exactly 10 minutes counts as on time).

**Pinned cleaning rules** (apply in this order):

1. **Duplicates.** Drop exact duplicate rows with `drop_exact_duplicates`, keeping the first occurrence. Count them before dropping. The row order is kept.
2. **Count the defects.** After dropping duplicates, count: the blank `delivery_min` cells; the impossible values — `delivery_min > 90` and `distance_km > 10`; and the number of distinct non-blank spellings in `cluster` and in `category` (use `count_distinct` on the column as it stands: every different raw string counts, including differences of case and of leading or trailing spaces).
3. **Standardise the text** with `df['col'].map(function)` and a plain `def` function. `cluster`: strip spaces and lower-case the text, then look it up in this table: `andheri` and `andheri w` → `Andheri`; `powai` → `Powai`; `thane` → `Thane`; `koramangala` and `kormangala` → `Koramangala`; `whitefield` and `white field` → `Whitefield`; `hsr` and `hsr layout` → `HSR Layout`. `category`: strip spaces, lower-case, replace ` and ` by ` & `, then `.title()`. After this step there must be exactly 6 clusters and 5 categories.
4. **Impossible values.** Replace each impossible value with the **median of the valid values of that column** (valid means `delivery_min <= 90`, `distance_km <= 10`; blank cells are neither valid nor impossible, so leave them blank here — step 5 drops them), computed on the de-duplicated table **before** replacing anything.
5. **Blank delivery times.** Drop the rows with a blank `delivery_min` using `dropna()` (no other column has blanks). Those rows cannot be analysed.
6. **Derived columns.** `order_date` = `pd.to_datetime(order_ts).dt.normalize()`. `order_hour` = the hour as an integer, taken from the text of `order_ts` with a `map` function: `int(ts[11:13])`. `band` from the hour: `Morning` for hours 6–10, `Lunch` 11–14, `Afternoon` 15–18, `Evening` 19–22. `on_time` = 1 when `delivery_min <= 10`, else 0. `on_time_strict` = 1 when `delivery_min < 10`, else 0. `fruits_veg` = 1 when `category` is `Fruits & Vegetables`, else 0. `evening_peak` = 1 when `band` is `Evening`, else 0.

`outputs/part_a_results.txt` must contain exactly these keys, in this order:

```
raw_rows
duplicate_rows
rows_after_dedupe
blank_delivery_min
impossible_delivery
impossible_distance
distinct_cluster_spellings_before
distinct_category_spellings_before
distinct_cluster_after
distinct_category_after
median_valid_delivery
median_valid_distance
rows_clean
distinct_order_dates
orders_mumbai
orders_bengaluru
on_time_pct
on_time_pct_strict
mean_delivery_min
median_delivery_min
fruits_veg_orders
evening_peak_orders
```

Key definitions that are not obvious: counts in step 2 are taken after dropping duplicates and before any replacement. `rows_clean` is the row count after step 5. `distinct_order_dates` is the number of distinct values of `order_date` (use `count_distinct`). `orders_mumbai` and `orders_bengaluru` count clean rows by `city`. `on_time_pct` is `mean(on_time) × 100` and `on_time_pct_strict` is `mean(on_time_strict) × 100`, over the clean rows. `mean_delivery_min` and `median_delivery_min` are over the clean rows. `fruits_veg_orders` and `evening_peak_orders` are the sums of those 0/1 columns. `duplicate_rows` is `raw_rows` minus `rows_after_dedupe` (the number of rows removed, not the number of rows that have a twin).

**Acceptance criteria**
- The fingerprint lines match exactly (in `outputs/fingerprint.txt` and the README).
- Every key above is present and every value reproduces from your code.
- The README states, in one sentence per rule, why each pinned rule is reasonable (for example why a duplicate is dropped and why a blank delivery time is dropped rather than filled) and notes which values (the medians used to replace impossible values) were computed before they were used to replace anything.

### A.2 KPI tree (7 marks) — `docs/kpi_tree.md`

Write a KPI tree for the **North Star “on-time delivery rate” (`on_time_pct`, orders delivered in 10 minutes or less)**. The tree must be plain Markdown (an indented list or a table), not an uploaded picture, and must contain:

1. The North Star with its value (from your results files).
2. **Influencing metrics** (at least three) that move the North Star, each with its exact formula or column and its value from your own results files in `outputs/`, and one sentence saying how it moves the North Star. Choose influencing metrics from what operations can actually move — for example the share of orders placed in the evening peak (`evening_peak_orders / rows_clean`), the share of fruits-and-vegetables orders (`fruits_veg_orders / rows_clean`), the mean delivery time and daily order volume (`rows_clean / distinct_order_dates`).
3. **At least three guardrails** — metrics that must not be harmed while the North Star is pushed — with their current values (a ratio of printed keys is fine, with the arithmetic shown); the guardrails must include `on_time_pct_strict` (the stricter reading of the promise), `median_delivery_min` and the blank share (`blank_delivery_min / rows_after_dedupe`, the share of orders with no recorded delivery time), and each must carry one sentence on how pushing the North Star could damage it.
4. For every metric in the tree: the **owning team** (a role; one owner per metric) that can actually move it.
5. One sentence stating whether the tree describes what happened, what will happen or what should be done (descriptive, predictive or prescriptive), and what Part C adds to that.

### A.3 Data dictionary (6 marks) — `docs/data_dictionary.md`

A Markdown table with one row for **each column of the raw file(s)** (10 rows). Columns: table, column, meaning, unit or allowed values, owning team, and **data-quality risk**. The risk text must be specific to this data: for every column that carries a planted defect (`cluster`, `category`, `delivery_min`, `distance_km`, `order_id`) name the defect and its count from your Part A results; for the remaining columns state one concrete risk of using them in this analysis.

---

## Part B — Diagnose and Test  (25 marks)

*Part B uses the cleaned order table from Part A.*

### B.1 Where the promise breaks (11 marks)

Write `code/part_b.py`. It rebuilds the clean table (import it from your Part A code or repeat the steps) and writes `outputs/part_b_results.txt` and four tables. Aggregate with `groupby` on **one column at a time**; build the combined key as a derived column `cell = cluster + ' | ' + band` (space, pipe, space). In every table `orders` is the count of rows, `on_time_pct` is `mean(on_time) × 100` and `mean_delivery_min` is the mean of `delivery_min`; sorted by `on_time_pct` **ascending** (worst first).

- `outputs/part_b_cell_table.csv` — header `cell,orders,on_time_pct,mean_delivery_min`; keep only cells with **at least 150 orders** (a guard: no cell is removed on this data).
- `outputs/part_b_band_table.csv` — header `band,orders,on_time_pct,mean_delivery_min`.
- `outputs/part_b_category_table.csv` — header `category,orders,on_time_pct,mean_delivery_min`.
- `outputs/part_b_cluster_table.csv` — header `cluster,orders,on_time_pct,mean_delivery_min`.

The **three bottleneck patterns** are the three cells at the top of the cell table (lowest `on_time_pct`). `outputs/part_b_results.txt` keys, in this order (the first part comes from B.1, the rest from B.2):

```
cells_with_150_or_more
bottleneck_1
bottleneck_1_on_time_pct
bottleneck_2
bottleneck_2_on_time_pct
bottleneck_3
bottleneck_3_on_time_pct
fourth_lowest_cell
fourth_lowest_on_time_pct
lowest_band
lowest_band_on_time_pct
lowest_category
lowest_category_on_time_pct
lowest_cluster
lowest_cluster_on_time_pct
bottleneck_orders
test1_mean_a
test1_mean_b
test1_t
test1_df
test1_p_one_tail
test1_reject_h0
test2_mean_a
test2_mean_b
test2_t
test2_df
test2_p_one_tail
test2_reject_h0
```

`bottleneck_orders` is the number of clean orders that fall in the three bottleneck cells.

### B.2 Are the patterns real? (8 marks)

Use `welch_test(a, b)` from `helpers.py`; it tests **H0: mean(a) ≥ mean(b)** against **H1: mean(a) < mean(b)**, one-tailed, and returns `(mean_a, mean_b, t, df, p_one_tail)`. Use **alpha = 0.05**; write `test<N>_reject_h0` as `yes` when `p_one_tail < 0.05`, otherwise `no`.

- **Test 1 — bottleneck versus the rest.** `a` = `delivery_min` of the orders **not** in the three bottleneck cells, `b` = `delivery_min` of the orders in them (H1: the other orders are faster on average).
- **Test 2 — a control comparison.** `a` = `delivery_min` of `Thane` orders, `b` = `delivery_min` of `Powai` orders (H1: Thane orders are faster on average).

### B.3 Findings in words (6 marks) — `docs/part_b_findings.md`

Answer in plain sentences, quoting numbers from your own outputs: (a) the three bottleneck patterns with their `on_time_pct`, and how far the fourth-lowest cell is from them; (b) the lowest band, category and cluster and why a cluster-level average alone would have hidden a pattern; (c) the boundary note — `on_time_pct` versus `on_time_pct_strict`: why "within 10 minutes" must be written down as `<= 10` or `< 10`; (d) for Test 1: H0, H1, the p-value, your decision at alpha 0.05, what a **Type I error** would mean in this business, and one sentence on why the p-value overstates the evidence (the three cells were picked *because* they looked worst, so the comparison is not a fair coin-toss test); (e) for Test 2: your decision, why failing to reject H0 is **not proof that Thane and Powai are equal**, and what a **Type II error** would mean here; (f) one sentence on why a cell-level pattern shows **where** the promise breaks but not **why** — correlation, not causation — and name one possible **lurking variable**.

**Acceptance criteria (Part B)**
- Every key and every CSV is present with the exact header, ordering and filter given, and every value reproduces from your code.
- `docs/part_b_findings.md` answers (a)–(f), states H0, H1 and alpha explicitly, and quotes only numbers that appear in your outputs or that are a simple ratio or difference of them with the arithmetic shown.

---

## Part C — Explain and Decide  (25 marks)

*Part C uses the clean order table from Part A and the bottleneck patterns from Part B.*

### C.1 What drives delivery time? (11 marks)

Write `code/part_c.py`. The outcome is `delivery_min`. The candidate predictors are `items`, `distance_km`, `evening_peak`, `fruits_veg` and `riders_per_open_order`.

1. **Check the predictors for double counting.** Compute `df[predictors].corr()` for the five predictors. Record `corr_riders_evening_peak` and `corr_items_distance`. Two predictors whose correlation exceeds 0.70 in absolute value carry nearly the same information (multicollinearity): their standard errors are inflated, their significance becomes misleading, and a coefficient can come out with a sign that makes no sense.
2. **Fit the full model** with `ols_report(df[predictors], df['delivery_min'])` on all five predictors. Record `full_model_r2`, `full_model_coef_evening_peak` and `full_model_coef_riders`.
3. **Fit the final model** after dropping `riders_per_open_order` (a ratio that follows demand rather than a lever set directly, and that duplicates `evening_peak`): predictors `items`, `distance_km`, `evening_peak`, `fruits_veg`. Write the table returned by `ols_report` to `outputs/part_c_regression.csv` (header `term,coef,std_err,t,p_value`; rows `intercept`, `items`, `distance_km`, `evening_peak`, `fruits_veg`, in that order) and record `model_n`, `model_r2` and, for the intercept and each predictor, `coef_<term>` and `p_<term>`.

### C.2 Three fixes, sized — and what the model misses (8 marks)

Size three candidate fixes in **estimated minutes saved across the four weeks**, using the final model's coefficients (formulas pinned):

| Fix key | Meaning | Estimated minutes saved |
|---|---|---|
| `evening_peak_capacity` | Add rider capacity so an evening-peak order is no slower than a non-peak one | `coef_evening_peak × evening_peak_orders` |
| `fruits_veg_picking` | Fix the picking process for fruits and vegetables | `coef_fruits_veg × fruits_veg_orders` |
| `shorter_radius_0_5km` | Cut the average delivery distance by 0.5 km | `coef_distance_km × 0.5 × model_n` |

Rank the three by minutes saved, largest first (`fix_rank_1`, `fix_rank_2`, `fix_rank_3`, with the matching `_minutes_saved`).

**What the model misses.** For every clean order compute the model's prediction with `df.apply(function, axis=1)` (intercept plus each coefficient times the order's value) and the `residual = delivery_min − prediction`. Take the mean residual per cluster with `groupby('cluster')` and write `outputs/part_c_residual_by_cluster.csv` (header `cluster,residual`, sorted descending). A cluster whose mean residual is **above +0.5 minutes** is flagged: the model does not explain its slowness, so something specific to that cluster is missing from the model (a lurking variable).

`outputs/part_c_results.txt` keys, in this order:

```
corr_riders_evening_peak
corr_items_distance
full_model_r2
full_model_coef_evening_peak
full_model_coef_riders
model_n
model_r2
coef_intercept
p_intercept
coef_items
p_items
coef_distance_km
p_distance_km
coef_evening_peak
p_evening_peak
coef_fruits_veg
p_fruits_veg
fix_rank_1
fix_rank_1_minutes_saved
fix_rank_2
fix_rank_2_minutes_saved
fix_rank_3
fix_rank_3_minutes_saved
clusters_flagged_residual_gt_0_5
top_residual_cluster
top_residual_cluster_mean
```

`clusters_flagged_residual_gt_0_5` lists the flagged clusters joined as `A; B` in alphabetical order, or `none`.

### C.3 The recommendation (6 marks) — `docs/part_c_findings.md`

Write the recommendation for the regional operations director: (a) the **three fixes in priority order**, each with its estimated minutes saved and the bottleneck pattern or category it addresses, justified from Parts B and C — note where the priority you recommend differs from the pure minutes-saved ranking and why; (b) how to read the full model versus the final model (what the wrong-looking coefficient on riders tells you, and why dropping it is reasonable); (c) the flagged cluster, if any, and what the residual says about the limits of the model; (d) how you would **test the first fix** as a randomised A/B experiment (what is randomised, the control and test groups, the metric, H0 and H1, the alpha), and one caveat that follows from correlation not being causation.

**Acceptance criteria (Part C)**
- Every key and both CSVs are present with the exact header and ordering given, and every value reproduces from your code.
- `docs/part_c_findings.md` answers (a)–(d) with numbers copied from your outputs (or a simple ratio or difference of them, arithmetic shown).

---

## Part D — AI-assisted Insight Assistant, Governance and Story  (25 marks)

*Part D wraps the numbers of Parts A–C in an assistant that can be briefed, checked and trusted, then turns them into a chart specification and an executive memo.*

**The free path.** Use any free-tier chat assistant in a browser (a free ChatGPT, Gemini or Claude account is enough). Do not use a paid plan, an API key, a no-code agent builder that needs an account upgrade, or any tool that uploads personal data. The data in this project is synthetic and contains no personal data, but the habit still applies: **personally identifiable information must never be pasted into a cloud assistant** — state in the guardrails how your assistant would protect it. If you try to start from an agent-builder feature you may only use its free tier; the whole of Part D can be done by pasting your written specification as the first message of an ordinary chat.

### D.1 Agent specification and grounding pack (7 marks) — `agent/agent_spec.md`, `agent/grounding_pack.md`

Specify an assistant for this question: **"Where is Blinkit's 10-minute promise breaking in Mumbai and Bengaluru, and which three fixes should operations make first?"**. In `agent/agent_spec.md` give the five fields every agent builder asks for, each filled in for this assistant: **name**, **description**, **system instructions** (the role, the audience, the output format and the tone), **knowledge** (the files or facts it may use) and **tools** (what it may do — state plainly if the answer is none beyond reading the pasted knowledge). State the assistant's **autonomy level** on the seven-level ladder (chatbot, co-pilot and the levels above) and why that level is right for this decision.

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

Write a memo of **at most 300 words** for Blinkit's regional operations director. Tell it as a story with three beats: the **problem** (the decision and why it matters), the **challenge** (what makes the answer hard — name the data problem and the statistical caution that matter here), and the **resolution** (your recommendation, with at least three numbers taken from your outputs, the one caveat that could change it, and the next step with an owner and a date). Money in INR; no hype words; where the data cannot show a cause, write "cause unknown".

**Acceptance criteria (Part D)**
- `agent/agent_spec.md` has all five fields, the autonomy level with a reason, and the guardrails; `agent/grounding_pack.md` has at least eight sourced facts and at least four decision guidelines.
- `agent/baseline_run.md` and `agent/run_1.md` each show the exact message sent and the verbatim reply, and the two runs differ in the way a missing grounding pack would explain.
- `agent/verification_log.md` checks at least five claims against named files and values, states at least two defects (or a precise account of the tests that found none), and gives the three-sentence comparison.
- `docs/chart_spec.md` specifies three charts with type-and-rule, axes and units, baseline statement, colour use and the table of values, plus the dashboard paragraph.
- `docs/executive_memo.md` is within 300 words, follows problem–challenge–resolution, quotes at least three numbers that agree with your outputs, and names a caveat, an owner and a date.

## Submission

Submit **one link**: your public GitHub repository, with all work on the `main` branch and the link pointing to that branch. It must contain every file named in the layout above. Do not submit separate links or files per Part, and do not attach any image, screenshot, slide deck, video, audio or PDF. This one link is the whole deliverable: any other link placed inside it will not be opened or graded.
