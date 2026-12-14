# Swiggy Restaurant Catalog Decision Pack — Which Cuisines and Price Tiers Drive Orders, and Which Three Cuisines Deserve More Catalog Investment

**Domain:** Online food delivery (Swiggy) · **Program:** Business Analytics with Gen & Agentic AI, BITSoM · **Total marks:** 100 · **One deliverable:** a single public GitHub repository (one branch, `main`)

> **This is one of three alternative project briefs.** The three share the same structure, the same four Parts and the same marking scheme; they differ only in the business setting and the data. Work on **one** of them.

## Scenario

You have joined the category team at **Swiggy** as a junior analyst. The team manages the restaurant catalog: which restaurants are listed, which cuisines are featured and where new restaurants are onboarded. Three questions are open and nobody has a defensible answer to any of them:

1. **Can the extract be trusted?** The restaurant listing extract arrives with duplicate rows, blank ratings, inconsistent city and cuisine spellings, impossible values and rows from cities that are out of scope. Before any decision, the team needs a documented, reproducible clean-up and a KPI tree that says which numbers matter and who owns them.
2. **Which cuisines and which price tiers drive the highest order volume across the Tier-1 cities?** A manager claims that premium restaurants are where the volume is; another says that two cuisines that look equally popular are in fact equal. Both claims must be tested, not believed.
3. **Which three cuisines deserve more catalog investment?** Total orders favour cuisines that simply have many restaurants. The category lead wants a score that rewards demand per restaurant and customer rating and that does not reward cuisines that are already crowded — and wants to know how much the answer depends on the weights chosen.

You will answer this in **one connected repository, a Decision Pack**. Part A builds the clean data foundation, a KPI tree and a data dictionary that every later Part uses. Part B diagnoses where order volume sits — by cuisine, by price tier and by cuisine-and-price cell — and tests two claims with a hypothesis test. Part C scores the twelve cuisines with a pinned formula, tests how stable the top three are when the weights change, and writes the recommendation. Part D turns the pack into a governed AI-assisted insight assistant (a written agent specification, two runs in a free chat assistant, and a verification log that catches what the assistant gets wrong) and closes with a chart specification and an executive memo. Later Parts reuse the cleaned data and the numbers of earlier Parts; no Part may quote a number it did not compute itself or receive from an earlier Part, except the constants this brief prints.

> **The data is synthetic.** Swiggy's real records are never used and nothing here reflects its actual restaurants, ratings, order volumes or policies. Every row comes from the generator script below. The company is only the setting for the decisions.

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
│   ├── part_b_cuisine_table.csv  part_b_tier_table.csv  part_b_cell_table.csv
│   └── part_c_scores.csv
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

Commit the script below verbatim as `generate_data.py` and run it once (`python3 generate_data.py`). It writes the raw CSV file(s) into a `data/` folder. It also contains the Tier-2 cities that are out of scope for this analysis, and every defect described in Part A.

