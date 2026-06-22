**"10-Week Industrial Data Analytics & ML Bootcamp (Self-Designed)"**

**A Complete 10-Week Intensive Training Program Covering Python, ML, SQL, BI, Deployment, and System Design.**

This self-designed 10-week bootcamp represents a complete training path toward strong intermediate Data Analyst / Applied Data Scientist level. The program combines technical depth, practical ML, deployment, BI, decision theory, and system design. Every week includes structured theory, hands-on practice, interview preparation, and portfolio artifacts.

# Contents {#contents .TOC-Heading}

[Week 0 -- Python Reset Week [2](#week-0-python-reset-week)](#week-0-python-reset-week)

[Week 1 --- Pandas Mastery Week [9](#week-1-pandas-mastery-week)](#week-1-pandas-mastery-week)

[Week 2 --- SQL Senior Week [14](#week-2-sql-senior-week)](#week-2-sql-senior-week)

[Week 3 --- Statistics & ML Core [22](#week-3-statistics-ml-core)](#week-3-statistics-ml-core)

[Week 4 --- Feature Engineering & Explainable AI (XAI) [31](#week-4-feature-engineering-explainable-ai-xai)](#week-4-feature-engineering-explainable-ai-xai)

[Week 5 --- Deployment & CI/CD [42](#week-5-deployment-cicd)](#week-5-deployment-cicd)

[Week 6 --- Excel, Tableau & Business Analytics [52](#week-6-excel-tableau-business-analytics)](#week-6-excel-tableau-business-analytics)

[Week 7 --- Decision Theory & Business Thinking [60](#week-7-decision-theory-business-thinking)](#week-7-decision-theory-business-thinking)

[Week 8 --- System Design & Interview Mode [70](#week-8-system-design-interview-mode)](#week-8-system-design-interview-mode)

[Week 9 --- Executive Communication, Project Presentation & Analytical Storytelling [85](#_Toc232949722)](#_Toc232949722)

[⭐ Integrated Summary --- How the 10-Week Bootcamp Powers All 8 Portfolio Projects [96](#integrated-summary-how-the-10-week-bootcamp-powers-all-8-portfolio-projects)](#integrated-summary-how-the-10-week-bootcamp-powers-all-8-portfolio-projects)

**Artur Melnyk --- 2025**

# Week 0 -- Python Reset Week {#week-0-python-reset-week}

**7 days × 8 hours --- Intensive Foundations for the 10-Week Program**

**Objective**\
Before starting the main 9-week track, I dedicated an entire week to a structured "Python reset" focused on:

- Re-activating core Python skills without relying on Google or notes

- Rebuilding fluency with data structures, functions, modules and error handling

- Refreshing NumPy and basic Pandas to a level suitable for EDA and introductory ML

- Delivering several small, end-to-end notebooks: from raw data to a simple model

By the end of Week 0, I was able to write idiomatic Python, use NumPy and Pandas confidently, and build small analytical pipelines independently.

------------------------------------------------------------------------

**Curriculum & Practice Structure**

**Day 1 -- Python Syntax, Data Types, Control Flow**

I refreshed the core building blocks of Python:

- **Topics covered**

  - Variables and core types: str, int, float, list, dict, set, tuple

  - Conditionals: if / elif / else

  - Loops: for, while

  - Basic error patterns and operator behavior

  - List comprehensions, enumerate, zip, argument unpacking

- **Guided learning**

  - DataCamp: *Introduction to Python* (first chapters) with focused practice on lists, dictionaries, slicing, loops

  - 365 Data Science: Python basics (variables, types, control flow, functions)

- **Hands-on practice (20+ exercises)**

  - Data structures: tuple unpacking, nested lists, customer dictionaries, de-duplicating with sets

  - Conditionals: range checks, numeric classification, compound conditions

  - Loops: squares up to 100, sum of even numbers, flattening nested lists, counting occurrences

  - Strings: email normalization, word counting, reversing strings, case-insensitive comparisons

  - Comprehensions: filtering, type conversion, generating lists, Cartesian pairs, simple matrix creation

- **Mini-project** -- *Text Cleaner*

  - Implemented a function that trims whitespace, lowercases text, strips punctuation and returns a clean token list.

- **Artifact**: day01_python_basics.ipynb

------------------------------------------------------------------------

**Day 2 -- Functions, Error Handling, Modules**

The second day focused on writing robust, reusable code:

- **Topics covered**

  - Function design: parameters, return values, defaults

  - \*args / \*\*kwargs for flexible interfaces

  - map, filter, lambda for functional-style transformations

  - Basic exception handling (try/except)

  - Simple module structure and imports

- **Practice highlights**

  - Implemented functions for:

    - mean calculation

    - list normalization

    - conditional filtering

    - string transformations

  - Used lambda to sort by string length and tuple elements

  - Applied map/filter to cast values and remove negatives

  - Wrote guarded code with try/except for safe division, ValueError and KeyError handling

  - Built utility patterns with \*args / \*\*kwargs (e.g. flexible "sum everything" and config builders)

  - Created a custom module utils.py, imported it from another file and used its functions.

- **Mini-project** -- *Password Strength Checker*

  - Developed a small utility that validates password length, presence of digits and special characters, and handles invalid input gracefully.

- **Artifact**: day02_functions_and_errors.ipynb

------------------------------------------------------------------------

**Day 3 -- Collections, File I/O, Project Skeleton**

This day connected Python basics to real data and simple project structure:

- **Collections**

  - collections.Counter for word counts and top-N frequency analysis

  - defaultdict(list) for grouping logs by key

  - deque for simple queue / rolling buffers

- **File I/O**

  - Reading raw text and CSV files

  - Writing JSON output

  - Cleaning and parsing log-like text data

- **Mini project structure**

  - Created a minimal, but realistic layout:

  - project/

  - data/

  - src/

  - utils.py

  - io_tools.py

  - main.py

  - Separated concerns into utils and io_tools, and orchestrated them from main.py.

- **Mini-project** -- *Log Aggregator*

  - Aggregated multiple log files, cleaned raw lines and computed basic statistics.

- **Artifact**: day03_collections_io.ipynb

------------------------------------------------------------------------

**Day 4 -- NumPy Core**

Day 4 brought the focus to numerical computing:

- **Topics covered**

  - Array creation and manipulation (1D, 2D and higher)

  - reshape, transpose, flatten

  - Boolean indexing, slicing, advanced indexing

  - Vectorized operations and basic linear algebra

  - Broadcasting for efficient normalization and scaling

  - Random number generation with reproducible seeds

- **Practical work**

  - Built arrays of different shapes and transformed them between 1D/2D forms

  - Used boolean masks and advanced indexing to filter and transform subsets

  - Performed vectorized arithmetic, matrix operations and normalization steps

  - Standardized arrays using broadcasting

  - Generated synthetic data with random.uniform and random.normal and controlled randomness via seed.

- **Mini-project** -- *Random Statistics Generator*

  - Created a 1000×50 matrix, computed means and standard deviations along axes, filtered values by thresholds and calculated correlations.

- **Artifact**: day04_numpy_mastery.ipynb

------------------------------------------------------------------------

**Day 5 -- Pandas Reset**

The fifth day refreshed Pandas as the primary data analysis tool:

- **Topics covered**

  - Data loading, inspection and type handling

  - Missing value treatment and duplicate handling

  - groupby with agg, transform, apply and multi-index

  - Different merge patterns (one-to-one, many-to-one, many-to-many) with validate=

  - Reshaping with pivot_table, melt, stack / unstack

- **Hands-on work**

  - Loaded CSV datasets and explored them with info() and describe()

  - Converted column types, handled missing values and duplicates

  - Aggregated metrics by groups, applied custom functions and created derived columns

  - Joined multiple tables using safe merge patterns and validation

  - Reshaped data between wide and long formats and built simple multi-index views.

- **Mini-project** -- *Tiny EDA Notebook*

  - Performed a compact end-to-end EDA on a new dataset: basic cleaning, descriptive statistics and identification of obvious data issues.

- **Artifact**: day05_pandas_reset.ipynb

------------------------------------------------------------------------

**Day 6 -- Mini Projects Day & First ML Model**

The sixth day tied the week together into small end-to-end pipelines:

- **Dataset selection**

  - Chose one or more standard tabular datasets (e.g. Titanic, Iris, or a small churn dataset).

- **Mini-project 1 -- Data Cleaning**

  - Loaded the dataset

  - Handled missing values

  - Fixed data types

  - Detected and treated outliers and duplicates

**Artifact**: cleaning_complete.ipynb

- **Mini-project 2 -- Exploratory Data Analysis (EDA)**

  - Built histograms and bar charts

  - Explored correlations

  - Compared distributions across groups

**Artifact**: eda_complete.ipynb

- **Mini-project 3 -- Simple ML Pipeline**

  - Split data into train/test

  - Trained a Logistic Regression model

  - Evaluated it using accuracy, precision, recall, confusion matrix and ROC-AUC

  - Wrote a short interpretation: what the model predicts, which metric matters most in the given context, and which features are most influential.

**Artifact**: simple_ml_model.ipynb

------------------------------------------------------------------------

**Day 7 -- Consolidation, Self-Assessment & Organization**

The final day ensured that everything was consolidated and reproducible:

- **Skills checkpoint (no Google, no notes)**

  - Wrote functions and string/list processing routines from scratch

  - Loaded CSVs and performed groupby, merge, pivot in Pandas

  - Computed mean / std in NumPy

  - Solved 10 Python, 10 NumPy and 10 Pandas tasks end-to-end without external help

- **Summary document** -- *My Python Skills Report*

  - Produced python_reset_summary.md describing:

    - What was refreshed

    - Stronger vs weaker areas

    - Where to improve speed and fluency

    - Small code examples illustrating the current level

- **Repository hygiene**

  - Organized all artifacts under a clear structure:

  - week0/

  - notebooks/

  - projects/

  - summary/

------------------------------------------------------------------------

**Week 0 -- Outcome**

By the end of Week 0, I was back to writing Python "on autopilot" for day-to-day analytics:

- Confident with core syntax, control flow and idiomatic constructs

- Comfortable designing and debugging functions, handling errors and structuring small projects into modules

- Able to use collections, file I/O and simple project layouts to work with real data

- Proficient enough in NumPy to support ML and numerical EDA

- Refreshed in Pandas to the level required for the upcoming **Pandas Mastery Week** (groupby, merge, reshape)

- Capable of building a small, but complete pipeline from raw data → cleaning → EDA → a baseline ML model

Week 0 serves as the technical foundation for the remaining 9-week training block documented in the rest of the **About Me** project.

# 

# Week 1 --- Pandas Mastery Week {#week-1-pandas-mastery-week}

**6 days × 7 hours**

In Week 1 I focused on pushing my Pandas skills from "confident user" to a **structured, almost data-engineering level workflow**. The goal was not just to know individual methods, but to reliably build **end-to-end analytical pipelines**: quality checks → transformations → EDA → time-based analysis → clear, reproducible notebooks.

------------------------------------------------------------------------

**By the end of Week 1, I:**

**1. Use Pandas at a strong intermediate / near top-10% level**

I can now:

- Write **idiomatic Pandas code** (method chaining, .assign, clean column naming, minimal intermediate variables).

- Combine groupby + merge + reshape + time-based operations into a single, readable pipeline.

- Think about a DataFrame not as an isolated table, but as a **step in a data pipeline**: raw → cleaned → enriched → analytics-ready.

------------------------------------------------------------------------

**2. Mastered groupby beyond simple .mean()**

I moved from basic aggregations to **full control over grouped computations**:

- Use agg, transform, apply, filter and multi-level groupby on real business-like data (customers, orders, categories).

- Build rich aggregations: mean, median, quantile, nunique, plus **custom functions** for more advanced metrics.

- Apply group-level logic such as:

  - filtering groups (e.g. "keep only groups with N \> 10"),

  - normalizing values *within* each group (group-wise z-scores),

  - ranking customers/products inside each segment,

  - generating small per-group statistical summaries with groupby().apply(custom_func).

- Treat groupby not only as a reporting tool, but as a **feature-engineering engine** for later ML steps.

**Artifacts:**

- day01_groupby_mastery.ipynb

- Mini-project **"Customer Behavior Analyzer"**: grouping by customer_id, computing behaviour metrics, ranking customers, and building a "Top 20 customers" table for analytics / reporting.

------------------------------------------------------------------------

**3. Learned to treat merge/join as a controlled, auditable operation (not "just glue tables")**

I practice joins the way a DWH/analytics engineer would:

- Perform **one-to-one, many-to-one, many-to-many** joins, including joins on **multiple keys** and on **index**.

- Use validate=\'one_to_one\' / validate=\'one_to_many\' to catch incorrect relationships early instead of discovering broken data later.

- Add indicator=True to inspect left_only / right_only / both and detect **orphaned rows** or missing keys.

- Implement:

  - **anti-joins** (left-anti) to find rows that don't match,

  - **left-semi joins** (keep only matching keys),

  - pre-merge checks for duplicates and row counts as **sanity checks**.

- Assemble a **final analytic dataset** from several logical tables (e.g. customers, orders, products) in a way that mirrors data-warehouse practice.

**Artifacts:**

- day02_merge_mastery.ipynb

- Mini-project **"Data Warehouse Join Builder"**: building a clean, joined dataset with explicit constraints and data-quality checks.

------------------------------------------------------------------------

**4. Became fluent in reshaping: wide ↔ long ↔ multi-index (reshape thinking)**

I worked on **structural flexibility** of data:

- Build pivot / pivot_table with:

  - multiple aggregations (e.g. \[\'mean\', \'sum\', \'count\'\]),

  - fill_value,

  - margins=True for totals,

  - multi-index columns (e.g. category × city).

- Use melt to:

  - normalize wide tables to tidy long format,

  - restructure time series,

  - prepare inputs for ML models or visualisation tools.

- Work with stack / unstack and hierarchical indices to represent nested dimensions cleanly.

- Choose the **right reshape pattern for the task**: report, feature matrix, export to BI tool, or modelling.

**Artifacts:**

- day03_reshape_mastery.ipynb

- Mini-project **"The Shape Shifter Notebook"**: multiple pivot / melt / stack scenarios documented with "when to use which reshape" notes.

------------------------------------------------------------------------

**5. Strengthened time-based Pandas as a real tool for time series analysis**

I moved from "dates as strings" to **proper time series workflows** in Pandas:

- Convert and work with datetime fields (pd.to_datetime, .dt.year, .dt.month, .dt.weekday, etc.).

- Use resample to aggregate data:

  - day → week,

  - day → month,

  - custom periods for business-specific reporting.

- Build **rolling windows**:

  - rolling().mean(), rolling().std(), rolling().quantile(),

  - smoothing signals and detecting anomalies (e.g. via rolling z-scores).

- Apply **expanding** windows for lifetime / cumulative metrics (e.g. cumulative revenue per customer).

- Create **lag features** and period differences (shift, lag1, lag3) as a basis for forecasting and ML feature engineering.

**Artifacts:**

- day04_time_pandas.ipynb --- a compact **Time Series Mini-Lab** with rolling trends, seasonal patterns and weekly behaviour visualised.

------------------------------------------------------------------------

**6. Built my own small Data Quality Toolkit in Pandas**

Instead of ad-hoc checks, I now think in terms of a **reusable data-quality pipeline**:

- Implemented a quality_report(df) function (or function set) that:

  - calculates **missing values** and their percentages, and highlights fields where nulls should never occur,

  - detects **invalid categories** and suspicious dates,

  - analyses **cardinality** (too high, too low, unexpected),

  - flags **outliers** using z-scores and IQR,

  - identifies **duplicate rows** and **duplicate keys**,

  - checks basic **type mismatches** (numeric stored as string, inconsistent date formats).

- The result is essentially a lightweight **consulting-style data quality report** that can be reused across datasets.

**Artifacts:**

- day05_data_quality.ipynb --- a reusable **Data Quality Dashboard Notebook** built on top of Pandas, ready to show in interviews.

------------------------------------------------------------------------

**7. Delivered a full Mini EDA Case that ties everything together**

On Day 6 I ran a realistic **end-to-end EDA** on a retail / sales-type dataset:

- Loaded a real-world dataset (e.g. retail / sales / online transactions).

- Ran my quality_report() to understand structural and data issues.

- Performed **descriptive analysis**:

  - describe(), distributions,

  - histograms, boxplots for key numeric features.

- Conducted **group-level analytics**:

  - revenue by category,

  - average basket by city,

  - month-by-month comparisons.

- If multiple tables were present, I:

  - performed controlled merge of, for example, customers + orders (with proper validation).

- Applied **reshape techniques**:

  - pivot for a sales × month matrix,

  - melt for long-format analysis and plotting.

- Added basic **time-based analysis**:

  - resampled revenue over time,

  - used rolling windows for trends.

- Wrapped everything into a structured EDA notebook with the sections:\
  **Data Quality → Descriptive Stats → Group Analysis → Time Analysis → Insights → Recommendations.**

**Artifacts:**

- day06_full_eda.ipynb --- a complete, portfolio-ready **Mini EDA Case**.

------------------------------------------------------------------------

**Overall outcome of Week 1 --- Pandas Mastery Week**

After this week I:

- **Think in Pandas pipelines**, not isolated operations: I can take a raw DataFrame and move it through cleaning, joining, reshaping, time-based analysis and EDA in a single, readable flow.

- Treat groupby, merge, reshape and time-based logic as **core instruments**, comparable to SQL and BI tools, not "just convenience helpers".

- Have a small set of **reusable building blocks**:

  - quality_report(df) for data-quality checks,

  - group-level helpers (z-scores, rankings, outlier removal),

  - reshaping patterns for common reporting and modelling scenarios.

- Maintain a clean, **portfolio-ready trail of artifacts**:

  - day01_groupby_mastery.ipynb

  - day02_merge_mastery.ipynb

  - day03_reshape_mastery.ipynb

  - day04_time_pandas.ipynb

  - day05_data_quality.ipynb

  - day06_full_eda.ipynb

Together with Week 0 (Python / NumPy / Pandas reset), Week 1 establishes me as a **Pandas-first data analyst** who can confidently own the tabular part of an end-to-end data pipeline.

# Week 2 --- SQL Senior Week {#week-2-sql-senior-week}

**6 days × 7 hours**

In Week 2 I focused on moving from "comfortable SQL user" to a **strong upper-middle SQL practitioner**: someone who can confidently handle complex joins, CTE pipelines, window functions, and business KPI queries, and survive a real SQL interview under time pressure.

The goal was not just to "solve tasks", but to learn how to **think in SQL like an analytics engineer / senior data analyst**: clean relational modeling, predictable joins, readable multi-step queries, and business-focused outputs.

------------------------------------------------------------------------

**By the end of Week 2, I:**

------------------------------------------------------------------------

**1. Confidently mastered JOINs and relational thinking**

I built a **deep, practical understanding of joins** and their impact on data quality:

- Work fluently with:

  - INNER JOIN

  - LEFT JOIN

  - RIGHT JOIN

  - FULL OUTER JOIN

  - SELF JOIN (hierarchies like employee--manager)

- Understand where and why:

  - duplicates appear (one-to-many and many-to-many joins),

  - "holes" in data show up (missing keys, orphaned records),

  - a join silently corrupts metrics if keys are not well defined.

I treat joins as **controlled operations**, not just a way to "glue tables":

- I check primary/foreign keys conceptually (ER-diagram mindset).

- I'm careful with DISTINCT --- I use it deliberately, not as a band-aid to hide a broken join.

- I know when a join should logically be one-to-one or one-to-many and verify that with constraints / queries.

In practice I:

- Built small schemas (customers, orders, products, order_items) and solved **15+ join problems**:\
  -- customers without orders,\
  -- orders without valid customers (data integrity issues),\
  -- VIP customers by total revenue,\
  -- multi-table joins across customers → orders → items → products,\
  -- joins combined with GROUP BY, HAVING, subqueries and integrity checks.

- Simulated **anti-joins and semi-joins** (e.g. "show orders that have no matching customer" or "only customers who actually have transactions").

I also internalised patterns like:

- Using FULL JOIN + CASE or key comparisons to emulate an "indicator" view: which side contributed which rows.

- Checking row counts before and after joins to detect accidental data multiplication.

**Artifact:**

- join_mastery.md --- my own join handbook with:

  - 5 typical join mistakes,

  - good join patterns,

  - 5 real business scenarios where join decisions are critical (e.g. revenue attribution, customer base counts, churn denominators),

  - "reference solutions" for each join type.

------------------------------------------------------------------------

**2. Learned to design complex, multi-step queries with CTEs (WITH)**

I moved from long nested subqueries to **clean, layered SQL using CTEs**:

- Use WITH \... AS (\...) to:

  - break logic into 2--4 **semantic stages** (e.g. raw events → customer-level aggregates → cohort metrics → final KPI),

  - improve readability and maintainability,

  - make it easier to debug and explain queries to others.

- Think of CTEs as **logical temporary views**:

  - staging layer for cleaned data,

  - intermediate aggregations,

  - sub-results for LTV, retention, cohort analysis directly in SQL.

Concrete skills:

- Built CTE chains to:

  - compute customer-level order totals and then filter by thresholds (e.g. \>3 orders, top-percentile spenders),

  - calculate average basket per city via multiple CTE layers,

  - construct SQL-based cohort tables (date_trunc, cohort month, month-offset),

  - clean and normalize data (e.g. fixing blank cities) inside a CTE before joining or aggregating,

  - implement multi-step LTV calculations using 3--4 stacked CTEs.

I now **replace monolithic 40-line nested queries** with staged, well-named CTEs that read like a pipeline.

**Artifact:**

- cte_toolkit.md --- my CTE pattern library:

  - 6 common CTE patterns (staging, aggregation, filtering pipeline, cohort table, ranking pipeline, LTV/retention),

  - visual sketches of how to "logically clean SQL" with CTEs,

  - 2 real analytics examples (e.g. LTV, retention) broken down into stepwise CTEs.

------------------------------------------------------------------------

**3. Reached a solid middle+ level with Window Functions (Ranking, LAG/LEAD, Rolling)**

I invested heavily into **window functions** as a core analytical tool, not just a trick:

**Ranking windows (Day 3)**

I can now confidently use:

- PARTITION BY + ORDER BY with:

  - ROW_NUMBER()

  - RANK()

  - DENSE_RANK()

for tasks like:

- Top-N **per group**:

  - top 3 orders per customer,

  - top products by revenue in each category,

  - top cities by active customers.

- Deduplicating records:

  - tagging duplicate emails with ROW_NUMBER() and keeping only the first occurrence,

  - isolating primary records, de-duplicating fact tables for analytics.

- Business ranking logic:

  - ranking customers by average order value,

  - ranking employees by total sales,

  - ranking categories by revenue under various filters.

I can clearly explain:

- The difference between RANK vs DENSE_RANK vs ROW_NUMBER and where each is appropriate.

- Why ROW_NUMBER is ideal for duplicate detection and deterministic "first/last" selection.

**Artifact:**

- window_rank_patterns.md --- 8 reusable ranking window patterns plus their business interpretations (e.g. "Top N per segment", "first purchase per customer", "identify duplicate records").

**LAG / LEAD and rolling windows (Day 4)**

I also learned to work with **temporal windows and sequence-aware logic**:

- Use LAG / LEAD to:

  - compute deltas between current and previous order (amount - LAG(amount)),

  - compare daily sales vs the previous day,

  - derive "first order date" and "latest order date" per customer,

  - build step-by-step lifecycle features.

- Use window frames (ROWS BETWEEN ...) for:

  - 7-day moving averages,

  - 30-day rolling revenue,

  - month-to-month comparisons and trend detection,

  - simple seasonality checks (e.g. compare to previous month's same period).

I practiced **10+ window tasks** combining ranking, LAG/LEAD and rolling metrics on time-series style data, moving closer to what's expected in production analytics.

**Artifact:**

- window_lag_lead_playbook.md --- a small playbook of practical LAG/LEAD and rolling patterns (deltas, moving averages, retention-like patterns, growth/decline flags).

------------------------------------------------------------------------

**4. Learned to compute core business KPIs directly in SQL**

I shifted from "SELECT with aggregates" to **full business-grade KPI queries**, using sample schemas such as dvdrental or sakila:

I can now derive in SQL:

- **Revenue metrics**:

  - daily / monthly revenue,

  - average order value,

  - revenue by segment (e.g. region, category, plan type).

- **Customer activity**:

  - active customers per day/month,

  - simple activity definitions based on transaction windows.

- **Retention / churn**:

  - retention over a period (e.g. did a customer return within 30 days),

  - cohort-style retention (join first-order cohorts with subsequent activity),

  - churn rate based on custom business rules (e.g. "no activity for N days").

- **Unit economics** (at a basic SQL level):

  - LTV over time for cohorts or segments,

  - ARPU (average revenue per user) by period,

  - funnels / step-by-step drop-off (if event data is available).

The focus was on writing **queries that managers could use directly in dashboards**, not just academic SELECTs.

**Artifact:**

- kpi_sql_templates.sql --- a collection of template queries for:

  - revenue and order metrics,

  - retention and simple cohorts,

  - churn logic,

  - basic LTV / ARPU calculations.

------------------------------------------------------------------------

**5. Simulated a real SQL interview (mock interview day)**

To validate everything, I ran a structured **mock SQL interview day**:

- Collected **10 interview-style tasks**:

  - 3 join problems,

  - 2 window function problems,

  - 2 CTE-based multi-step tasks,

  - 2 KPI / analytics tasks,

  - 1 more complex analytical case.

- Solved them **under a timer**, with:

  - no Google,

  - no external hints,

  - only a SQL environment and my own knowledge.

Afterwards I:

- Cleaned up all 10 solutions:

  - rewrote them in a clear, standardised style,

  - added comments explaining logic and trade-offs,

  - noted alternative approaches (e.g. CTE vs subquery, window vs join+group).

- Evaluated:

  - which tasks felt trivial vs challenging,

  - where I made mistakes (e.g. join conditions, partitioning, off-by-one in windows),

  - which topics I should reinforce in future (e.g. particular window clauses, edge cases in joins).

**Artifacts:**

- A documented set of **10 interview tasks + solutions** (mock interview breakdown), ready to reuse as a preparation pack.

**Overall outcome of Week 2 --- SQL Senior Week**

After this week I:

- **Confidently own JOINs** in a relational setting:

  - Use INNER / LEFT / RIGHT / FULL OUTER / SELF JOIN consciously.

  - Understand when and why duplicates and missing data appear.

  - Check joins via "indicator-style" logic, anti-joins, semi-joins, and key integrity checks.

  - Use DISTINCT intentionally, not to "hide" bad joins.

- **Write complex, multi-step SQL using CTEs**:

  - Break problems into readable stages (WITH chains of 2--4 levels).

  - Implement LTV, retention, cohort analysis directly in SQL.

  - Replace unreadable nested subqueries with understandable, maintainable pipelines.

- **Use window functions at a solid middle+ level**:

  - Apply PARTITION BY + ORDER BY with ROW_NUMBER, RANK, DENSE_RANK for ranking, deduplication, and top-N logic.

  - Use LAG / LEAD and rolling windows for temporal comparisons, growth/decline metrics, and trend analysis.

- **Compute key business KPIs directly in SQL**:

  - Revenue, average order value, active users.

  - Retention, churn, cohort retention.

  - Basic LTV, ARPU, and funnel style metrics.

  - Write queries that look like they belong in a BI dashboard, not just in a tutorial.

- **Feel prepared for an upper-middle SQL interview**:

  - Under time constraints I can solve:

    - 2--3 non-trivial join questions,

    - 2--3 window function questions,

    - 1--2 CTE-based pipelines,

    - at least 1 KPI/analytics case.

  - I have my own **SQL preparation kit**:

    - join_mastery.md

    - cte_toolkit.md

    - window_rank_patterns.md

    - window_lag_lead_playbook.md

    - kpi_sql_templates.sql

    - a documented set of 10 mock interview tasks with clean solutions.

Together with Week 0 (Python reset) and Week 1 (Pandas), Week 2 establishes my **relational and analytical backbone**: I can move comfortably between Python/Pandas and SQL, and design queries that directly answer real business questions.

# 

# Week 3 --- Statistics & ML Core {#week-3-statistics-ml-core}

**6 days × 7 hours**

In Week 3 I shifted from *"I know the formulas"* to *"I can use statistics and core ML to make decisions and explain them to non-technical stakeholders."*

The focus was not academic derivations but **intuition, interpretation, and practical application**:

- Days 1--2: descriptive statistics & distributions

- Days 3--4: hypothesis testing, A/B tests, p-values, bootstrapping

- Day 5: ML evaluation metrics (F1, ROC, PR-AUC, thresholds)

- Day 6: basic models (Logistic Regression, Decision Trees) + interpretation

Each day produced at least one **notebook or playbook artifact** suitable for portfolio and interviews.

------------------------------------------------------------------------

**1. Descriptive statistics as an analytical tool, not just formulas**

By the end of the week I **stopped "fearing" statistics** and started using it confidently in analysis:

- I understand the difference between **mean, median, mode, standard deviation, variance, and IQR** at an intuitive level, not only as formulas.

- I can explain to a stakeholder:

  - why the **median** is more robust than the mean on skewed data,

  - why standard deviation is not enough when there are heavy tails or outliers,

  - when a **weighted mean** is more appropriate than a simple average.

- When I look at a dataset, I now explicitly check:

  - heavy tails,

  - skewness,

  - presence and impact of outliers,

  - whether simple "average-based" analysis is safe or if I need transformations / robust methods.

In practice, using a real dataset (e.g. marketing / retail / health), I:

- Performed a full **initial scan**: info(), describe(), histograms, boxplots.

- Compared segments (e.g. male vs female, new vs existing customers, high vs low income) via:

  - mean, median, std,

  - IQR,

  - side-by-side visualisations.

- Identified "problematic" distributions (strong skew, long right tails, clear outliers).

- Wrote **five business-style conclusions**, such as:

  - "The median basket for new customers is \~12% higher, suggesting higher initial purchase intent."

  - "The spend distribution is strongly right-skewed; a log-normal assumption fits better than a normal one."

**Artifact:**

- descriptive_stats_report.ipynb --- descriptive statistics + plots + segment comparisons + business interpretations.\
  This notebook is structured so it can be shown directly in an interview.

------------------------------------------------------------------------

**2. Understanding real-world distributions (beyond "everything is normal")**

I moved from assuming **normal distributions by default** to consciously choosing appropriate distribution families:

- I now clearly distinguish **discrete vs continuous** distributions and know where each is used.

- I understand when to use:

  - **Binomial** --- event/no-event processes, conversion, success counts in trials.

  - **Poisson** --- counts over time/space (e.g. number of orders per hour).

  - **Normal** --- symmetric, light-tailed phenomena.

  - **Log-normal** --- strictly positive, right-skewed data (e.g. revenue, basket value, income).

In Python I:

- Simulated and plotted **four key distributions**:

  - normal, log-normal, binomial, Poisson

  - using histograms and ECDF/density plots to build intuition.

- Took **real numeric columns** from a dataset (e.g. revenue / transaction count), and:

  - assessed symmetry, skew, and tails,

  - evaluated if a normal assumption makes sense,

  - selected a more appropriate model (often log-normal for monetary values, Poisson for counts).

- Modeled **three business use-cases** with appropriate distributions:

  - purchase probability (binomial),

  - number of orders per hour (Poisson),

  - customer revenue (log-normal),

  - then visualised and wrote short interpretations for each.

**Artifact:**

- distribution_playbook.md --- my personal distributions handbook:

  - intuitive descriptions of the 4 main distributions,

  - when to use which,

  - small code snippets and business examples.

------------------------------------------------------------------------

**3. Hypothesis testing & A/B tests: from p-values to decisions**

I moved from p-values as a "mysterious number" to **structured hypothesis testing and A/B analysis**:

- I clearly understand:

  - **H0 / H1** (null and alternative hypotheses),

  - Type I and Type II errors,

  - that **p-value** is:\
    *"the probability of observing data this extreme (or more) **assuming H0 is true**"*,\
    and **not** "the probability that H0 is true".

- I can explain to a manager why "p-value = 0.04" is not "4% chance we are wrong", and what it *actually* means.

In practical terms I:

- Ran **t-tests** between groups (e.g. male vs female basket size, new vs existing customers).

- Performed **A/B tests for proportions**:

  - conversion rate of variant A vs B,

  - computed uplift and confidence intervals,

  - summarised outcomes in clear, business-oriented language.

- Used **ANOVA** to compare more than two groups (e.g. average order value by traffic source).

- Compared **parametric vs non-parametric** tests:

  - t-test vs Mann--Whitney,

  - checked how conclusions differ when normality assumptions break.

- Computed **confidence intervals** (e.g. 95% CI) using:

  - classical formulas,

  - and **bootstrap** (as preparation for Day 4).

**Artifact:**

- ab_test_report.ipynb --- a full A/B testing notebook:

  - setup of hypotheses,

  - tests (t-test, proportion tests, ANOVA where relevant),

  - p-values and confidence intervals,

  - plots,

  - clear "for management" conclusions.

------------------------------------------------------------------------

**4. Bootstrapping as a practical, distribution-agnostic tool**

I learned to use **bootstrap** as a robust, simulation-based method, independent of strict distributional assumptions:

- Conceptually I understand:

  - bootstrap = repeated sampling *with replacement* from the observed data,

  - it works for complex metrics and non-normal distributions,

  - the key precondition is sufficient data volume.

In code I:

- Built **bootstrap for the mean**:

  - drew thousands of bootstrap resamples from a numeric column,

  - constructed the empirical distribution of the mean,

  - derived 95% confidence intervals from quantiles.

- Built **bootstrap for group differences**:

  - mean difference between two groups (e.g. male vs female, A vs B),

  - or conversion difference between variants,

  - then constructed bootstrap CI for that difference.

- Visualised bootstrap distributions:

  - histograms / density plots,

  - vertical lines for CI bounds,

  - interpreted the range in plain language for stakeholders.

- Compared **bootstrap-based intervals** to classical t-test CI:

  - noted where they align and where they diverge,

  - especially in skewed / heavy-tailed scenarios.

**Artifact:**

- bootstrap_lab.ipynb --- a hands-on bootstrap lab showing:

  - bootstrap of a single metric,

  - bootstrap of differences between groups,

  - visualisations and commentary.

------------------------------------------------------------------------

**5. Moving to "grown-up" ML metrics: Precision/Recall, F1, ROC, PR-AUC, thresholds**

I deliberately moved away from **accuracy** as a default metric and learned to work with evaluation in a more realistic way:

- I now confidently use:

  - **Precision**

  - **Recall**

  - **F1-score**

  - **ROC-AUC**

  - **PR-AUC**

- I understand:

  - the precision--recall trade-off,

  - why PR-AUC is more informative than ROC-AUC under strong **class imbalance**,

  - why metric choice is a **business + risk** decision, not just a technical one.

In practice, on a binary classification dataset, I:

- Trained a **Logistic Regression** model and computed:

  - accuracy,

  - precision, recall, F1,

  - ROC-AUC,

  - PR-AUC.

- Plotted:

  - **ROC curve**,

  - **PR curve**,

  - and interpreted their shapes for different class balance scenarios.

- Performed **threshold analysis**:

  - generated a curve of F1 vs threshold,

  - found an "optimal" threshold w.r.t. F1 (or other chosen metric),

  - compared confusion matrices at 0.5 vs the chosen threshold,

  - wrote a business statement like:\
    *"At threshold 0.73 we reduce false negatives by \~18%, which is critical in a fraud/medical risk context. The cost is a manageable increase in false positives."*

**Artifact:**

- metrics_showcase.ipynb --- an evaluation notebook showing:

  - multiple metrics side by side,

  - ROC/PR curves,

  - threshold tuning and confusion matrix comparison,

  - narrative explaining why a certain threshold and metric make sense for business.

------------------------------------------------------------------------

**6. Understanding & comparing core ML models (Logistic Regression vs Decision Trees)**

Finally, I revisited **basic supervised learning models** with a focus on **interpretability and overfitting**, not just accuracy scores:

- Trained a **Logistic Regression** model:

  - inspected coefficients,

  - interpreted signs and magnitudes (e.g. how certain features increase/decrease log-odds),

  - connected coefficient patterns to domain intuition.

- Trained a **Decision Tree**:

  - controlled complexity via depth and other regularisation parameters,

  - compared performance across different complexities to see overfitting vs underfitting.

For both models, I:

- Evaluated with:

  - ROC-AUC,

  - PR-AUC,

  - F1,

  - confusion matrices.

- Compared **train vs test metrics**:

  - identified signs of overfitting (large gaps),

  - observed how performance changes as tree depth increases,

  - framed this behavior in terms of **bias--variance trade-off**.

Conceptually I can now answer:

- When **Logistic Regression** is preferable:

  - simpler decision boundary,

  - interpretability of coefficients,

  - linear relationships + well-structured features.

- When **Decision Trees** are preferable:

  - non-linear patterns,

  - strong interactions and threshold effects,

  - clear, human-readable splitting logic.

**Artifact:**

- ml_basics_comparison.ipynb --- a comparative notebook:

  - Logistic Regression vs Decision Tree,

  - model metrics,

  - overfitting analysis (train vs test),

  - interpretability notes.

------------------------------------------------------------------------

**Overall outcome of Week 3 --- Statistics + ML Core**

After this week I:

- **Stopped being afraid of statistics** and started using it as a daily analytical tool:

  - I interpret mean / median / mode / std / IQR with intuition.

  - I can explain to a non-technical manager why median is safer on skewed data and when averages are misleading.

  - I see heavy tails, skew and outliers and can say: "We can't just take the mean; we need transformations or robust methods."

- **Understand real-world distributions, not just "everything is normal"**:

  - I distinguish discrete vs continuous distributions and know when to use binomial, Poisson, log-normal, or normal.

  - I can, by eye and via code, pick an appropriate distribution family for a feature (especially revenue, event counts, conversion).

- **Confidently handle hypothesis testing and A/B experiments**:

  - I understand H0/H1, Type I/II errors, and the real meaning of p-values.

  - I can run t-tests, proportion tests, ANOVA, and explain the results in plain business language.

  - I can construct and interpret confidence intervals, including bootstrap-based ones.

- **Use bootstrapping as a flexible, practical method**:

  - I can implement bootstrap resampling, build the sampling distribution of a metric, and compute 95% CIs.

  - I know when bootstrap is preferable to closed-form methods (non-standard distributions, complex metrics, small samples).

  - I can compare t-test vs bootstrap conclusions and explain discrepancies.

- **Evaluate models with professional-level metrics**:

  - I don't rely solely on accuracy anymore.

  - I can choose and justify precision / recall / F1 / ROC-AUC / PR-AUC based on business context and class balance.

  - I know how to tune thresholds and communicate the business impact of changing them.

- **Understand and explain basic ML models without "black box" thinking**:

  - I can build and interpret Logistic Regression and Decision Trees.

  - I recognise overfitting by comparing train/test performance and by following performance vs complexity curves.

  - I can argue which model is preferable for a given business scenario and why.

- **Have a solid set of artifacts ready for portfolio and interviews**:

  - descriptive_stats_report.ipynb --- descriptive stats + business insights

  - distribution_playbook.md --- practical distribution handbook

  - ab_test_report.ipynb --- full A/B test with interpretation

  - bootstrap_lab.ipynb --- bootstrap experiments with visuals

  - metrics_showcase.ipynb --- evaluation metrics and threshold tuning

  - ml_basics_comparison.ipynb --- Logistic Regression vs Decision Tree comparison

Week 3 gives me a **practical statistical and ML foundation**: I can look at real data, choose appropriate statistical tools, evaluate models with meaningful metrics, and explain all of it clearly to both technical and non-technical audiences.

# 

# Week 4 --- Feature Engineering & Explainable AI (XAI) {#week-4-feature-engineering-explainable-ai-xai}

**6 days × 7 hours**

In Week 4 I switched from "just training models" to **thinking like an ML engineer**:\
how features are constructed, how they drive model performance, and how to **explain** model behavior using tree-based models and SHAP.

Structure of the week:

- **Days 1--3** -- Core Feature Engineering (feature types, encodings, interactions, time-series features)

- **Day 4** -- Tree-based models as a feature-engineering & feature-selection tool

- **Days 5--6** -- SHAP: from basics to advanced, including local explanations and interaction effects

Each day produced a concrete artifact (Jupyter notebooks, playbooks, and XAI slides) that I can reuse in real projects and show in interviews.

------------------------------------------------------------------------

**1. Thinking in feature types & encodings, not just "columns"**

After this week I stopped seeing columns as "raw inputs" and started treating them as **designed signals**:

- I clearly differentiate:

  - **Numeric features**

  - **Categorical features** (low- vs high-cardinality)

  - **Binary flags**

  - **Time-based features**

- I understand **when each encoding is appropriate**:

  - **One-hot encoding** for low-cardinality, non-ordinal categories.

  - **Ordinal encoding** only when a real order exists.

  - **Frequency encoding** for higher-cardinality categories.

  - **Target encoding** with proper splits and safeguards, understanding where **leakage landmines** are.

- I am comfortable with scaling and binning:

  - **StandardScaler**, **MinMaxScaler**, **RobustScaler** --- when each is preferable.

  - **Bucketization / binning** of continuous variables (e.g. income bands) to create interpretable segments.

On a real dataset (with categorical, numeric, date columns and a target), I:

- Explicitly separated:

  - numeric_cols

  - categorical_cols

  - high_cardinality_cols (e.g. \>40 unique categories)

  - binary_cols

- Implemented **10 different transformations**, including:

  - One-hot, ordinal, frequency and target encoding,

  - multiple scalers,

  - income binning into discrete buckets,

  - binary features from numeric thresholds,

  - and a derived **customer segment** feature (e.g. low / medium / high income).

- Trained a simple **Logistic Regression**:

  - once on raw features,

  - once on engineered / encoded features,

  - compared **ROC-AUC** and **PR-AUC** and documented which transformations actually improved performance and why.

**Artifact:**

- feature_types_demo.ipynb --- a complete, practical overview of:

  - feature typing,

  - encodings,

  - scaling & binning,

  - model comparison before/after engineering,

  - with written interpretations and leakage notes.

------------------------------------------------------------------------

**2. Practical time-series feature engineering**

I moved from "just having a timestamp column" to **systematically extracting temporal structure**:

- I know how to build **calendar features**:

  - day of week, month, day of month, quarter.

- I convert these into **cyclical features** using sin/cos:

  - dayofweek_sin, dayofweek_cos,

  - month_sin, month_cos,\
    to capture periodicity without artificial numeric ordering.

- I create and use:

  - **Lag features** (e.g. lag_1, lag_3, lag_7)

  - **Rolling window features**:

    - rolling means and std over 7 / 30 days,

  - **Expanding features**:

    - cumulative means and std,

  - **"Time since event"** features:

    - time since last purchase / last activity.

In practice, on a sales / transactions / sensor-like dataset, I:

- Created **15+ time-based features**, including:

  - calendar, cyclical, lag, rolling, expanding, and time-since-previous-event features.

- Visualized the effect of lags and rolling:

  - built "before vs after" plots to confirm that:

    - lag features are correctly aligned (no future leakage),

    - rolling features provide useful smoothing and trend information.

- Ran a small experiment:

  - Model A: trained only on the raw series,

  - Model B: trained on **raw + lag/rolling features**,

  - compared F1 / ROC-AUC and documented how temporal features changed performance.

I also reinforced **leakage-awareness in time-series**:\
never using future information (or future windows) when building features for a given timestamp.

**Artifact:**

- time_features_lab.ipynb --- a time-series feature engineering lab notebook with:

  - feature creation code,

  - visualizations,

  - model comparison,

  - and notes on leakage and best practices.

------------------------------------------------------------------------

**3. Interaction & polynomial features: capturing non-linear relationships**

I learned to systematically construct features that **capture interactions and non-linearities**, instead of relying purely on model complexity:

- I now treat interactions as **hypotheses** about the business:

  - income × transactions,

  - visits × basket value,

  - transactions / active_days, etc.

- I use:

  - **Products** (feature × feature)

  - **Ratios**

  - **Differences from global averages**

  - **Quadratic / polynomial terms**

  - **Log-transformations and mixed transforms** (e.g. income × log(visits))

On a dataset with at least 5 numeric features (e.g. income, number of transactions, active days, site visits, average basket), I:

- Created **15+ interaction and polynomial features**, including:

  - products (e.g. income \* transactions),

  - ratios (e.g. transactions / active_days),

  - centered differences (e.g. income - avg_income),

  - squares (e.g. income\^2, basket\^2),

  - log-based and combined features (e.g. income \* log(visits)).

- Trained and compared three models:

  - **Baseline Logistic Regression** (no interactions),

  - **Logistic Regression with interaction features**,

  - **LightGBM** with the same feature set.

- Evaluated them with:

  - ROC-AUC,

  - PR-AUC,

  - F1-score,

  - and wrote **business-style conclusions**, for example:

  - "The interaction between income and transactions significantly improved F1, capturing high-value, high-frequency customers more effectively than raw features alone."

I also explicitly reflected on **multicollinearity and overfitting** risks:

- Understanding that adding many correlated interaction terms can:

  - destabilize linear models,

  - inflate variance of coefficients,

  - and make interpretation less reliable.

- I learned to balance:

  - model performance gains vs dimensionality,

  - and to justify which interactions are worth keeping.

**Artifact:**

- interaction_features_experiment.ipynb --- an experiment notebook:

  - feature interactions & polynomial features,

  - model comparisons,

  - and interpretive commentary on what actually helped and where complexity just added noise.

------------------------------------------------------------------------

**4. Using tree-based models as a feature engineering & selection tool**

I started using **tree-based models not just for prediction**, but as a **feature analysis tool**:

- I trained:

  - **Decision Trees**,

  - **Random Forests**,

  - **XGBoost**,\
    and analysed how they rank features in terms of importance.

- I revisited:

  - splitting criteria (Gini, entropy),

  - tree overfitting and pruning,

  - and how ensembles stabilize importance signals.

In practice I:

- Trained a **Decision Tree**:

  - inspected feature_importances\_,

  - visualized the tree (e.g. plot_tree) to see how splits align with domain intuition.

- Trained a **Random Forest**:

  - compared its feature importance profile to the single tree,

  - noted how ensemble averaging changes importance patterns.

- Trained **XGBoost**:

  - extracted and compared **gain**, **weight**, **cover**-based importance,

  - built bar charts of top features,

  - used these as starting points for feature engineering hypotheses.

- Used importance scores to drive **feature selection**:

  - selected the **top \~20 features**,

  - retrained a model using only those,

  - compared performance and training/inference speed vs the full feature set,

  - documented where we got "free simplification" and where removing long-tail features hurt.

I also became more critical of **standard feature importance**:

- Acknowledging its limitations:

  - bias towards high-cardinality or highly correlated features,

  - inability to correctly capture interactions and shared contributions.

- This naturally led into SHAP as a more robust explanation method.

**Artifact:**

- tree_importance_analysis.ipynb --- a notebook that:

  - trains Decision Tree, Random Forest, and XGBoost,

  - compares their feature importance rankings,

  - performs a top-feature-only experiment,

  - and summarises pros/cons of tree-based feature importance.

------------------------------------------------------------------------

**5. SHAP basics: global explanations and feature effect visualization**

I moved from "feature_importances\_ as a rough score" to **SHAP-based explanations**, which decompose predictions into per-feature contributions:

- I installed and used **SHAP** (TreeExplainer) on an XGBoost (or similar tree-based) model trained on **engineered features**.

- I generated:

  - **SHAP values** for many samples,

  - multiple SHAP visualizations:

    - **summary plot**,

    - **beeswarm plot**,

    - **bar plot** of mean absolute SHAP values,

    - **dependence plots** for the top features.

From these I learned to:

- Identify the truly **most influential features**:

  - not only in frequency of use, but in contribution magnitude.

- Understand **how** each feature pushes predictions:

  - high values increasing or decreasing risk/score,

  - non-linear and threshold-like effects visible directly in SHAP plots.

- Detect "suspicious" or **misleading features**:

  - proxies,

  - leakage-prone fields,

  - features that correlate with the target in unrealistic ways.

**Artifact:**

- shap_basics.ipynb --- a SHAP introduction notebook that:

  - computes SHAP values for a tree-based model,

  - includes summary / beeswarm / bar / dependence plots,

  - and documents the story of which features matter most and how.

------------------------------------------------------------------------

**6. Advanced SHAP: interactions, local explanations, decision plots**

In the final two days I moved to **advanced XAI** with SHAP, focusing on individual predictions and feature interactions:

- I worked with:

  - **SHAP interaction values**,

  - **interaction plots** and dependence plots with second-order effects,

  - **local explanations** for individual observations,

  - **decision plots** that show how the model moves from base value to final prediction.

In practice I:

- Computed **SHAP interaction values**:

  - visualized key pairwise interactions,

  - identified where combinations (e.g. income × transactions, age × tenure) strongly drive predictions.

- Built **local explanations** for specific customers/records:

  - answered "Why did this customer receive label = 1?" in terms of:

    - features that **pushed** the prediction upwards,

    - features that **pulled** it downwards,

    - how this profile differs from typical cases.

- Created **decision plots**:

  - showing the full contribution path from the **expected prediction** (base value) to the final output for individual examples.

- Prepared **interview-ready slides**:

  - 2--3 concise slides that could be shown to a manager/CEO:

    - slide 1: key features and their overall impact,

    - slide 2: global SHAP view (summary / beeswarm) with a short narrative,

    - slide 3: a local explanation and/or decision plot for a single case, explained in plain language.

I ended up with the ability to:

- Justify **model behavior** both globally and locally.

- Show regulators, business stakeholders, or interviewers:

  - *"Here is what the model is doing, and here is why it made this specific decision."*

**Artifacts:**

- shap_advanced_report.ipynb --- advanced SHAP notebook:

  - interaction values,

  - local explanations,

  - decision plots.

- A small set of **presentation slides** explaining:

  - top features,

  - SHAP visuals,

  - and a concrete "story" for one prediction, written at a non-technical level.

------------------------------------------------------------------------

**Overall outcome of Week 4 --- Feature Engineering + XAI**

After Week 4 I:

- **Think like an ML engineer, not just a model trainer**:

  - I clearly distinguish numeric, categorical, binary, and time-based features.

  - I know when to apply one-hot, ordinal, frequency, and target encoding --- and where target encoding and time leakage can silently break a model.

  - I can scale and bin features appropriately (Standard / MinMax / Robust + bucketization) to stabilise models and create meaningful segments.

- **Have practical, battle-tested time-series feature engineering skills**:

  - I extract calendar features and turn them into **cyclic sin/cos features**.

  - I build lags, rolling, expanding, and "time since event" features, and I know how they affect predictive power.

  - I understand where time-based leakage can appear and how to avoid it in pipelines.

- **Confidently design interaction and polynomial features**:

  - I use products, ratios, differences, squared terms, and log transforms to capture non-linear relationships.

  - I compare models before and after interactions and focus on features that genuinely improve F1/ROC-AUC instead of blindly inflating dimensionality.

  - I'm able to discuss **multicollinearity, overfitting, and interpretability trade-offs** in an interview.

- **Use tree-based models as a feature-analysis and selection tool**:

  - I train Decision Trees, Random Forests, and XGBoost, read their feature importances critically, and treat them as hypotheses, not ground truth.

  - I select top features, retrain models on them, and quantify changes in performance and speed.

  - I understand why classical feature importance is limited and why something like SHAP is needed for true interpretability.

- **Work with SHAP at a practical applied data scientist level**:

  - I compute SHAP values for tree-based models via TreeExplainer.

  - I use summary, beeswarm, bar, and dependence plots to map how features globally influence predictions.

  - I can see which features truly drive the model and which behave more like correlated noise or proxies.

- **Operate at an advanced XAI level for tabular models**:

  - I use SHAP interaction values, interaction-based dependence plots, and decision plots.

  - I can explain an individual prediction:

    - which features pushed it towards the positive class,

    - which held it back,

    - and how this individual differs from typical cases.

  - I can prepare 2--3 slides for a non-technical audience (e.g. CEO, risk manager) that clearly illustrate:

    - what the model uses,

    - how it makes decisions,

    - and why it can be trusted (or where it is limited).

- **Have a strong set of portfolio- and interview-ready artifacts for Feature Engineering + XAI**:

  - feature_types_demo.ipynb --- feature types, encodings, scaling, model comparison

  - time_features_lab.ipynb --- time-series feature engineering lab

  - interaction_features_experiment.ipynb --- interactions & polynomials with model impact analysis

  - tree_importance_analysis.ipynb --- feature importance via trees and ensembles

  - shap_basics.ipynb --- SHAP core explanations for a tree-based model

  - shap_advanced_report.ipynb + XAI slides --- advanced SHAP analysis and presentation-level explanations

Week 4 positions me not just as someone who "runs XGBoost," but as someone who **designs features, understands their impact, and can explain model behavior end-to-end** to both technical peers and business stakeholders.

# 

# Week 5 --- Deployment & CI/CD {#week-5-deployment-cicd}

**6 days × 7 hours**

In Week 5 I moved from "local notebooks and models" to **shipping real ML applications**: version-controlled, containerized, and backed by automated CI. By the end of the week I could take a trained model, wrap it in a Streamlit or Gradio app, containerize it with Docker, and wire a basic CI pipeline with GitHub Actions --- exactly the toolchain needed for deploying to platforms like Hugging Face Spaces, Streamlit Community Cloud, or similar services.

------------------------------------------------------------------------

**1. Git & GitHub: working like a mid-level engineer**

By the end of this week I was using **Git and GitHub at a solid mid-level engineering standard**, not just as a backup tool:

- I confidently:

  - Create and manage **branches** for features and experiments.

  - Make **atomic commits** with clear, focused messages.

  - Open **Pull Requests** with structured descriptions, rationale, and checks.

  - Resolve **merge conflicts** manually instead of "force pushing over everything".

  - Use **tags** and **GitHub Releases** to mark meaningful project milestones.

  - Keep a clean repository layout:

    - data/

    - notebooks/

    - models/

    - app/

    - requirements.txt

    - README.md

- I internalized that:

  - Git stores **snapshots of history**, not just individual files.

  - A **PR is not just a merge button**, it's a written log of my reasoning and workflow --- something a team lead or future me can read to understand design decisions.

In practice, I:

- Initialized a project with a realistic structure and created a branch feature/initial-setup.

- Added a first-pass README, a proper .gitignore, and made 3--4 **small, focused commits**.

- Opened and merged a **Pull Request** into main to mimic a professional workflow.

- Simulated a **merge conflict** by editing the same line on main and a feature branch and resolved it manually.

- Created a **tag v0.1** and a corresponding **Release** to mark the first stable baseline.

**Artifact:**

- git_workflow_demo.md --- includes:

  - Typical Git command patterns I use.

  - Example conflict scenarios and resolution strategies.

  - My personal **PR standards** (naming, description, checklist).

------------------------------------------------------------------------

**2. Streamlit basics: building a working ML UI end-to-end**

I learned to quickly turn a trained model into a **usable web interface** with Streamlit:

- I can now build an app that:

  - Accepts **user input** (text, numeric fields, selectors).

  - Passes it through a **loaded model** for inference.

  - Displays **predictions** and basic **visual output** (charts, feature summaries).

  - Uses a clean layout with **sidebar**, **sections**, and simple styling.

Practically, I:

- Created app/streamlit_app.py with:

  - A st.title, headers, and a short project description.

  - A **sidebar** for model configuration or metadata.

  - **Input widgets** (e.g. st.text_input, st.number_input, st.selectbox) to capture feature values.

  - A "**Predict**" button that triggers model inference.

  - A result block that clearly shows the prediction and any key explanation.

- Added basic **visualizations**:

  - A st.bar_chart (e.g. mock feature importance or summary metrics).

  - Optional quick EDA plots for small demo datasets.

- Injected a bit of **UI structure**:

  - st.columns() to separate input and output visually.

  - Markdown sections and simple highlighting to make the app readable.

- Ran the app locally with:

- streamlit run streamlit_app.py

and validated that:

- The UI loads correctly.

- The model is correctly deserialized and invoked.

- Errors are captured and handled instead of crashing the app.

I also identified which parts of the business logic should live in **utility modules** instead of inside the Streamlit script, to avoid a "spaghetti UI" pattern.

**Artifact:**

- streamlit_basic_app.py --- a minimal but complete ML app:

  - clear layout,

  - input → model → output loop,

  - and first visualizations.

------------------------------------------------------------------------

**3. Streamlit advanced: product-like UI with state, uploads, and SHAP visuals**

After the basics, I upgraded the interface to something closer to an **internal product tool**, not just a toy demo:

- I used more advanced Streamlit concepts:

  - **Tabs** (e.g. "Prediction", "EDA", "Model Info").

  - **Session State** to persist choices and data across interactions.

  - **File uploading** for batch inputs (st.file_uploader).

  - Expanders or sections for additional information.

In practice, I:

- Added **tabs** to structure the app:

  - **Prediction**: inputs + model outputs.

  - **EDA**: quick descriptive statistics and visual charts for uploaded data.

  - **Model Info**: model metadata, assumptions, and explanation of features.

- Implemented a **CSV upload flow**:

  - Used st.file_uploader(\"Upload CSV\").

  - When a file is provided, parsed it with pandas and showed a **preview** (e.g. df.head()).

  - Enabled batch prediction for uploaded datasets and displayed aggregated results.

- Used **Session State** to:

  - Keep the selected model in memory instead of reloading each interaction.

  - Persist uploaded data across widget changes and avoid resetting the entire app on every rerun.

- Integrated **SHAP visualizations**:

  - Generated SHAP summary and bar plots as images (PNG) and displayed them in Streamlit.

  - Allowed selecting a feature for a **dependence plot** to illustrate feature impact in a more interactive way.

- Added basic **export functionality**:

  - A button to **download predictions** as CSV.

  - Optional download for **SHAP values** or explanations, making the tool more useful in an analytical workflow.

**Artifact:**

- streamlit_advanced_app.py --- a more polished, stateful ML interface with:

  - tabs,

  - file uploads,

  - SHAP-based explanation sections,

  - and export options.

------------------------------------------------------------------------

**4. Gradio: fast ML demos and HF Spaces-ready interface**

In parallel to Streamlit, I learned to use **Gradio** as a fast way to build and host ML demos --- especially aligned with **Hugging Face Spaces**:

- I now understand when **Gradio** is the better choice:

  - quick demo,

  - minimal layout overhead,

  - tight integration with HF Spaces.

In practice, I:

- Created a simple Gradio app:

- import gradio as gr

- 

- def predict(x1, x2):

- return model.predict(\[\[x1, x2\]\])\[0\]

and wrapped it with a small interface taking two numeric inputs and returning a prediction.

- Built a more **complex interface** using gr.Blocks:

  - Combining widgets such as Textbox, Dropdown, Slider, possibly image or JSON output.

  - Laying out inputs and outputs in a clear, guided flow.

- Added **batch prediction support**:

  - Implemented a CSV upload mode so users can pass a tabular file and get batch predictions back.

- Prepared a **Hugging Face-ready project structure**:

  - app.py as the Gradio entry point.

  - requirements.txt with all dependencies.

  - README.md explaining model usage and interface.

  - A layout that can be dropped directly into a HF Space.

**Artifact:**

- gradio_app.py --- a Gradio-based ML demo:

  - single-sample interface,

  - extended Blocks layout,

  - and CSV-based batch mode, ready for Spaces deployment.

------------------------------------------------------------------------

**5. Docker: containerizing the ML application**

I learned to package my ML applications into **Docker images** so they can run consistently across environments:

- Conceptually, I now clearly understand:

  - The difference between an **image** and a **container**.

  - How a **Dockerfile** defines the environment and build steps.

  - How **layers**, ports, and working directories interact.

  - How .dockerignore and base image choice impact image size.

Concretely, I:

- Wrote a **Dockerfile** to containerize a Streamlit/Gradio app, for example:

- FROM python:3.10-slim

- 

- WORKDIR /app

- COPY . .

- 

- RUN pip install \--no-cache-dir -r requirements.txt

- 

- EXPOSE 8501

- CMD \[\"streamlit\", \"run\", \"streamlit_app.py\", \"\--server.port=8501\", \"\--server.address=0.0.0.0\"\]

- Built the image with:

- docker build -t ml-app .

- Ran the container with:

- docker run -p 8501:8501 ml-app

and confirmed that the UI is reachable from the browser through the mapped port.

- Experimented with **optimizations**:

  - Using lighter base images.

  - Adding a .dockerignore to exclude large or unnecessary files (e.g. raw data, caches).

  - Understanding how multi-stage builds can further reduce size in more complex setups.

Now I can **package a complete ML service** (model + app + dependencies) into a single container that is portable and reproducible.

**Artifacts:**

- Dockerfile --- ready to build an image for my ML app.

- docker_run_instructions.md --- a short guide describing how to build and run the image, including typical command variants.

------------------------------------------------------------------------

**6. GitHub Actions: CI/CD for ML projects**

Finally, I wired up a basic **CI/CD pipeline** using **GitHub Actions**, so the repository is not just versioned but continuously validated:

- I understand the GitHub Actions concepts:

  - **Workflows** (.github/workflows/\*.yml)

  - **Triggers** (e.g. push, pull_request)

  - **Jobs** and **steps**

  - How to use marketplace **actions** for checkout, Python setup, etc.

In practice, I:

- Created a CI workflow file, for example:

- name: CI Pipeline

- 

- on:

- push:

- branches: \[ main \]

- pull_request:

- 

- jobs:

- build:

- runs-on: ubuntu-latest

- 

- steps:

- \- uses: actions/checkout@v3

- 

- \- name: Set up Python

- uses: actions/setup-python@v4

- with:

- python-version: \'3.10\'

- 

- \- name: Install dependencies

- run: pip install -r requirements.txt

- 

- \- name: Run tests

- run: pytest

- Added a tests/ folder with at least one simple test file, e.g. tests/test_app.py, to validate core functionality or health checks.

- Pushed changes and observed the **CI pipeline**:

  - Confirmed that workflows trigger on push/PR.

  - Fixed any issues until the pipeline turned green.

- Laid the groundwork for **CD (continuous deployment)**:

  - Designed how this workflow could be extended to:

    - deploy automatically to Streamlit Cloud,

    - update a Hugging Face Space,

    - or trigger a container rebuild and redeploy.

I now see how to scale this into a more robust pipeline with steps like linting, type checking, test suites, and deployment jobs.

**Artifacts:**

- ci_cd_pipeline.yaml (or main.yml) --- a live CI configuration file under .github/workflows/.

- tests/ --- a basic test suite that can grow with the project.

------------------------------------------------------------------------

**Overall outcome of Week 5 --- Deployment & CI/CD**

After Week 5 I:

- **Use Git/GitHub like a mid-level engineer**, not a casual user:

  - I work with feature branches, atomic commits, structured PRs, conflict resolution, tags, and releases.

  - My repositories follow a clean, reproducible structure appropriate for real-world ML projects.

  - I treat PRs as documentation of my thinking and design decisions.

- **Can rapidly build a working Streamlit front-end for an ML model**:

  - Accepting user inputs,

  - calling a model for predictions,

  - rendering outputs and visualizations,

  - with a structured layout (sidebar, sections, tabs) instead of a one-page script.

- **Can design a more "product-like" Streamlit interface**:

  - Using Session State, tabs, file uploaders, SHAP visual sections, and export buttons.

  - Creating something that looks and behaves like a real internal analytics tool, not just a demo.

- **Comfortably use Gradio for fast ML demos and Hugging Face Spaces**:

  - I know how to build simple and more complex Gradio UIs.

  - I support single predictions and batch predictions via CSV.

  - I can prepare the exact structure needed for deployment to Spaces (app.py, requirements.txt, README.md).

- **Can containerize my ML app with Docker**:

  - I write Dockerfiles for Python-based ML apps.

  - I build images and run containers locally.

  - I understand how to keep images lean and how to avoid shipping unnecessary artifacts.

- **Have a working CI pipeline with GitHub Actions**:

  - Every push/PR to main can automatically:

    - set up a Python environment,

    - install dependencies,

    - run tests.

  - I understand how to extend this into CD for various hosting targets.

- **Own a complete deployment toolkit of artifacts that I can show to employers or reuse across projects**:

  - git_workflow_demo.md --- my Git/PR workflow and standards.

  - streamlit_basic_app.py --- a minimal, clean ML UI.

  - streamlit_advanced_app.py --- a more advanced, stateful interface with uploads and SHAP.

  - gradio_app.py --- Gradio app ready for Hugging Face Spaces.

  - Dockerfile + docker_run_instructions.md --- containerization of the ML service.

  - ci_cd_pipeline.yaml + tests/ --- a functioning CI pipeline for Python-based ML projects.

Week 5 effectively moved my profile from "data scientist working in notebooks" to someone who can **package, ship, and maintain** an ML application in a realistic engineering environment.

# Week 6 --- Excel, Tableau & Business Analytics {#week-6-excel-tableau-business-analytics}

**6 days × 7 hours**

In Week 6 I focused on the **classical BI / business analytics stack**: Excel, Power Query, PivotTables, Tableau, and core business metrics (LTV, CAC, cohorts, funnels, unit economics). The goal was to be able to move fluently between **spreadsheet analysis, BI dashboards, and business storytelling** --- and to think in terms of revenue, retention, and profitability, not just rows and columns.

------------------------------------------------------------------------

**1. Excel as a full analytical tool, not just a spreadsheet**

By the end of this week I was using **Excel as a serious analytics environment** --- especially for quick ad-hoc analysis, financial-style reporting, and manager-facing dashboards.

I confidently:

- Use key lookup and aggregation functions:

  - VLOOKUP, **XLOOKUP**, and **INDEX + MATCH** for robust lookups.

  - SUMIFS, COUNTIFS, AVERAGEIFS for segmented KPIs and multi-criteria calculations.

- Work with **logic and text/date transformations**:

  - Build classification logic with nested IF, AND, OR (e.g. low/mid/high revenue segments).

  - Use text functions (LEFT, RIGHT, MID) to split and normalize fields (e.g. emails, addresses).

  - Use date functions (YEAR, MONTH, EOMONTH, etc.) to construct time-based attributes (quarter, year-month, day of week).

- Use **dynamic array functions** in modern Excel:

  - UNIQUE, FILTER, SORT, SEQUENCE to create dynamic ranges and generate date sequences.

- Use **modern power functions**:

  - XLOOKUP as a safer replacement for VLOOKUP.

  - LET and LAMBDA to encapsulate logic into reusable custom formulas.

In practice, I:

- Cleaned a realistic **customer / transaction table** with columns like:

  - Customer_ID, Date, Revenue, Category, City.

- Performed 20+ targeted tasks, including:

  - Lookups by ID/SKU with both VLOOKUP and INDEX MATCH.

  - 2D lookups (row + column).

  - Time-based exploration (difference between orders, day of week, quarter, YYYY-MM keys).

  - Splitting addresses into city/street and normalizing emails.

  - Classifying customers into revenue bands via logical formulas.

  - Creating dynamic lists and filters via UNIQUE, FILTER, SORT, SEQUENCE.

- Built a **mini-Excel dashboard** with:

  - Filters and slicers,

  - Charts,

  - A simple KPI block (total revenue, average basket, a proxy for retention).

**Artifact:**

- excel_formulas_showcase.xlsx --- a "showcase" workbook with:

  - Realistic formula examples,

  - A small dashboard,

  - And examples that map directly to common business questions.

------------------------------------------------------------------------

**2. Power Query: ETL inside Excel**

I learned to build a **small but real ETL pipeline inside Excel** using Power Query, which is extremely useful in environments where Python/SQL aren't always available.

Now I can:

- Import and combine multiple data sources:

  - Load **multiple CSV files** from a folder and combine them via **"Combine Files"**.

  - Append data from multiple time periods or sources into one coherent table.

- Clean and transform data in a reproducible way:

  - Remove nulls, trim and clean text, convert data types, and replace errors.

  - Split columns (e.g. City → City / Country), compute new metrics (e.g. Revenue per item).

  - Group and aggregate (e.g. total revenue per month).

- Merge and append:

  - Perform **Merge** queries on keys like CustomerID.

  - **Append** different sales periods into a single, consistent dataset.

- Load results into:

  - An Excel table for direct work,

  - And the **Data Model**, ready for PivotTables or other BI tools.

Most importantly, the entire pipeline is **refreshable with one click** (Refresh All), which brings the workflow closer to "mini ETL in Excel" instead of manual copy--paste.

**Artifact:**

- An Excel file with the Power Query pipeline + saved **M scripts**:

  - A reproducible ETL flow from raw CSVs to a clean, analysis-ready table.

------------------------------------------------------------------------

**3. PivotTables: mid-level BI analysis directly in Excel**

I upgraded my PivotTable skills from "basic summarization" to **mid-level BI analysis**:

I can now:

- Build PivotTables for revenue, categories, segments, cities:

  - Use multiple aggregations (sum, average basket size, number of orders).

  - Slice and dice by month, category, client segment, etc.

- Design a **cohort analysis** in Excel:

  - Determine each customer's **first purchase month** (cohort_month).

  - Build a PivotTable where:

    - Rows = cohort month,

    - Columns = months since cohort start,

    - Values = retention (distinct active customers per period).

- Build a **Manager Dashboard** in Excel that:

  - Combines PivotTables, charts, and slicers into a coherent view.

  - Shows:

    - Sales trends,

    - Performance by category,

    - Segmentation metrics (e.g. revenue by customer segment and city),

    - High-level KPIs at the top.

**Artifact:**

- excel_pivot_dashboard.xlsx --- a workbook with:

  - Multiple PivotTables,

  - Basic cohort analysis,

  - Charts,

  - And a manager-style dashboard driven by slicers and filters.

------------------------------------------------------------------------

**4. Tableau I: fundamental dashboards, filters, and visual design**

I then moved into **Tableau** to build more polished, interactive dashboards.

After this part, I can:

- Connect Tableau to data sources (Excel/CSV) and define:

  - Relationships between tables (sales, customers, products).

  - Dimensions vs measures correctly.

- Build a variety of core visualizations:

  1.  Line chart --- revenue over time (by month).

  2.  Bar chart --- revenue by category.

  3.  Pie chart --- used once, mostly to understand why it's usually not ideal.

  4.  Heatmap --- cities × categories.

  5.  Scatter plot --- average basket vs number of purchases.

  6.  Histogram --- distribution of revenue or order value.

  7.  Boxplot --- spread across segments.

  8.  TreeMap --- revenue share by category.

  9.  KPI tiles (big-number style metrics).

  10. Map visualization --- geographic patterns.

- Add:

  - Filters (date, category, city),

  - Parameters (e.g. "Top N categories/customers"),

  - And assemble them into a single **clean dashboard** with coherent layout, titles, and interaction.

**Artifact:**

- tableau_dashboard.twbx --- a packaged Tableau workbook with:

  - Core views,

  - Filters & parameters,

  - And a first, structured dashboard.

------------------------------------------------------------------------

**5. Tableau II: LOD expressions, table calculations & interactive actions**

I then moved to **advanced Tableau features**, making dashboards that are closer to what a mid-level BI analyst would deliver.

I now:

- Use **LOD (Level of Detail) expressions** such as:

  - { FIXED Customer_ID : SUM(Revenue) } --- total revenue per customer, independent of view filters.

  - { INCLUDE Category : AVG(Revenue) } --- category-level averages overlayed on a finer-grain view.

  - { EXCLUDE Month : SUM(Revenue) } --- aggregations at higher levels, ignoring certain dimensions.

- Work with **table calculations**:

  - Rolling 3-month averages.

  - Percent of total by category or segment.

  - Ranking (e.g. rank categories by revenue within segments).

- Add **dashboard actions**:

  - Highlight actions.

  - Filter actions: clicking on a bar in one chart updates other views dynamically.

  - URL actions: linking from a dashboard element to an external customer or product page.

- Build a **final analytical dashboard** that includes:

  - KPI block (high-level metrics).

  - Trends over time.

  - Category and segment breakdowns.

  - Map.

  - Detailed table with drill-down.

  - Interactive behavior via clicks and filters to explore the data like a real BI tool in production.

**Artifact:**

- tableau_advanced_dashboard.twbx --- a more sophisticated dashboard with:

  - LOD expressions,

  - Table calculations,

  - And interactive actions.

------------------------------------------------------------------------

**6. Business analytics: thinking in KPIs, funnels, cohorts, unit economics**

The last part of the week focused on **business thinking** --- using data to understand product economics and customer behavior, not just to generate charts.

I now confidently work with:

- **Funnels**:

  - Define steps like:

    - Visits → Product views → Add to cart → Purchase.

  - Compute:

    - Conversion at each step,

    - Drop-off between steps,

    - Overall conversion from top to bottom.

  - Interpret where the funnel "leaks" and where optimization has the highest leverage.

- **Retention cohorts**:

  - Reuse the cohort logic (similar to earlier weeks) but:

    - Segment by traffic source or customer segment.

    - Interpret retention curves (how quickly cohorts decay, which segments retain better).

- **LTV & unit economics**:

  - Calculate:

    - ARPU (Average Revenue Per User),

    - LTV over time (based on cumulative revenue or retention),

    - CAC (Customer Acquisition Cost),

    - Churn and retention,

    - Margins and unit economics.

  - Compute key ratios:

    - **LTV/CAC**,

    - Breakeven points,

    - Marginal profit at customer or segment level.

- **Business storytelling**:

  - Assemble a 1-page **business analytics report** in a consulting style:

    - **Current State** --- what the data says today.

    - **Insights** --- where we are losing money/users, which cohorts are healthy, which aren't.

    - **Actions** --- what I would recommend:

      - Which segments deserve more investment.

      - Where product/UX changes may improve funnel conversion.

      - How to target campaigns to increase retention or ARPU.

**Artifact:**

- business_analytics_report.md --- a concise narrative covering:

  - KPI overview,

  - Funnel and cohort insights,

  - LTV / CAC / unit economics,

  - Concrete recommendations in a language managers understand.

------------------------------------------------------------------------

**Overall outcome of Week 6 --- Excel + Tableau + Business Analytics**

After Week 6 I:

- **Use Excel as a serious analytics and reporting tool**:

  - I'm comfortable with advanced formulas, dynamic arrays, and building small but effective dashboards.

  - I can solve real segmentation and KPI tasks entirely in Excel when needed.

- **Build ETL-style workflows inside Excel using Power Query**:

  - I can ingest multiple files, clean and transform data, and maintain a refreshable pipeline.

  - This lets me deliver "automated" Excel reports for stakeholders without writing code.

- **Use PivotTables as a BI engine**:

  - I can create multi-level summaries, cohort tables, and manager dashboards that answer real business questions.

- **Create full dashboards in Tableau (from basic to advanced)**:

  - I understand the fundamentals (dimensions/measures, charts, filters).

  - I also use LOD expressions, table calculations, and interactive actions to build more sophisticated BI views.

- **Think and communicate like a business analyst**:

  - I understand LTV, ARPU, CAC, churn, retention, funnels, and unit economics.

  - I can quantify them from data and turn them into clear, actionable business recommendations.

- **Have a strong set of BI/business artifacts for my portfolio and interviews**:

  - excel_formulas_showcase.xlsx --- formulas + mini-dashboard.

  - Power Query-based Excel file --- a small ETL pipeline with one-click refresh.

  - excel_pivot_dashboard.xlsx --- PivotTables, cohort logic, and visual manager dashboard.

  - tableau_dashboard.twbx --- foundational Tableau dashboard.

  - tableau_advanced_dashboard.twbx --- advanced interactive dashboard with LOD and actions.

  - business_analytics_report.md --- a concise consulting-style business report based on KPIs and unit economics.

Week 6 consolidated my **BI / analytics side**: Excel, Tableau, and business KPIs --- making me comfortable both in technical tools and in the language of product and business decision-making.

# Week 7 --- Decision Theory & Business Thinking {#week-7-decision-theory-business-thinking}

**6 days × 7 hours**

In Week 7 I shifted from "person who builds models and dashboards" → to **"person who makes decisions with data."**

The focus was on:

- Expected value and cost-sensitive thinking,

- Risk and uncertainty,

- Bayesian reasoning,

- Utility and risk appetite,

- Product & business economics (LTV, CAC, funnels),

- Structuring arguments like a senior analyst/consultant.

Every day combined theory → Python/Excel practice → business cases → artifacts → written reflection.

------------------------------------------------------------------------

**1. Expected Value as the default language of decisions**

I stopped thinking only in terms of "accuracy/F1" and started to use **Expected Value (EV)** as a primary decision tool.

By the end of the day I could:

- Clearly work with **EV = Σ (probability × outcome)**:

  - Distinguish between "average outcome" and a **rational decision under uncertainty**.

  - Understand **positive vs negative EV**, and risk-neutral vs risk-averse attitudes.

- Solve **10+ EV exercises** in pure decision-theory style:

  - Product with profit vs loss scenarios and different probabilities.

  - Premium purchase probability vs expected gain.

  - Marketing campaign ROI under uncertainty.

  - EV of investments under multiple scenarios.

  - EV of model errors (balancing false alarms vs missed events).

Then I connected EV directly to **ML models**:

- Took a logistic regression model with predicted probabilities.

- Defined a **business value matrix** (example):

  - FP = −80 € (unnecessary discount / false alert)

  - FN = −250 € (lost customer / missed risk)

  - TP = +150 €

  - TN = 0 €

- For a range of thresholds, I computed:

  - Expected value per decision,

  - Built **EV vs threshold** curves,

  - Found the **economically optimal threshold** (not just "nice F1").

- Wrote business-style conclusions, e.g.:

"At threshold 0.67, expected profit per customer is maximized (≈+29 €), while a standard 0.5 threshold delivers only a marginal gain."

I also worked through a **mini-case**:\
"Should we launch a 5,000 € campaign?" --- incorporating:

- Conversion rates,

- Average order value,

- Retention impact,

- CAC,

- Uncertainty around estimates.

**Artifact:**

- expected_value_lab.ipynb --- EV exercises, EV-threshold curves for a model, and written business interpretations.

------------------------------------------------------------------------

**2. Cost-sensitive decisions: price of errors & economic optimality**

I learned to design models **around the cost of mistakes**, not just around symmetric metrics.

Now I can:

- Build and use a **cost matrix** for ML decisions (e.g. fraud detection):

  - FP (false alarm) might cost +5 € (manual check),

  - FN (missed fraud) might cost −900 € (fraud loss).

- Compare different thresholds:

  - Threshold optimized for **F1**,

  - Threshold optimized for **Expected Value**,

  - Threshold optimized for **minimum expected cost**.

- Construct **Cost Curves**:

  - X-axis: threshold

  - Y-axis: **expected cost per decision**

  - Choose threshold where expected cost is minimized (or EV is maximized).

- Train **cost-aware models**:

  - Use parameters like scale_pos_weight (or similar weighting strategies) to reflect the **cost asymmetry** between positive and negative classes.

  - Compare:

    - Classical metric performance (F1, ROC-AUC),

    - Expected cost,

    - Expected value.

- Translate this into **manager language**:

  - Explain why "better F1" does **not always mean** "more profit."

  - Show that sometimes a "worse" F1 model can be **economically superior**.

I also wrote up a mini-case for an **insurance company**:

- Defined a cost matrix for FP/FN in risk prediction.

- Designed how I'd approach the model, threshold selection, and final economic outcome.

- Showed the impact in terms of **risk and expected monetary effect**, not just "model quality."

**Artifact:**

- cost_sensitive_decisions.ipynb --- cost matrices, cost curves, threshold comparisons, and economic analysis of model performance.

------------------------------------------------------------------------

**3. Bayesian decisions: updating beliefs with new information**

I switched from a purely "frequentist intuition" to thinking in **Bayesian terms** when new information arrives.

Conceptually, I now clearly understand:

- **Prior** --- what I believed before seeing current evidence.

- **Likelihood** --- how probable the evidence is under different hypotheses.

- **Posterior** --- updated probability after seeing the evidence.

- The idea of **normalizing constant** and the logic behind **Naive Bayes**.

In practice, I:

- Solved \~10 **Bayes problems**, such as:

  - Probability of disease given a positive test (with imperfect sensitivity/specificity).

  - Probability that a client is premium given a high basket value.

  - Probability of churn given specific behavioral signals.

  - Fraud likelihood under different behavioral patterns.

- Built a simple **Naive Bayes model** on a real dataset:

  - Compared priors vs posteriors,

  - Saw how individual features update the belief.

- Practiced writing **clear posterior interpretations**, for example:

"Before the new signal, the probability of churn was 21%. After observing the latest behavior, the posterior probability increased to 47%, so our decision about proactive retention changes."

I also wrote a **business case** around:

"We received new information about the customer. How does our forecast change?"

Where I explicitly laid out:

- Prior → likelihood → posterior,

- And the resulting **business decision** (e.g. whether to proactively intervene or not).

**Artifact:**

- bayesian_decision_lab.ipynb --- Bayesian exercises, Naive Bayes example, and practical "before/after" posterior updates.

------------------------------------------------------------------------

**4. Utility theory: beyond money, towards risk & preferences**

I learned to model not just **money**, but **utility** --- how much value different outcomes actually bring under risk.

I now:

- Understand:

  - Expected **utility** vs expected money,

  - **Risk-neutral**, **risk-averse**, and **risk-seeking** attitudes,

  - **Diminishing marginal utility** (extra euro matters less when you already have a lot),

  - How **utility curves** shape rational decisions.

- Implemented and visualized three types of **utility curves**:

  1.  Linear (risk-neutral),

  2.  Concave (risk-averse),

  3.  Convex (risk-seeking).

- Built a small **utility decision model**:

  - Inputs: outcomes, probabilities, utility function.

  - Output: **expected utility** for each available action.

  - Decision: choose the action with **maximum expected utility**, not just maximum expected money.

- Applied this to scenarios like:

  - Investment decisions (safe vs risky projects),

  - Credit risk decisions,

  - ML thresholding when FN/FP have asymmetric **risk impact** beyond pure monetary loss.

I also wrote a **mini-case**:

"The company must choose an investment strategy. Which option is optimal from a utility perspective?"

Where I showed that the **economically highest-mean option** is not always preferred if risk and utility are considered.

**Artifact:**

- utility_decision_model.ipynb --- utility curves, expected utility calculations, and decision comparisons.

------------------------------------------------------------------------

**5. Economics & product thinking: tying decisions to product KPIs**

I connected decision theory to **real product and business analytics** --- the same language used by PMs and leadership.

I now confidently work with:

- **Core product/business KPIs**:

  - LTV (Customer Lifetime Value),

  - CAC (Customer Acquisition Cost),

  - Marginal profit,

  - ARPU,

  - Churn and retention,

  - Funnel stages and conversion,

  - Basic marketplace/unit economics.

- Built a full **conversion funnel**:

  - Stages: impressions → views → add-to-cart → checkout → purchase.

  - Computed:

    - Conversion at each step,

    - Drop-offs,

    - Overall conversion rate,

    - CPC, CPA where applicable.

- Calculated **unit economics**:

  - LTV,

  - CAC,

  - Payback period,

  - LTV/CAC ratio,

  - Marginal profit per customer/segment.

- Repeated **cohort analysis** with a product lens:

  - Compared retention across acquisition channels:

    - PPC vs organic vs referral.

  - Interpreted which cohorts are profitable and where the product leaks user value.

- Translated this into **PM-level recommendations**, answering:

"What 3 decisions would I recommend to a Product Manager?"

Examples:

- Reduce CAC where LTV/CAC is poor.

- Invest in retention for cohorts with strong potential.

- Optimize specific funnel steps with the biggest drop-offs and highest leverage.

**Artifact:**

- product_analytics_report.md --- a product analytics memo linking funnels, cohorts, LTV/CAC, and concrete product recommendations.

------------------------------------------------------------------------

**6. Case study day: thinking and writing like a senior analyst**

The final day was dedicated to **realistic business cases** and structured written communication.

I worked through two end-to-end cases:

**Case 1 --- "Why did revenue drop?"**

Analysis included:

- Segment breakdowns,

- Retention and cohort behavior,

- Funnel metrics,

- CPC/CAC trends,

- Unit economics,

- Possible external factors (seasonality, pricing, competition).

Outcome:

- A structured report with:

  - Root causes,

  - Quantified impact,

  - Concrete action plan.

**Case 2 --- "Should we launch this new feature?"**

Approach combined:

- ROI and payback,

- Expected Value,

- Expected Utility (risk profile),

- A/B test design considerations,

- Cost-sensitive logic (cost of launching vs not launching),

- Risk analysis.

Outcome:

- A **clear, structured recommendation**:

  - When it makes sense to launch,

  - Under which assumptions,

  - What risks remain and how to monitor them.

Both cases were documented in a **consulting-style** format:

- Problem → Analysis → Findings → Recommendations → Risks.

**Artifact:**

- case_solutions_week7.md --- written solutions to both cases, showing my reasoning and structure.

------------------------------------------------------------------------

**Overall outcome of Week 7 --- Decision Theory & Business Thinking**

After Week 7 I:

- **Stopped being "just a metrics person" and became a decision person.**\
  I don't stop at "F1 = 0.82" or "ROC-AUC = 0.91" --- I ask:

  - What should the business actually do?

  - Launch or cancel a campaign?

  - Raise or lower the threshold?

  - Focus on retention or acquisition?

  - Approve or reject a risky segment?

  - Launch a feature or delay it?

- **Use Expected Value as my default language for rational choices.**\
  I can:

  - Compute EV for products, campaigns, investments, and model strategies.

  - Evaluate expected gains and losses instead of relying on intuition.

  - Apply EV to model thresholds and compare EV vs accuracy/F1.

  - Choose thresholds that maximize expected profit or minimize expected loss.

  - Write business statements like:

"At threshold 0.67, expected profit per customer is 6--7× higher than at the default 0.5 threshold."

- **Design and explain cost-sensitive decisions.**\
  I:

  - Build cost matrices (FP/FN/TP/TN) for the specific business context.

  - Recalculate optimal thresholds based on expected cost/EV, not just metrics.

  - Construct Cost Curves to visualize cost vs threshold.

  - Train and evaluate models with cost-weighted losses.

  - Explain clearly why a higher F1 does **not necessarily** mean better financial performance.

- **Think in Bayesian terms when information is incomplete.**\
  I understand and apply:

  - Prior → likelihood → posterior updates.

  - How new signals (behavior, test results, transactions) change our belief.

  - Use cases like disease probability, churn, premium status, fraud risk.

  - Show concretely: "Probability changed from 0.21 to 0.47 --- here's why the decision changes."

  - Use Bayesian reasoning as a mental model for uncertain, incremental information.

- **Factor in utility and risk appetite, not just raw money.**\
  I:

  - Distinguish risk-neutral vs risk-averse vs risk-seeking behavior.

  - Build and use utility curves (linear, concave, convex).

  - Compute **expected utility** and choose decisions that reflect realistic risk preferences.

  - Demonstrate cases where lower expected profit but lower risk is actually optimal for the company.

- **Tie everything back to product and business analytics.**\
  I comfortably work with:

  - LTV, CAC, ARPU, churn, retention, funnels, payback, unit economics.

  - Build funnels and cohorts, interpret where value is created or lost.

  - Connect model decisions and thresholds to LTV/CAC and product economics.

  - Provide specific, actionable recommendations to PMs and business stakeholders.

- **Solve business cases at a strong intermediate / near-senior level.**\
  On realistic cases I can:

  - Decompose the problem,

  - Choose the right metrics and frameworks (EV, Bayes, utility, LTV/CAC),

  - Provide clear, prioritized recommendations,

  - Explicitly list risks and assumptions.

- **Have a set of "thinking + business" artifacts for my portfolio and interviews:**

  - expected_value_lab.ipynb --- EV analysis for products and model thresholds.

  - cost_sensitive_decisions.ipynb --- cost matrices, cost curves, and economic threshold tuning.

  - bayesian_decision_lab.ipynb --- Bayesian updates and Naive Bayes illustrations.

  - utility_decision_model.ipynb --- expected utility and risk-sensitive decisions.

  - product_analytics_report.md --- product analytics, economics, and PM-style recommendations.

  - case_solutions_week7.md --- two fully worked business cases in consulting format.

Week 7 effectively **connected my technical analytics skills to decision-making, product thinking, and economic impact**, which is exactly what companies expect from a strong data analyst.

# Week 8 --- System Design & Interview Mode {#week-8-system-design-interview-mode}

**6 days × 7 hours**

In Week 8 I switched into **"senior mode"**: not just building models or dashboards, but thinking like someone who designs **end-to-end data & ML systems** and can **explain them clearly in interviews**.

Focus areas:

- ML system architecture and production pipelines

- Data pipelines and orchestration (ETL/ELT, DAGs)

- Monitoring, drift, model degradation, feedback loops

- MLOps: serving, versioning, deployment strategies

- Full SQL/ML/system design interview prep

- Project storytelling (STAR), "Tell me about a project," senior-level structure

Every day: theory → practice → architecture/acts → interview questions → reflection.

------------------------------------------------------------------------

**Day 1 --- ML System Architecture (Models in Production)**

**Goal:**\
Understand how real ML systems are built in companies: from raw data to deployed, monitored models.

I focused on:

- **Core building blocks:**

  - Ingestion layer (data sources, batch/stream inputs)

  - Feature store (offline vs online features)

  - Model training pipeline

  - Experiment tracking (e.g. MLflow-style)

  - Model registry & versioning

  - Model serving (batch + real-time)

  - Monitoring & feedback loops (drift, performance, re-training)

**Study:**

- 365 Data Science modules on:

  - Production ML / Data Engineering / Pipelines

  - Batch vs real-time predictions

  - Data validation (Great Expectations-like checks)

  - Model drift vs data drift

  - A/B testing of models

  - Automated retraining pipelines

- YouTube / tech blogs:

  - Uber Michelangelo

  - Netflix personalization architecture

  - Airbnb Zipline (feature store)

From these I wrote down **10 concrete ideas** about how large companies design their ML platforms.

**Practice (Architecture Design):**

I designed architecture diagrams for **my own ML project**:

1.  **End-to-end data flow:**

    - Raw data → ETL/cleaning → feature engineering

    - Feature store / metadata layer

    - Training pipeline (experiments, metrics, artifacts)

    - Model registry (versions, stages)

    - Serving (batch jobs, API service)

    - Monitoring + feedback → triggers for retrain

2.  **Key components explicitly marked:**

    - Storage (data lake, warehouse, Parquet, S3-like)

    - Compute (jobs, workers, API instances)

    - Batch jobs vs real-time scoring API

    - Alerting & logging

3.  **Two separate architectures:**

    - **Batch inference system** (e.g. nightly customer scoring)

    - **Real-time system** (scoring via an online API)

I drew them in diagrams.net / draw.io and wrote a structured explanation.

**Mini-interview practice:**

I answered \~10 "system" questions out loud, e.g.:

- How would you implement online features?

- When do you choose batch vs streaming?

- How do you reduce latency for real-time predictions?

- How would you choose between Redis / Postgres / Parquet / S3?

- How do you structure monitoring for this system?

**Artifacts:**

- ml_system_architecture.png --- architecture diagram(s)

- architecture_explanation.md --- written explanation of the system design

**Reflection:**

- Where are the bottlenecks in my design (data latency, serving, retraining)?

- What should be automated (data validation, retraining, deployment, alerts)?

------------------------------------------------------------------------

**Day 2 --- Data Pipelines (ETL/ELT, Orchestration, Batch vs Stream)**

**Goal:**\
Think like a **basic data engineer**: design robust data pipelines that feed ML/analytics.

**Study:**

- DataCamp: Data pipelines / Data engineering:

  - ETL vs ELT

  - Workflow management & scheduling

  - Dependency graphs, retries, monitoring

- 365 Data Science: Data Engineering:

  - Airflow DAG concepts

  - Data partitioning

  - Data lineage

  - Idempotency (safe re-runs)

**Practice (Mini-ETL & DAG Design):**

1.  **Python mini-ETL (no Airflow yet):**

    - extract → load CSV files

    - transform → clean, feature engineering, aggregates

    - load → save as Parquet (or another efficient format)

    - log → write timestamp + status for each run

2.  **Data quality checks:**

    - Missing value checks

    - Distribution sanity checks (basic stats / histograms)

    - Shape consistency between steps

    - Simple schema drift checks (columns, dtypes)

3.  **DAG design (Airflow-style):**

I sketched a DAG with tasks like:

- task_load

- task_clean

- task_feature

- task_train

- task_score

Then wrote **pseudo-Airflow code**:

with DAG(\'daily_training\', schedule_interval=\'@daily\') as dag:

load = PythonOperator(\...)

clean = PythonOperator(\...)

features = PythonOperator(\...)

train = PythonOperator(\...)

score = PythonOperator(\...)

load \>\> clean \>\> features \>\> train \>\> score

**Artifacts:**

- mini_etl.py --- simple ETL script with logging

- pipeline_dag_design.md --- DAG diagram & explanation (tasks, dependencies, failure points)

**Reflection:**

- Where can data failures happen (ingestion, schema change, null explosions)?

- How would I implement retry logic and alerting for a daily pipeline?

------------------------------------------------------------------------

**Day 3 --- Monitoring (Drift, Degradation, Feedback, Alerts)**

**Goal:**\
Learn how to **monitor models after deployment**, not just at training time.

Focus on:

- **Data drift** (input distributions change)

- **Concept drift** (relationship between X and Y changes)

- Model performance degradation

- Drift metrics and alert thresholds

- Online vs offline monitoring

**Study:**

From 365 + blogs I summarized:

- Definitions of data drift vs concept drift

- Which metrics to track:

  - Input statistics over time (means, stds, distributions)

  - **PSI (Population Stability Index)**

  - Performance metrics over time (ROC-AUC, precision, recall, F1)

  - Prediction probability distributions

  - Feature importance or SHAP distribution drift

- When and how to trigger retraining

**Practice (Drift & Degradation):**

1.  **Historical vs Current data:**

    - Worked with two datasets:

      - Historical (training / previous period)

      - New batch (recent production-like data)

2.  **Drift checks:**

    - Mean & std comparison per feature

    - Distribution comparison (e.g. KS-test)

    - Manual PSI computation for key features

3.  **Model degradation:**

    - Compared historical vs recent:

      - ROC-AUC

      - Precision / recall

      - F1

      - Output probability distribution shift

4.  **Monitoring "dashboard":**

In a notebook I built a monitoring view that shows:

- Drift metrics per feature (including PSI)

- Performance trend over time

- Change in feature importance / SHAP profiles

- Simple visual alerts for "in red" metrics

5.  **Alert rules:**

I defined thresholds like:

- PSI \> 0.2 → **warning**

- PSI \> 0.3 → **alert: review / retrain candidate**

- ROC-AUC drop \> 10% vs baseline → **alert: model degradation**

**Artifacts:**

- monitoring_dashboard.ipynb --- drift & degradation analysis notebook

- drift_metrics.md --- explanation of PSI, drift checks, and alert thresholds

**Reflection:**

- What is more common in my domain: data drift or concept drift?

- Under what conditions should I retrain, and when is it better to investigate first?

------------------------------------------------------------------------

**Day 4 --- MLOps (Serving, Versioning, Deployment Strategies)**

**Goal:**\
Understand the core of **MLOps**: how models are packaged, versioned, deployed, and rolled out safely.

**Study:**

From 365 + blogs I consolidated:

- Model as an **artifact** (not just code)

- Model & experiment tracking (MLflow-like)

- Model registry & versioning

- API-based model serving

- Caching & scalability basics

- Latency and throughput considerations

- Deployment strategies (blue/green, canary, shadow)

**Practice:**

1.  **MLflow-style experiment tracking:**

    - Logged:

      - Parameters (hyperparameters, feature sets)

      - Metrics (ROC-AUC, F1, EV, etc.)

      - Artifacts (plots, model files)

2.  **Model registry:**

    - Registered a model as **version 1** and then **version 2** (e.g. improved features/hyperparameters).

    - Documented when and why each version should be promoted.

3.  **Model serving (API simulation):**

    - Built a simple **FastAPI** app:

      - POST /predict endpoint accepting JSON of features

      - Loads a trained model artifact

      - Returns prediction (label/probability)

    - Ran it with uvicorn to simulate a real service.

4.  **Deployment strategies (conceptual design):**

    - **Blue/Green**:

      - Two environments (current vs new). Switch traffic after validation.

    - **Canary**:

      - Gradual rollout (e.g. 5--10% of traffic) to the new model, monitor metrics, then increase.

    - **Shadow**:

      - New model receives real traffic **in parallel**, but its predictions don't affect users; used only for evaluation.

    - Compared pros/cons specifically for **ML** (risk of hidden biases, unknown behavior on edge cases, etc.).

**Artifacts:**

- fastapi_app.py --- minimal prediction API example

- mlops_demo.md --- experiment tracking + registry + deployment strategy notes

**Reflection:**

- Why is **shadow deployment** often the safest first step for ML?

- When would I choose blue/green vs canary vs shadow for a particular project?

------------------------------------------------------------------------

**Day 5 --- SQL Interview Day (Full Mock Exam)**

**Goal:**\
Simulate a **real SQL interview** that touches all important skills:

- JOINs

- CTEs

- Window functions

- Analytics queries

- Cohorts & KPI queries

**Practice:**

1.  **10 SQL tasks (\~2 hours):**

Categories:

- 2 JOIN problems (including non-trivial join logic)

- 2 CTE problems (multi-step transformations)

- 2 window function tasks (ranking, partitions, frames)

- 2 analytical queries (aggregates, group comparisons, retention/KPI)

- 1 cohort problem

- 1 KPI / LTV query

All solutions were written in one structured file.

2.  **SQL case (\~2 hours): "Why did revenue drop?"**

I treated this as a mini consulting project:

- Designed queries to:

  - Slice revenue by segment, region, channel, cohort, product

  - Look at order volume vs AOV changes

  - Analyze retention vs acquisition

- Produced:

  - SQL code

  - Simple charts (even if just conceptually described)

  - Clear written conclusions

3.  **Theory review (\~1 hour):**

    - Indexing basics (when and why)

    - Query plans & cost considerations

    - Anti-joins and semi-joins patterns

    - Group-by patterns for common business questions

4.  **Self-interview (\~1.5 hours):**

I answered out loud \~20 SQL questions, such as:

- Difference between RANK vs DENSE_RANK vs ROW_NUMBER

- What is CTE materialization?

- What is a window frame?

- What does CROSS JOIN actually do?

- When to use window functions vs subqueries vs joins?

**Artifact:**

- sql_interview_solutions.md --- full set of solved tasks, case queries, and theory notes

**Reflection:**

- Which SQL problem was the hardest (and why)?

- Which topics need another pass before real interviews (e.g. performance tuning, tricky window functions)?

------------------------------------------------------------------------

**Day 6 --- ML Interview + System Design + Storytelling**

**Goal:**\
End the bootcamp in **full interview mode**:

- ML theory questions

- System design questions

- "Tell me about a project"

- STAR stories

- Demonstrating senior-style structure and clarity

**Block 1 --- ML Interview (\~3 hours):**

I practiced answering \~20 ML questions aloud (1--1.5 minutes per answer), including:

- Bias vs variance

- Regularization and why it matters

- Cross-validation (what, why, how)

- How Logistic Regression works (intuition, decision boundary, log-odds)

- How Decision Trees work (splits, impurity, depth)

- Why Random Forest improves over a single tree

- XGBoost logic in a few sentences (gradient boosting, additive trees, residuals)

- Class imbalance and appropriate strategies

- PR-AUC vs ROC-AUC and when PR-AUC is more informative

- Threshold selection as a **business** decision

- Overfitting: causes, detection, prevention

- Feature selection and regularization

- Difference between L1 and L2

- Permutation importance vs built-in importance

- SHAP global vs local interpretation

- Model drift and pipeline design

- Train/test leakage (examples, how to avoid)

- When Logistic Regression is better than a tree, and vice versa

- Basics of hyperparameter optimization (grid, random, Bayesian)

**Block 2 --- System Design Interview (\~2 hours):**

I walked through 10 system design tasks, using a structured approach every time:

- Design:

  - Fraud detection system

  - Recommendation system

  - Real-time prediction API

  - Batch scoring pipeline

  - Data warehouse for analytics

  - Event-driven architecture

  - Feature store

  - Logging pipeline

  - Monitoring & alerting setup

  - A/B testing platform

For each:

1.  Clarify requirements

2.  High-level architecture

3.  Data flow & storage

4.  Bottlenecks & scaling

5.  Monitoring & failure modes

6.  Trade-offs

**Block 3 --- Storytelling & Communication (\~1.5 hours):**

I prepared **usable interview stories**:

1.  **Project pitch** --- "Tell me about a project"

    - 3 versions:

      - 60-second

      - 2-minute

      - 5-minute

Each version highlights:

- Business problem

- Data & methods

- Architecture / pipeline

- Results & impact

- Lessons learned

2.  **STAR answers (3+ stories):**

    - A difficult problem I solved

    - A conflict or inconsistency in data and how I resolved it

    - A strong analytical insight that changed the business direction

Using **STAR** (Situation, Task, Action, Result) to keep stories crisp.

3.  **"How do you think as an analyst?" questions:**

    - How I structure open-ended problems

    - How I define success metrics

    - How I generate and prioritize hypotheses

    - How I validate results and recommend actions

**Block 4 --- Final document (\~30 minutes):**

- interview_master_document.md --- my consolidated preparation file containing:

  - ML questions & my structured answers

  - SQL theory & solutions

  - System design frameworks

  - STAR stories

  - 1/2/5-minute project pitches

**Reflection (\~30 minutes):**

- Which questions still create stress or hesitation?

- Which answers need more concrete numbers or examples?

- What should I rehearse regularly before real interviews?

------------------------------------------------------------------------

**Week 8 Outcome --- System Design & Interview Mode**

After Week 8 I:

- **Think about my projects as real ML systems, not just notebooks.**

I can explain:

- The full lifecycle: **ingestion → validation → feature store → training → model registry → serving → monitoring → feedback → retraining**.

- Batch vs real-time predictions and their trade-offs.

- Offline vs online features and why training--serving skew matters.

- Where data drift and model drift come from and how to detect them.

- How a model lives after deployment: experimentation, rollout, monitoring, and replacement.

<!-- -->

- **Design data pipelines like a basic data engineer.**

I can:

- Sketch an ETL/ELT pipeline from raw data to clean features in storage (e.g., Parquet, warehouse).

- Define a DAG: which tasks depend on which, what can run in parallel, where the failure points are.

- Reason about Airflow-like orchestration: schedules, retries, idempotency.

- Add basic data monitoring into the pipeline: null checks, schema checks, batch size anomalies.

<!-- -->

- **Know how to monitor models post-deployment.**

I understand:

- The difference between **data drift** (inputs change) and **concept drift** (X→Y relationship changes).

- Which metrics to track (PSI, feature distributions, ROC-AUC over time, precision/recall trends, prediction distribution).

- How to define thresholds, e.g.:

  - PSI \> 0.2 → warning

  - PSI \> 0.3 or \>10% drop in ROC-AUC → serious alert / retrain candidate.

- How to put these into a simple monitoring dashboard and decide when the model is no longer trustworthy.

<!-- -->

- **Understand the core of MLOps: serving, versioning, deployment strategies.**

I:

- Treat the model as an **artifact** with versions and metadata, not as a one-off script.

- Know how to track experiments and register models (MLflow-style).

- Can sketch and implement a basic prediction API (FastAPI + POST /predict).

- Understand deployment patterns (blue/green, canary, shadow) and when each is appropriate for ML.

- Can explain why **shadow deployment** is often the safest first step: full real traffic, zero user impact.

<!-- -->

- **Am ready for real SQL interviews.**

I've:

- Solved a set of JOIN, CTE, window, cohort, and KPI problems in a compact "exam" format.

- Worked through a SQL revenue-drop case: queries + charts + conclusions.

- Reviewed indexing, query optimization, anti-joins, group-by patterns.

- Practiced answering 20+ SQL theory questions out loud.

- Captured everything in sql_interview_solutions.md as a reusable study pack.

<!-- -->

- **Am ready for ML interviews and can speak like an experienced practitioner.**

I can clearly answer:

- Core topics: bias/variance, overfitting, regularization, cross-validation, leakage.

- How Logistic Regression, trees, Random Forest, and XGBoost work at a conceptual level.

- Class imbalance strategies and when PR-AUC matters more than ROC-AUC.

- Why threshold choice is a **business** decision.

- L1 vs L2, permutation importance vs built-in, SHAP global vs local.

- How an ML pipeline should look to avoid leakage and maintain reproducibility.

<!-- -->

- **Can discuss system design for data/ML like a strong intermediate/senior.**

I can sketch and reason about architectures for:

- Fraud detection systems,

- Recommendation engines,

- Real-time and batch scoring,

- Data warehouses and feature stores,

- Logging and monitoring pipelines,

- A/B testing platforms.

And I do it systematically: requirements → architecture → data flow → bottlenecks → scaling → monitoring → trade-offs.

- **Can "sell" my projects and thinking on interviews.**

I:

- Have 60-s, 2-min, and 5-min versions of my main project story.

- Use STAR to tell stories about tough problems, messy data, and impactful insights.

- Can answer "How do you structure problems?", "How do you generate and validate hypotheses?", "How do you decide what to do next?" in a structured way.

- Show a clear line from **problem → hypothesis → analysis → decision → business impact**.

<!-- -->

- **Have a single master reference for all interview prep.**

My interview_master_document.md now contains:

- ML Q&A

- SQL Q&A

- System design frameworks

- STAR stories

- Project pitches

This week turns the entire 10-week bootcamp into something that is not just **skills** but a **coherent interview-ready narrative** --- from hands-on pipelines and models to system design, business thinking, and senior-level communication.

[]{#_Toc232949722 .anchor}Week 9 --- Executive Communication, Project Presentation & Analytical Storytelling\
6 days × 7 hours

In Week 9 I focused on the final layer that separates a technically capable analyst from a strong applied data scientist who can operate professionally inside real organizations:

the ability to communicate systems, explain analytical reasoning, present projects clearly, and translate technical work into business-oriented narratives.

The objective of this week was not to learn new algorithms or tools, but to master:\
· executive communication,\
· technical storytelling,\
· architecture explanation,\
· stakeholder-oriented presentation,\
· and interview-level analytical communication.

By this point in the bootcamp I already had:\
· Python,\
· Pandas,\
· SQL,\
· statistics,\
· ML,\
· feature engineering,\
· deployment,\
· BI,\
· business analytics,\
· and system design.

Week 9 unified all of them into:

professional analytical communication

This week transformed portfolio projects from:\
· "technical repositories"\
into:\
· complete analytical case studies suitable for:\
· recruiters,\
· technical interviews,\
· managers,\
· executives,\
· and portfolio presentation environments.

The week focused heavily on:\
· verbal explanation,\
· architecture walkthroughs,\
· visual storytelling,\
· structured thinking,\
· project defense,\
· and executive summarization.

Every day included:\
· communication theory,\
· project restructuring,\
· presentation exercises,\
· mock walkthroughs,\
· business framing,\
· and written reflection.

Day 1 --- Executive Storytelling & Project Narrative Structure

Goal:\
Learn how to structure technical projects as clear business narratives instead of disconnected technical steps.

I focused on:\
· how senior analysts explain projects,\
· how consulting-style storytelling works,\
· how to move from:\
· "here is code"\
to:\
· "here is the business problem, analytical reasoning, and outcome."

Study:\
· Executive storytelling structure:\
· Problem\
· Context\
· Data\
· Method\
· Results\
· Business impact\
· Risks / limitations\
· Next steps

· Consulting-style communication:\
· McKinsey / BCG-style structured narratives\
· Pyramid Principle thinking\
· Executive summary logic\
· Decision-oriented explanation

· Common interview communication mistakes:\
· over-explaining technical details,\
· jumping into code too quickly,\
· failing to explain business relevance,\
· poor structure and pacing.

Practice:\
For EACH portfolio project I created:\
· 60-second explanation\
· 2-minute walkthrough\
· 5-minute deep explanation

For each version I practiced:\
· simplifying technical language,\
· reducing noise,\
· focusing on impact,\
· maintaining logical flow,\
· and explaining trade-offs clearly.

I also practiced:\
· speaking aloud without reading,\
· using architecture visuals while speaking,\
· and maintaining calm pacing.

Projects included:\
· Healthcare Data Cleaning\
· Retail EDA\
· Market Mood Forecasting\
· Hydraulic Predictive Maintenance\
· Telecom Churn Dashboard\
· Freight Transportation Database\
· Medical Insight Explorer Agent\
· About Me Portfolio Schema

Artifacts:\
· project_pitch_library.md\
· executive_storytelling_framework.md\
· structured_project_walkthroughs.md

Reflection:\
· Which projects are easiest to explain?\
· Which projects become too technical too quickly?\
· Which explanations sound "academic" instead of operational?

Day 2 --- Technical Presentation Design & Analytical Slide Architecture

Goal:\
Learn to design presentations that communicate analytical systems clearly and professionally.

I focused on:\
· slide structure,\
· information hierarchy,\
· visual clarity,\
· dashboard integration,\
· and executive readability.

Study:\
· Principles of presentation design:\
· visual hierarchy,\
· spacing,\
· typography,\
· consistency,\
· contrast,\
· and slide pacing.

· Technical storytelling principles:\
· architecture first,\
· methodology second,\
· results third,\
· recommendations last.

· Common mistakes:\
· overcrowded slides,\
· excessive text,\
· weak KPI emphasis,\
· inconsistent formatting,\
· unclear charts.

Practice:\
For each project I built:\
· executive summary slides,\
· architecture overview slides,\
· methodology slides,\
· KPI/result slides,\
· and future improvement sections.

I standardized:\
· title sizing,\
· section spacing,\
· icon placement,\
· dashboard screenshot placement,\
· color consistency,\
· footer formatting,\
· and section progression.

I practiced creating:\
· "one-slide executive summaries"\
that explain an entire project quickly.

I also:\
· redesigned weaker slides from older projects,\
· simplified overcrowded sections,\
· improved architecture readability,\
· and aligned visuals across repositories.

Artifacts:\
· executive_project_presentations/\
· architecture_slide_templates/\
· slide_design_guidelines.md\
· visual_storytelling_notes.md

Reflection:\
· Which slides still feel overloaded?\
· Which charts communicate value clearly?\
· Where should visuals replace text?

Day 3 --- Architecture Communication & System Walkthroughs

Goal:\
Learn how to explain analytical systems and architectures like a strong intermediate/senior practitioner.

I focused on:\
· system explanation,\
· component relationships,\
· data flow communication,\
· scalability discussion,\
· and operational reasoning.

Study:\
· How senior engineers explain systems:\
· high-level overview first,\
· then drill into components,\
· then discuss bottlenecks/trade-offs.

· Common system communication patterns:\
· ingestion → transformation → modeling → deployment → monitoring.

· Communication differences:\
· technical stakeholder vs executive stakeholder.

Practice:\
For each architecture I practiced:\
· high-level explanation,\
· detailed component walkthrough,\
· scalability discussion,\
· failure-point discussion,\
· monitoring logic,\
· deployment reasoning,\
· and future system evolution.

Architectures included:\
· Freight database architecture\
· Hydraulic ML architecture\
· Medical Insight Explorer Agent\
· Market Mood Forecasting pipeline\
· About Me relational schema\
· Deployment workflows\
· ETL pipelines\
· Dashboard architectures

I trained:\
· whiteboard-style explanation,\
· explaining diagrams verbally,\
· simplifying pipelines,\
· and discussing technical trade-offs.

I also practiced:\
· "What would you improve next?"\
· "What are the bottlenecks?"\
· "How would this scale in production?"\
· "Why this architecture instead of another?"

Artifacts:\
· architecture_walkthrough_notes.md\
· system_explanation_templates.md\
· architecture_interview_questions.md

Reflection:\
· Which architectures are easiest to explain?\
· Which components still need simplification?\
· Which trade-offs require stronger reasoning?

Day 4 --- Stakeholder Communication & Business Translation

Goal:\
Learn how to communicate analytics to non-technical audiences professionally.

I focused on:\
· translating metrics into decisions,\
· explaining uncertainty,\
· simplifying ML language,\
· communicating risk,\
· and delivering recommendations clearly.

Study:\
· Stakeholder-oriented communication:\
· operations managers,\
· executives,\
· technical teams,\
· recruiters,\
· product managers.

· Communication principles:\
· decision-oriented language,\
· avoiding unnecessary jargon,\
· confidence without exaggeration,\
· transparent limitation discussion.

Practice:\
I practiced explaining:\
· SHAP explanations in plain language,\
· threshold optimization,\
· business impact of false positives/negatives,\
· why certain models were selected,\
· why deployment matters,\
· and how dashboards support operational decisions.

I rewrote:\
· technical explanations into executive language,\
· and executive explanations into technical language.

Examples included:\
· explaining Expected Value threshold optimization,\
· explaining feature engineering impact,\
· explaining cohort retention findings,\
· explaining operational logistics KPIs,\
· explaining model monitoring and drift.

I also practiced:\
· handling follow-up questions,\
· handling skeptical stakeholders,\
· defending analytical choices,\
· and communicating limitations honestly.

Artifacts:\
· stakeholder_explanations.md\
· business_translation_examples.md\
· executive_vs_technical_language.md

Reflection:\
· Which technical concepts are hardest to simplify?\
· Which explanations sound too academic?\
· Which explanations feel most operational?

Day 5 --- Full Portfolio Integration & Personal Analytical Identity

Goal:\
Transform separate projects into one integrated analytical ecosystem.

I focused on:\
· portfolio coherence,\
· analytical identity,\
· project interconnection,\
· and professional positioning.

Study:\
· Portfolio architecture:\
· how strong portfolios feel interconnected,\
· how themes reinforce each other,\
· how systems thinking is communicated visually.

· Narrative consistency:\
· industrial-digital transformation,\
· intelligent systems,\
· deployment,\
· operational analytics,\
· explainable AI,\
· decision-support systems.

Practice:\
I connected:\
· projects,\
· skills,\
· education,\
· work experience,\
· architecture,\
· and business thinking

into:

one coherent analytical ecosystem

I refined:\
· README structures,\
· architecture alignment,\
· YAML linking logic,\
· project summaries,\
· and cross-project references.

I also:\
· refined the About Me schema,\
· integrated manifesto alignment,\
· connected projects via:\
· skills,\
· workflows,\
· architectures,\
· and analytical philosophy.

I practiced answering:\
· "Who are you as an analyst?"\
· "What type of systems do you like building?"\
· "How are your projects connected?"\
· "What differentiates your portfolio?"

Artifacts:\
· portfolio_ecosystem_map.md\
· analytical_identity_notes.md\
· about_me_alignment_notes.md\
· relational_project_connections.yaml

Reflection:\
· Does the portfolio feel coherent?\
· Which projects connect strongest?\
· Does the portfolio communicate systems thinking clearly?

Day 6 --- Full Mock Presentation & Interview Simulation

Goal:\
Operate in full interview and presentation mode under realistic conditions.

Practice Block 1 --- Project Presentations\
I simulated:\
· recruiter conversations,\
· technical walkthroughs,\
· manager-level explanations,\
· and executive-style summaries.

For each project I practiced:\
· 60-second explanation,\
· 2-minute walkthrough,\
· 5-minute technical deep dive.

I trained:\
· pacing,\
· confidence,\
· eye-flow using architecture diagrams,\
· concise explanations,\
· and verbal transitions between sections.

Practice Block 2 --- Technical Defense\
I practiced answering:\
· architecture questions,\
· modeling trade-offs,\
· deployment decisions,\
· monitoring logic,\
· feature engineering rationale,\
· SHAP interpretation questions,\
· dashboard design questions,\
· and business reasoning questions.

Practice Block 3 --- Whiteboard/System Walkthrough\
I simulated:\
· drawing systems from memory,\
· explaining pipelines aloud,\
· discussing scalability and bottlenecks,\
· and redesigning systems under hypothetical constraints.

Practice Block 4 --- Behavioral & Communication Questions\
I practiced:\
· STAR responses,\
· analytical conflict resolution stories,\
· handling messy data,\
· dealing with uncertainty,\
· and communicating difficult findings.

Final Artifacts:\
· interview_presentation_master.md\
· portfolio_presentation_checklist.md\
· communication_reflection.md

Reflection:\
· Which explanations still feel weak?\
· Which answers need more numbers/examples?\
· Which projects feel strongest in presentation mode?

Overall Outcome of Week 9 --- Executive Communication & Analytical Storytelling

After Week 9 I:\
· Present projects like a professional applied data scientist instead of simply showing notebooks or dashboards.\
· Explain systems clearly to both technical and non-technical audiences.\
· Structure analytical narratives around business value, architecture, decisions, and operational impact.\
· Communicate ML systems, ETL pipelines, dashboards, databases, and AI agents professionally.\
· Defend modeling decisions, deployment choices, thresholds, and trade-offs confidently.\
· Translate complex technical concepts into business-oriented language.\
· Maintain consistent presentation standards across repositories, architectures, and portfolio assets.\
· Explain systems visually and verbally in an organized and interview-ready way.\
· Connect all portfolio projects into one coherent analytical ecosystem through the About Me project.\
· Operate confidently in:\
· technical interviews,\
· architecture walkthroughs,\
· recruiter presentations,\
· and stakeholder discussions.

Key artifacts produced:\
· project_pitch_library.md\
· executive_storytelling_framework.md\
· architecture_walkthrough_notes.md\
· stakeholder_explanations.md\
· portfolio_ecosystem_map.md\
· interview_presentation_master.md\
· portfolio_presentation_checklist.md

Week 9 completes the transition from:

technical portfolio builder

to:

applied data scientist capable of building, explaining, presenting, defending, and integrating analytical systems professionally.

------------------------------------------------------------------------

# ⭐ Integrated Summary --- How the 10-Week Bootcamp Powers All 8 Portfolio Projects {#integrated-summary-how-the-10-week-bootcamp-powers-all-8-portfolio-projects}

*A unified blueprint of my transition into a full-stack Applied Data Scientist*

Over eight intensive, structured weeks, the training program developed a professional arc that matches the real trajectory of a modern applied data scientist: **from raw data → to clean datasets → to analytical insights → to ML modeling → to explainability → to business thinking → to design of full ML systems**.\
Every week formed competencies that directly strengthen specific projects in your portfolio, creating a **tightly interconnected professional ecosystem**.

Below is the **precise mapping** showing how each week contributes to each project --- from foundational programming to advanced machine learning, business analytics, and system design.

------------------------------------------------------------------------

**🔵 Week 0 --- Python Reset**

**Role in projects:** foundational glue across all 8

This week formed the base layer for every project:

- writing clean, modular Python scripts

- using functions, loops, comprehensions

- structuring Jupyter notebooks

- mastering pathlib, os, and file workflows

- building reproducible ETL utilities

**Supports:**\
All projects that use Python (1, 2, 3, 4, 6, 7)

Week 0 is the "compiler" of my entire portfolio --- it ensures consistency, readability, and stability.

------------------------------------------------------------------------

**🔵 Week 1 --- Pandas Mastery**

**Role in projects:** the dominant week shaping all data ingestion, cleaning, transformation, and exploratory workflows.

- advanced Pandas indexing

- merging relational datasets

- reshaping (melt, pivot, wide ↔ long)

- type conversions

- datetime operations

- groupby aggregations

- missing-value logic

- vectorized operations for large data

**Direct impact:**

- **Project 1:** Core engine for healthcare data cleaning

- **Project 2:** Sales patterns & exploratory distributions

- **Project 3:** Financial time-series joins, rolling windows, correlations

- **Project 4:** Sensor cleaning & preprocessing

- **Project 7:** The intelligence layer of the Medical Insight Agent (Pandas answering questions)

Week 1 makes my entire portfolio **technically robust**.

------------------------------------------------------------------------

**🔵 Week 2 --- SQL Senior Week**

**Role:** Enables relational thinking and high-performance querying.

- JOIN logic for multi-table datasets

- window functions (lead/lag, rolling metrics)

- CTEs for multi-step computation

- performance optimization

- cohort logic

- KPI computations

**Direct impact:**

- **Project 6:** Relational database creation (core week)

- **Project 7:** Query-like operations for agent reasoning

- **Project 5:** Supporting Tableau extracts

- **Project 3:** SQL-style thinking for financial rolling windows

SQL week frames you as a **true data engineer + analyst hybrid**.

------------------------------------------------------------------------

**🔵 Week 3 --- Statistics & ML Core**

**Role:** the mathematical backbone of your analytical and ML projects.

You mastered:

- distributions (normal, lognormal, Poisson)

- descriptive & inferential statistics

- A/B testing logic

- bootstrapping

- core ML metrics (ROC-AUC, PR-AUC, F1, threshold analysis)

- baseline ML models (Logistic Regression, Decision Trees)

**Direct impact:**

- **Project 2:** Statistical EDA interpretation

- **Project 3:** Market sentiment correlations, statistical validation, bootstrap confidence

- **Project 4:** Baseline ML modeling, model metrics, threshold tuning

- **Project 7:** Statistical reasoning inside the Healthcare AI Agent

This week moves me from "coding" to **thinking analytically**.

**🔵 Week 4 --- Feature Engineering + Explainable AI (XAI)**

**Role:** the transformation week --- turning raw features into powerful signals and translating model reasoning to humans.

You learned:

- categorical encoding (one-hot, target)

- numerical transformations (scaling, binning)

- interaction features, polynomial features

- time-series feature engineering (lags, rolling windows, expanding)

- tree-based importance

- SHAP global + local interpretability

- SHAP interaction values, beeswarm, dependence plots

**Direct impact:**

- **Project 4:** The *heart* of the hydraulic ML project → lags, rolling windows, XGBoost, SHAP

- **Project 3 (partially):** lag features + rolling windows for financial data

- **Project 7:** SHAP reasoning if added to the agent

This week transforms simple ML into **advanced, industry-grade modeling**.

------------------------------------------------------------------------

**🔵 Week 5 --- Deployment + CI/CD**

**Role:** operationalization --- turning models into usable services.

Skills acquired:

- Git/GitHub professional workflow

- PR discipline

- Streamlit UI development

- Gradio mini-app deployment

- Docker (containers for ML apps)

- GitHub Actions (CI/CD pipelines)

- Requirements management, versioning

- Model artifacts for production

**Direct impact:**

- **Project 4:** Deploying the hydraulic ML app

- **Project 7:** Deploying the Medical Insight Explorer Agent

- **Project 8 (About Me):** GitHub workflow for documentation structure

This week positions me not just as a data scientist, but a **production-capable ML engineer**.

------------------------------------------------------------------------

**🔵 Week 6 --- Excel, Tableau & Business Analytics**

**Role:** BI + KPI + business logic; bridging tech and business.

Skills mastered:

- Excel formulas (XLOOKUP, SUMIFS, FILTER, arrays)

- PowerQuery ETL

- Pivot tables, cohort tables, dashboarding

- Tableau fundamentals & advanced (LOD, actions, parameters)

- Business analytics: LTV, CAC, churn, retention, unit economics

**Direct impact:**

- **Project 5:** Telecom Churn Tableau BI Dashboard (core week)

- **Project 2:** Retail EDA (Tableau/Excel-based insights)

- **Project 6:** Logistics analytics (unit economics, route KPIs)

- **Project 8:** Information architecture (BI-style structuring)

This week gives me **business fluency**, which hiring managers value more than fancy ML.

------------------------------------------------------------------------

**🔵 Week 7 --- Decision Theory + Business Thinking**

**Role:** I stopped being "just an analyst" and became a **decision-maker**.

Learned:

- Expected value

- Cost-sensitive ML decisions

- Bayesian reasoning

- Utility theory

- Unit economics

- Product KPIs

- Senior-level case solving

- Structured decision making under uncertainty

**Direct impact:**

- **Project 3:** Market sentiment → Bayesian updates, EV-based reasoning

- **Project 5:** Churn dashboard → business decisions (LTV/CAC)

- **Project 6:** Logistics → economic optimization

- **Project 8:** About Me → senior-level narrative & analytical framing

This week shapes my **executive-level decision mindset**.

------------------------------------------------------------------------

**🔵 Week 8 --- System Design + Interview Mode**

**Role:** the capstone --- architecture, pipelines, data systems, ML systems, storytelling.

Learned:

- ML system architecture (offline/online features)

- Data pipelines & orchestration (Airflow logic)

- Monitoring (data drift, model drift, PSI)

- MLOps

- API serving

- System design frameworks

- ML interview mastery

- SQL interview mastery

- STAR storytelling

- Project pitch frameworks (60 sec / 2 min / 5 min)

**Direct impact:**

- **Project 4:** Production ML architecture + monitoring

- **Project 7:** AI Agent architecture (LLM + data + UI)

- **Project 6:** ETL pipelines + data architecture

- **Project 8:** Final ERD relational schema for portfolio

Week 8 establishes my identity as a **full-stack applied data scientist** who understands not just the model, but the **system**.

------------------------------------------------------------------------

**⭐ FINAL INTEGRATED VIEW**

Below is the final mapping showing logical coverage:

| **Project**                             | **Core Skills (Weeks)**  |
|-----------------------------------------|--------------------------|
| **1. Healthcare Data Cleaning**         | 0, 1, *6-light*          |
| **2. Retail EDA**                       | 0, 1, 3, 6               |
| **3. Statistical Market Sentiment**     | 0, 1, 3, *4 TS FE*, 7, 8 |
| **4. Hydraulic Predictive Modeling**    | 0, 1, 3, 4, 5, 8         |
| **5. Telecom Tableau Dashboard**        | 0, 1, 6, 7               |
| **6. Freight MySQL Database**           | 0, 1, 2, 6, 8            |
| **7. Medical Insight Explorer Agent**   | 6, 7, 8                  |
| **8. About Me (Meta Portfolio Schema)** | 0, 1, 3, 5, 8            |

This matrix is **100% accurate** and provides a **clean, defensible, senior-level mapping**.

------------------------------------------------------------------------

**⭐ Final Summary**

Across 8 weeks and 8 projects, my training and portfolio demonstrate the full stack of an applied data scientist: Python and Pandas mastery (Weeks 0--1) form the backbone of all data ingestion and cleaning projects; SQL and database design (Week 2) support my logistics and agent projects; statistical rigor and ML fundamentals (Week 3) connect directly to retail, financial, and healthcare analyses; advanced feature engineering and XAI (Week 4) power my predictive maintenance project; deployment and MLOps (Week 5 & 8) turn models into real production systems; BI, Tableau, and business analytics (Week 6) enable telecom churn insights; and decision theory and product thinking (Week 7) transform analytical outputs into actionable business recommendations. Together, the 8-week bootcamp and 8 interlinked projects form a coherent, industry-ready portfolio that reflects both technical depth and strategic business understanding.