```python
import csv
import os
import random

rng = random.Random(3030)
os.makedirs("data", exist_ok=True)

TIER1 = ["Mumbai", "Delhi", "Bengaluru", "Hyderabad", "Chennai", "Kolkata", "Pune", "Ahmedabad"]
TIER2 = ["Jaipur", "Lucknow", "Indore", "Kochi"]
CITY_SIZE = {"Mumbai": 1.5, "Delhi": 1.5, "Bengaluru": 1.4, "Hyderabad": 1.1, "Chennai": 1.0,
             "Kolkata": 0.9, "Pune": 0.9, "Ahmedabad": 0.7, "Jaipur": 0.5, "Lucknow": 0.5,
             "Indore": 0.4, "Kochi": 0.4}

# cuisine: (monthly orders per restaurant at the baseline, share of listings, mean price for two, mean rating)
CUISINES = {
    "North Indian": (520, 0.16, 520, 4.0),
    "Biryani":      (610, 0.09, 430, 4.1),
    "South Indian": (430, 0.10, 260, 4.2),
    "Chinese":      (400, 0.11, 380, 3.9),
    "Fast Food":    (480, 0.12, 300, 3.8),
    "Pizza":        (350, 0.07, 560, 4.0),
    "Desserts":     (220, 0.07, 330, 4.5),
    "Healthy Bowls": (150, 0.04, 720, 4.3),
    "Street Food":  (300, 0.06, 190, 4.0),
    "Continental":  (160, 0.05, 1050, 4.1),
    "Mughlai":      (330, 0.06, 640, 4.2),
    "Bakery":       (240, 0.07, 240, 4.4),
}
names_a = ["Spice", "Royal", "Tasty", "Urban", "Golden", "Little", "Grand", "Fresh", "Desi", "Classic",
           "Happy", "Silver", "Flavour", "Hungry", "Cafe", "Magic"]
names_b = ["Kitchen", "Bites", "Corner", "House", "Junction", "Palace", "Hub", "Table", "Plate", "Darbar"]

def price_tier_effect(cuisine, price):
    # each cuisine has a price sweet spot; demand falls away from it
    sweet = CUISINES[cuisine][2]
    gap = abs(price - sweet) / sweet
    return max(0.35, 1.0 - 0.55 * gap)

rows = []
rid = 1
for _ in range(1500):
    city = rng.choices(list(CITY_SIZE), weights=[CITY_SIZE[c] for c in CITY_SIZE], k=1)[0]
    cuisine = rng.choices(list(CUISINES), weights=[v[1] for v in CUISINES.values()], k=1)[0]
    base, share, mean_price, mean_rating = CUISINES[cuisine]
    price = int(round(max(80, rng.gauss(mean_price, mean_price * 0.35)) / 10.0) * 10)
    rating = round(min(5.0, max(2.5, rng.gauss(mean_rating, 0.35))), 1)
    rating_count = int(max(5, rng.gauss(900, 500)))
    chain = "Yes" if rng.random() < 0.22 else "No"
    mult = CITY_SIZE[city] * price_tier_effect(cuisine, price) * (0.7 + 0.12 * rating)
    orders = int(max(5, base * mult * rng.lognormvariate(0, 0.30) / 1.3))
    name = f"{rng.choice(names_a)} {rng.choice(names_b)} {rid}"
    rows.append([rid, name, city, cuisine, price, rating, rating_count, orders, chain])
    rid += 1

# Tier-2 cities are included in the extract but are out of scope for the analysis
for _ in range(120):
    city = rng.choice(TIER2)
    cuisine = rng.choices(list(CUISINES), weights=[v[1] for v in CUISINES.values()], k=1)[0]
    base, share, mean_price, mean_rating = CUISINES[cuisine]
    price = int(round(max(80, rng.gauss(mean_price, mean_price * 0.35)) / 10.0) * 10)
    rating = round(min(5.0, max(2.5, rng.gauss(mean_rating, 0.35))), 1)
    mult = CITY_SIZE[city] * price_tier_effect(cuisine, price) * (0.7 + 0.12 * rating)
    orders = int(max(5, base * mult * rng.lognormvariate(0, 0.30) / 1.3))
    name = f"{rng.choice(names_a)} {rng.choice(names_b)} {rid}"
    rows.append([rid, name, city, cuisine, price, rating, int(max(5, rng.gauss(500, 300))), orders,
                 "Yes" if rng.random() < 0.2 else "No"])
    rid += 1

# ---- plant the defects (after the clean values exist) ----
city_variants = {"Bengaluru": ["Bangalore", "bengaluru", "Bengaluru "], "Delhi": ["New Delhi", "delhi", "DELHI"],
                 "Mumbai": ["Bombay", "mumbai "], "Kolkata": ["Calcutta", "kolkata"], "Chennai": ["chennai", "Madras"]}
cuisine_variants = {"North Indian": ["north indian", "North-Indian", "North Indian "],
                    "Fast Food": ["fast food", "Fastfood"], "South Indian": ["south indian", "South-Indian"],
                    "Healthy Bowls": ["healthy bowls", "Healthy-Bowls"]}
for r in rows:
    if r[2] in city_variants and rng.random() < 0.10:
        r[2] = rng.choice(city_variants[r[2]])
    if r[3] in cuisine_variants and rng.random() < 0.12:
        r[3] = rng.choice(cuisine_variants[r[3]])
    if rng.random() < 0.06:
        r[5] = ""                       # blank rating
    if r[4] >= 400 and rng.random() < 0.025:
        r[4] = r[4] * 10                # price typed with an extra zero
    if rng.random() < 0.006:
        r[5] = 45                       # rating typed without the decimal point
    if rng.random() < 0.008:
        r[7] = -r[7]                    # negative order count
    if rng.random() < 0.05:
        r[8] = rng.choice(["yes", "Y"]) if r[8] == "Yes" else rng.choice(["no", "N"])

dups = rng.sample(range(len(rows)), 45)
for i in dups:
    rows.append(list(rows[i]))
rng.shuffle(rows)

with open("data/restaurants_raw.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["restaurant_id", "restaurant_name", "city", "cuisine", "price_for_two", "rating",
                "rating_count", "monthly_orders", "is_chain"])
    w.writerows(rows)
print("data/restaurants_raw.csv written:", len(rows), "rows")
```

**`data/restaurants_raw.csv`** — 9 columns, one row per restaurant listing:

| Column | Meaning |
|---|---|
| `restaurant_id` | Listing number |
| `restaurant_name` | Name of the restaurant |
| `city` | City of the listing (spelled inconsistently) |
| `cuisine` | Main cuisine (spelled inconsistently) |
| `price_for_two` | Typical price for two people, in INR |
| `rating` | Average customer rating, 0 to 5 (some blank, some impossible) |
| `rating_count` | Number of ratings behind `rating` |
| `monthly_orders` | Orders received in one month |
| `is_chain` | Whether the restaurant belongs to a chain (`Yes`/`No` in several spellings) |

**Fingerprint.** After running the script, print these lines from your own code (write them into `outputs/fingerprint.txt` and the README); they must match exactly, otherwise your data is not the reference data:

```
restaurants_raw.csv rows = 1665
sum of monthly_orders = 538485
sum of price_for_two = 800700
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

1. **Duplicates.** Drop exact duplicate rows with `drop_exact_duplicates`, keeping the first occurrence. Count them before dropping. The row order of the file is kept; never sort the table before the analysis needs it.
2. **Count the defects.** After dropping duplicates, count: the blank `rating` cells; the impossible values — `rating > 5`, `price_for_two > 3000` and `monthly_orders < 0`; and the number of distinct non-blank spellings in `city` and in `cuisine` (use `count_distinct` on the column as it stands: every different raw string counts, including differences of case and of leading or trailing spaces).
3. **Standardise the text** with `df['col'].map(function)` and a plain `def` function. `city`: strip spaces and lower-case the text, then apply the synonyms `bangalore` → `Bengaluru`, `new delhi` → `Delhi`, `bombay` → `Mumbai`, `calcutta` → `Kolkata`, `madras` → `Chennai`; any other value is written with `.title()`. `cuisine`: strip spaces, lower-case, replace `-` by a space, turn `fastfood` into `fast food`, then `.title()`. `is_chain`: after stripping and lower-casing, `yes` and `y` become 1, anything else 0. After this step there must be exactly 12 distinct cities and 12 distinct cuisines.
4. **Impossible values.** Replace each impossible value with the **median of the valid values of that column** (valid means `rating <= 5`, `price_for_two <= 3000`, `monthly_orders >= 0`; blank cells are ignored), computed on the de-duplicated table (all cities) **before** replacing anything.
5. **Blank ratings.** Fill each blank `rating` with the **mean of the non-blank ratings**, computed after step 4 and before filling.
6. **Scope.** Keep only the eight Tier-1 cities `Mumbai`, `Delhi`, `Bengaluru`, `Hyderabad`, `Chennai`, `Kolkata`, `Pune`, `Ahmedabad`. Rows of the other four cities are Tier-2 and out of scope. Everything after this step uses only the Tier-1 rows.
7. **Price tier.** Add `price_tier` from the cleaned `price_for_two`: `Budget` below 300, `Mid` from 300 to 599, `Premium` from 600 to 999, `Luxe` 1000 or more.

`outputs/part_a_results.txt` must contain exactly these keys, in this order:

```
raw_rows
duplicate_rows
rows_after_dedupe
blank_rating
impossible_rating
impossible_price
negative_orders
distinct_city_spellings_before
distinct_cuisine_spellings_before
distinct_city_after
distinct_cuisine_after
median_valid_rating
median_valid_price
median_valid_orders
mean_rating_observed
tier1_rows
tier2_rows_excluded
chain_restaurants
tier_Budget
tier_Mid
tier_Premium
tier_Luxe
total_monthly_orders
mean_monthly_orders
mean_rating_clean
```

Key definitions that are not obvious: all counts in step 2 are taken after dropping duplicates and before any replacement. `distinct_*_after` counts the distinct values after step 3. `mean_rating_observed` is the mean used for filling in step 5. `tier1_rows` and `tier2_rows_excluded` split the de-duplicated rows. `chain_restaurants` is the number of Tier-1 rows with `is_chain` equal to 1. `tier_<name>` count Tier-1 rows. `total_monthly_orders`, `mean_monthly_orders` and `mean_rating_clean` are the sum of `monthly_orders`, the mean of `monthly_orders` and the mean of `rating` over the Tier-1 rows after all cleaning. `duplicate_rows` is `raw_rows` minus `rows_after_dedupe` (the number of rows removed, not the number of rows that have a twin).

**Acceptance criteria**
- The fingerprint lines match exactly (in `outputs/fingerprint.txt` and the README).
- Every key above is present and every value reproduces from your code.
- The README states, in one sentence per rule, why each pinned rule is reasonable (for example why a duplicate is dropped but a blank is kept and filled) and notes which values (medians, means) were computed before they were used to replace anything.

### A.2 KPI tree (7 marks) — `docs/kpi_tree.md`

Write a KPI tree for the **North Star “monthly orders across Tier-1 listings” (`total_monthly_orders`)**. The tree must be plain Markdown (an indented list or a table), not an uploaded picture, and must contain:

1. The North Star with its value (from your results files).
2. **Influencing metrics** (at least three) that move the North Star, each with its exact formula or column and its value from your own results files in `outputs/`, and one sentence saying how it moves the North Star. The tree must make clear that the North Star is the number of listed restaurants times the average orders per restaurant (`tier1_rows × mean_monthly_orders`), and give the arithmetic; because the two printed factors are rounded to 4 decimals, the only difference from the North Star is rounding.
3. **At least three guardrails** — metrics that must not be harmed while the North Star is pushed — with their current values (a ratio of printed keys is fine, with the arithmetic shown); the guardrails must include `mean_rating_clean`, the chain share (`chain_restaurants / tier1_rows`) and the blank-rating share (`blank_rating / rows_after_dedupe`, over all de-duplicated rows of all cities), and each must carry one sentence on how pushing the North Star could damage it.
4. For every metric in the tree: the **owning team** (a role; one owner per metric) that can actually move it.
5. One sentence stating whether the tree describes what happened, what will happen or what should be done (descriptive, predictive or prescriptive), and what Part C adds to that.

### A.3 Data dictionary (6 marks) — `docs/data_dictionary.md`

A Markdown table with one row for **each column of the raw file(s)** (9 rows). Columns: table, column, meaning, unit or allowed values, owning team, and **data-quality risk**. The risk text must be specific to this data: for every column that carries a planted defect (`city`, `cuisine`, `price_for_two`, `rating`, `monthly_orders`, `is_chain` — for `is_chain` count, in your own code, the de-duplicated rows whose value is anything other than exactly `Yes` or `No`) name the defect and its count from your Part A results; for the remaining columns state one concrete risk of using them in this analysis.

---

## Part B — Diagnose and Test  (25 marks)

*Part B uses the cleaned Tier-1 table from Part A.*

### B.1 Where the orders are (11 marks)

Write `code/part_b.py`. It rebuilds the cleaned Tier-1 table (import it from your Part A code or repeat the steps) and writes `outputs/part_b_results.txt` and three tables. Aggregate with `groupby` on **one column at a time**, and build the combined key for the third table as a derived column `cell = cuisine + ' | ' + price_tier` (space, pipe, space).

- `outputs/part_b_cuisine_table.csv` — header `cuisine,restaurants,total_orders,mean_orders,mean_rating`; one row per cuisine; `restaurants` is the count of rows, `total_orders` the sum of `monthly_orders`, `mean_orders` its mean, `mean_rating` the mean of `rating`; sorted by `total_orders` descending.
- `outputs/part_b_tier_table.csv` — header `price_tier,restaurants,total_orders,mean_orders`; one row per price tier; sorted by `mean_orders` descending.
- `outputs/part_b_cell_table.csv` — header `cell,restaurants,mean_orders`; keep only cells with **at least 10 restaurants**; sorted by `mean_orders` descending.

`outputs/part_b_results.txt` keys, in this order (the first part of this list comes from B.1, the rest from B.2). The cuisine table is sorted by `total_orders`; for `top_cuisine_by_mean_orders` and `top_cuisine_mean_orders` sort a copy by `mean_orders` descending:

```
top_cuisine_by_total_orders
top_cuisine_total_orders
top_cuisine_by_mean_orders
top_cuisine_mean_orders
top_price_tier_by_mean_orders
mean_orders_Budget
mean_orders_Mid
mean_orders_Premium
mean_orders_Luxe
cells_with_10_or_more
best_cell
best_cell_mean_orders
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

### B.2 Two claims, tested (8 marks)

Use `welch_test(a, b)` from `helpers.py`; it tests **H0: mean(a) ≥ mean(b)** against **H1: mean(a) < mean(b)**, one-tailed, and returns `(mean_a, mean_b, t, df, p_one_tail)`. Use the significance level **alpha = 0.05** and write `test<N>_reject_h0` as `yes` when `p_one_tail < 0.05`, otherwise `no`.

- **Test 1 — "premium restaurants are where the volume is".** `a` = the `monthly_orders` of the `Premium`-tier restaurants, `b` = those of the `Mid`-tier restaurants (H1: Premium restaurants receive fewer orders on average than Mid-tier ones).
- **Test 2 — "Pizza and Mughlai are equally popular".** `a` = the `monthly_orders` of `Pizza` restaurants, `b` = those of `Mughlai` restaurants (H1: Pizza restaurants receive fewer orders on average).

### B.3 Findings in words (6 marks) — `docs/part_b_findings.md`

Answer in plain sentences, quoting numbers from your own outputs: (a) which cuisine is first by total orders and which by mean orders per restaurant, and in one sentence why the two differ; (b) which price tier leads and which cuisine-and-price cell is best; (c) for Test 1: H0, H1, the p-value, your decision at alpha 0.05, and what a **Type I error** would mean in this business; (d) for Test 2: your decision, why failing to reject H0 is **not proof that Pizza does at least as well as Mughlai, nor that the two cuisines are equal**, and what a **Type II error** would mean here; (e) one sentence naming a **lurking variable** that could explain the price-tier pattern without price causing it — the data shows correlation, not causation.

**Acceptance criteria (Part B)**
- Every key and every CSV is present with the exact header, ordering and filter given, and every value reproduces from your code.
- `docs/part_b_findings.md` answers (a)–(e), states H0, H1 and alpha explicitly, and quotes only numbers that appear in your outputs or that are a simple ratio or difference of them with the arithmetic shown.

---

## Part C — Score and Decide  (25 marks)

*Part C uses the cuisine table from Part B. The scoring method is spelled out here in full; follow it exactly.*

### C.1 The investment score (11 marks)

Write `code/part_c.py`. From the 12 rows of the cuisine table, standardise each of three columns across the 12 cuisines (work from the full-precision cuisine table in memory, not from the rounded CSV) with the z-score `z = (value − mean of the column) / standard deviation of the column`, using the `mean()` and `std()` of that column (pandas `std()` as it is, no arguments). Then compute, for every cuisine:

`score = 0.50 × z_mean_orders + 0.30 × z_mean_rating − 0.20 × z_restaurants`

The minus sign is deliberate: a cuisine that already has many restaurants has less headroom for new listings, so a higher restaurant count must lower the score. Sort by `score` descending (`sort_values`) and write `outputs/part_c_scores.csv` with header `cuisine,z_mean_orders,z_mean_rating,z_restaurants,score` and 12 rows. The three top rows are your **three picks**.

### C.2 How stable are the picks? (8 marks)

Recompute the score with three alternative weight sets, each as `(w_mean_orders, w_mean_rating, w_restaurants)`:

| Set | `w_mean_orders` | `w_mean_rating` | `w_restaurants` |
|---|---|---|---|
| `demand` | 0.70 | 0.20 | −0.10 |
| `quality` | 0.30 | 0.50 | −0.20 |
| `headroom` | 0.40 | 0.20 | −0.40 |

For each set record the top three cuisines in rank order, joined as `A; B; C`. A pick is **stable** when it is in your base top three **and** in the top three of all three alternative sets. In C.3 you will say what a pick that is *not* stable means for the decision.

`outputs/part_c_results.txt` keys, in this order:

```
pick_1
pick_2
pick_3
pick_1_score
pick_2_score
pick_3_score
top3_demand
top3_quality
top3_headroom
stable_in_all_four
count_stable_in_all_four
```

`stable_in_all_four` lists the stable picks in base-rank order joined as `A; B`, or `none`.

### C.3 The recommendation (6 marks) — `docs/part_c_findings.md`

Write the recommendation for the category lead: (a) the three cuisines you recommend for more catalog investment, each with its `mean_orders`, `mean_rating`, `restaurants` and `score` from your outputs; (b) which picks are stable under the three alternative weight sets and which are not, and what you would do about a pick that is not stable (for example treat it as conditional); (c) one sentence on the gap between the third and fourth cuisine in your base ranking and what it implies; (d) one caveat that follows from correlation not being causation, and one limitation of the data (it is a single monthly snapshot of listings).

**Acceptance criteria (Part C)**
- `part_c_scores.csv` has the exact header, 12 rows and the ordering given; every key reproduces from your code.
- `docs/part_c_findings.md` answers (a)–(d) with numbers copied from your outputs (or a simple ratio or difference of them, arithmetic shown).

---

## Part D — AI-assisted Insight Assistant, Governance and Story  (25 marks)

*Part D wraps the numbers of Parts A–C in an assistant that can be briefed, checked and trusted, then turns them into a chart specification and an executive memo.*

**The free path.** Use any free-tier chat assistant in a browser (a free ChatGPT, Gemini or Claude account is enough). Do not use a paid plan, an API key, a no-code agent builder that needs an account upgrade, or any tool that uploads personal data. The data in this project is synthetic and contains no personal data, but the habit still applies: **personally identifiable information must never be pasted into a cloud assistant** — state in the guardrails how your assistant would protect it. If you try to start from an agent-builder feature you may only use its free tier; the whole of Part D can be done by pasting your written specification as the first message of an ordinary chat.

### D.1 Agent specification and grounding pack (7 marks) — `agent/agent_spec.md`, `agent/grounding_pack.md`

Specify an assistant for this question: **"Which three cuisines should Swiggy's category team invest in next, and how sure are we?"**. In `agent/agent_spec.md` give the five fields every agent builder asks for, each filled in for this assistant: **name**, **description**, **system instructions** (the role, the audience, the output format and the tone), **knowledge** (the files or facts it may use) and **tools** (what it may do — state plainly if the answer is none beyond reading the pasted knowledge). State the assistant's **autonomy level** on the seven-level ladder (chatbot, co-pilot and the levels above) and why that level is right for this decision.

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

Write a memo of **at most 300 words** for Swiggy's category lead. Tell it as a story with three beats: the **problem** (the decision and why it matters), the **challenge** (what makes the answer hard — name the data problem and the statistical caution that matter here), and the **resolution** (your recommendation, with at least three numbers taken from your outputs, the one caveat that could change it, and the next step with an owner and a date). Money in INR; no hype words; where the data cannot show a cause, write "cause unknown".

**Acceptance criteria (Part D)**
- `agent/agent_spec.md` has all five fields, the autonomy level with a reason, and the guardrails; `agent/grounding_pack.md` has at least eight sourced facts and at least four decision guidelines.
- `agent/baseline_run.md` and `agent/run_1.md` each show the exact message sent and the verbatim reply, and the two runs differ in the way a missing grounding pack would explain.
- `agent/verification_log.md` checks at least five claims against named files and values, states at least two defects (or a precise account of the tests that found none), and gives the three-sentence comparison.
- `docs/chart_spec.md` specifies three charts with type-and-rule, axes and units, baseline statement, colour use and the table of values, plus the dashboard paragraph.
- `docs/executive_memo.md` is within 300 words, follows problem–challenge–resolution, quotes at least three numbers that agree with your outputs, and names a caveat, an owner and a date.

## Submission

Submit **one link**: your public GitHub repository, with all work on the `main` branch and the link pointing to that branch. It must contain every file named in the layout above. Do not submit separate links or files per Part, and do not attach any image, screenshot, slide deck, video, audio or PDF. This one link is the whole deliverable: any other link placed inside it will not be opened or graded.
