# 04 Tree Models → KNIME: instructions for an AI

You are rebuilding the notebook `04_Tree_Models.ipynb` as a KNIME workflow. The notebook is the source of truth: same data, same features, same questions, same tables and charts. Read it in full before starting.

## Deliverables

1. `KnimeWorkflow/04_Tree_Models_flow.knwf`: one metanode per notebook section, named as in the table below.
2. `KnimeWorkflow/guida_04_tree_models.md`: a short guide **in Italian** for the team, with the same structure as `KnimeWorkflow/guida_03_bivariate.md` (Struttura, Come usarlo, Risultati attesi, Se un nodo è giallo o rosso, Collegamento con gli altri workflow).

Do not modify the notebooks, the CSV files or the other workflows.

## Context to read first

| File | Why |
|---|---|
| `04_Tree_Models.ipynb` | The source of truth, including the printed outputs you must reproduce |
| `KnimeWorkflow/guida_03_bivariate.md` | Format of the Italian guide, and how the team loads the CSV |
| `KnimeWorkflow/0[1-3]_*.knwf` (zip files) | Working `settings.xml` for CSV Reader, Math Formula, Rule Engine, Number to String, GroupBy, Sorter, Column Filter, Column Renamer, Joiner, Moving Aggregation, Crosstab, Bar Chart, Line Plot, Table View |
| `Context/Lessons/Lesson_12_model_evaluation_2026.pdf` | Course recipe for ROC Curve, Lift Chart, chained predictors |
| `Context/Lessons/Lesson_13_trees_rf_gb_2026_2.pdf` | Course recipe for Decision Tree, Tree Ensemble, Gradient Boosted Trees, partial dependence with Cross Joiner |
| `Context/Lessons/Lesson_14_use_bank_churn_2026.pdf` | Seeds, stratified split, loops over parameters |

The team uses KNIME Analytics Platform 5.12 (workflow format 5.1.0, as in the existing `.knwf` files).

## Ground rules

1. **Native KNIME nodes only.** No Python or R Script nodes. Prefer the nodes taught in Lessons 12–14.
2. **The target is `Default_cat`, a String copy of `Default` ("1"/"0").** KNIME learners and stratified sampling need a nominal target. The numeric `Default` must **never** be in a learner's feature list. If it is, ROC AUC goes above 0.95 (target leakage).
3. Learners see the **training** set only. Settings are chosen on **validation**. Each model is scored once on **test** (section 10 and the Q4/Q6 models).
4. Seed **42** wherever a node has one.
5. Exact equality with the notebook is impossible: the KNIME split assigns different rows, and the KNIME algorithms differ from scikit-learn. Section "Expected results" gives tolerances. The qualitative conclusions must hold.

## Section map

| Metanode | Notebook section | Main nodes |
|---|---|---|
| `0_Preparation` | cell 1 | CSV Reader, Math Formula, Rule Engine, Column Filter |
| `1_Rate_tables` | 1 | Pivot, GroupBy |
| `2_Split` | 2 | Table Partitioner ×2 |
| `Evaluate` (component, reused) | 3 | Rule Engine, Sorter, Moving Aggregation, Math Formula, GroupBy |
| `4_Logistic` | 4 | Logistic Regression Learner/Predictor |
| `5_Tree_depth3` | 5 | Tree Ensemble Learner (1 tree), Tree Ensemble Predictor, GroupBy |
| `6_Tree_depth_curve` | 6 | Table Creator, Table Row To Variable Loop Start, Loop End, Line Plot |
| `7_Random_forest` | 7 | Tree Ensemble Learner/Predictor |
| `8_Gradient_boosting` | 8 | Gradient Boosted Trees Learner/Predictor |
| `9_Boosting_depth_sweep` | 9 | loop over Gradient Boosted Trees settings, Line Plot |
| `10_Test_comparison` | 10 | chained predictors, ROC Curve, Bar Chart |
| `11_Permutation_importance` | 11 | Row Sampler, loop, Target Shuffling, Bar Chart |
| `12_What_if` (Q1–Q6) | 12 | Cross Joiner, Predictor, GroupBy, Pivot, Line Plot, Bar Chart |

## 0_Preparation

- **CSV Reader:** same settings as in `03_Bivariate_Analysis_flow` (path `knime://knime.workflow/../SBA_clean_knime.csv`, `LocationID` read as String, row limit off). Expect 478,956 rows × 17 columns.
- **Math Formula:** `LogAmount = ln($GrossApproval$) / ln(10)`, appended as a new column (expression already used in workflow 03).
- **Rule Engine:** `Default_cat`, appended as a new column: `$Default$ = 1 => "1"` / `TRUE => "0"`.
- **Math Formula:** `DefaultPct = 100 * $Default$`. This is used only by the rate tables, so pivots give percentages directly.
- **Rule Engine:** `AmountBand`. The bins are closed on the right, as in `pd.cut`:
  `$GrossApproval$ <= 50000 => "<50k"`, `$GrossApproval$ <= 150000 => "50-150k"`, `$GrossApproval$ <= 500000 => "150-500k"`, `TRUE => "500k+"`.
- **Rule Engine:** `RateBand`. These bins are closed on the left (`right=False`):
  `$InitialInterestRate$ < 5 => "<5%"`, `< 6 => "5-6%"`, `< 7 => "6-7%"`, `< 8 => "7-8%"`, `TRUE => "8%+"`.
- This full table feeds `1_Rate_tables` and the "observed" tables of Q3 and Q5.
- **Column Filter (model table):** keep exactly these 13 features plus `Default_cat`:
  - numeric: `LogAmount`, `InitialInterestRate`, `ApprovalFY`
  - integer 0/1, kept numeric: `IsFranchise`, `IsRevolver`, `HasCollateral`
  - String: `ChannelGroup`, `LenderType`, `FixedorVariableInterestInd`, `Sector`, `BusinessType`, `BusinessAgeNew`, `BorrState`

  Excluded columns: `Default`, `DefaultPct`, `LocationID` (left for later, see notebook section 2), `GuaranteedPct` (η = 0.96 with the channel), `GrossApproval` (replaced by `LogAmount`), `ApprovalFQ` (not used in the notebook), `AmountBand` and `RateBand`.

Do not one-hot encode. KNIME learners handle String columns directly: the logistic learner creates dummies itself, and the tree learners use binary nominal splits. This is the standard KNIME practice and differs from the notebook only in implementation.

## 1_Rate_tables

From the full table:

- One **Pivot** node per pair, with group = row variable, pivot = column variable, aggregations Mean(`DefaultPct`) and Count(`DefaultPct`). The pairs are:
  - `BusinessAgeNew` × `IsFranchise` (Q1)
  - `AmountBand` × `HasCollateral` (Q2)
  - `ChannelGroup` × `AmountBand` (Q3)
  - `LenderType` × `ChannelGroup` (Q5)
  - `ApprovalFY` × `RateBand` (Q6)
- **GroupBy** on `ApprovalFY`: Median(`InitialInterestRate`).
- **GroupBy** with no group column: Mean(`DefaultPct`), the overall rate (5.76%).

## 2_Split

- **Table Partitioner** (called *Partitioning* in older versions): relative 60%, **stratified** on `Default_cat`, seed 42. Top output = **train**, bottom = rest.
- **Table Partitioner** on the rest: relative 50%, stratified on `Default_cat`, seed 42. Top output = **validation**, bottom = **test**.
- Check: 287,373 / 95,791 / 95,792 rows (±2), default rate 5.76% in each.

## Evaluate (component, section 3)

Input: a table with `Default_cat` and the model's probability of default renamed to **`P1`**. Before each Evaluate, add a Column Renamer from `P (Default_cat=1)` (plus any suffix) to `P1`. Output: one row with `ROC_AUC`, `PR_AUC`, `capture_top10_%`.

1. Rule Engine: `y` = `$Default_cat$ = "1" => 1` / `TRUE => 0` (Integer).
2. Sorter: `P1` descending.
3. Moving Aggregation: **cumulative computation**, Sum(`y`) → rename to `cumTP`. Workflow 02 already contains a Moving Aggregation node.
4. Math Formula ×3 (all appended):
   - `ap = if($y$ == 1, $cumTP$ / ($$ROWINDEX$$ + 1), 0)`
   - `aucTerm = if($y$ == 0, $cumTP$, 0)`
   - `top = if($$ROWINDEX$$ < floor($$ROWCOUNT$$ / 10), $y$, 0)`
5. GroupBy with **no group column**: Sum(`y`), Count(`y`), Sum(`ap`), Sum(`aucTerm`), Sum(`top`).
6. Math Formula ×3:
   - `ROC_AUC = Sum(aucTerm) / (Sum(y) * (Count(y) - Sum(y)))`
   - `PR_AUC = Sum(ap) / Sum(y)`
   - `capture_top10_% = 100 * Sum(top) / Sum(y)`

   Use the column names that GroupBy actually produces.
7. Column Filter: keep the three metrics.

These formulas were checked in Python against `roc_auc_score`, `average_precision_score` and the notebook's capture function: identical results when scores have no ties. Only the depth-3 tree has ties (about 8 distinct scores), so its metrics depend slightly on row order. This is acceptable.

After each Evaluate, add a **Constant Value Column** `model` (e.g. "Logistic regression"), then **Concatenate** the rows into the results table of the section.

## 4_Logistic

- **Logistic Regression Learner** on train: target `Default_cat`, reference category `"0"`, all 13 features, solver **Iteratively reweighted least squares** (Newton–Raphson, as in the course's logistic regression slides).
- No normalization. The notebook standardizes only for scikit-learn's solver and its default L2 penalty. An unregularized logistic regression gives the same predictions on scaled or unscaled inputs, and with 287k rows the penalty has no visible effect. This also lets the predictors be chained in section 10.
- **Logistic Regression Predictor** on validation, with predicted probabilities appended. Then P1 → Evaluate → model "Logistic regression".

## 5_Tree_depth3

The KNIME **Decision Tree Learner has no maximum depth** (it is C4.5-like, with MDL pruning). The **Tree Ensemble Learner** configured with a single tree, no sampling and a depth limit is exactly one CART tree:

| Tree Ensemble Learner setting | Value |
|---|---|
| Target | `Default_cat`, features = the 13 |
| Split criterion | Gini index |
| Limit number of levels (tree depth) | 3 |
| Minimum child node size | 1000 (= `min_samples_leaf`) |
| Binary splits for nominal columns | on |
| Number of models | 1 |
| Data sampling (rows) | off: all rows, no bootstrap |
| Attribute sampling (columns) | all columns |
| Static random seed | 42 |
| Save target distribution in tree nodes | on (needed for the tree view) |

- **Tree Ensemble Predictor** on validation, with class probabilities appended and **soft voting ON**. With one tree and hard voting, every probability is 0 or 1. Then P1 → Evaluate → model "Tree depth 3".
- **Leaf table:** run a second Tree Ensemble Predictor on **train**, then GroupBy `P1` with Count. Every leaf has its own probability, equal to its training default rate. Add Math Formula `100 * $P1$` and sort descending. You get 8 rows: loans and default rate per leaf.
- Write the rule of each leaf in plain words in the Italian guide, reading it from the learner's tree view.
- KNIME's binary nominal splits can group several categories (e.g. {Mission, Small-loan}), while the notebook's one-hot tree splits one category against the rest. The tree may therefore look somewhat different. Expected: first split on the interest rate (about 6% or 7%), then channel and loan size.

## 6_Tree_depth_curve

- **Table Creator**: one Integer column `depth` with values 2, 3, 4, 5, 6, 8, 10, 12, 15, 20.
- **Table Row To Variable Loop Start**, then a Tree Ensemble Learner set up as in section 5 **but without a minimum child node size** (the notebook uses scikit-learn's default of 1). The tree depth comes from the flow variable `depth`. Look up the setting's name in the node's Flow Variables tab, and also enable the "limit levels" checkbox if it is a separate setting.
- Inside the loop:
  - two Tree Ensemble Predictors (soft voting), one on train and one on validation;
  - P1 → Evaluate ×2;
  - keep `ROC_AUC` from each and rename them `train` and `validation`;
  - Column Appender;
  - Variable to Table Column (`depth`);
  - **Loop End**.
- **Line Plot**: x = `depth`, y = `train` and `validation`.
- **Best depth:** Sorter on `validation` descending → Row Filter, first row → Table Row To Variable → a final Tree Ensemble Learner with that depth → Predictor on validation → Evaluate → model "Tree depth <d>". The notebook picks depth 8. Anything from 6 to 10 is fine, because the curve is flat there.

## 7_Random_forest

**Tree Ensemble Learner**, following the Lesson 13 recipe:

| Setting | Value |
|---|---|
| Number of models | 200 |
| Split criterion | Gini index |
| Tree depth | no limit |
| Minimum child node size | 50 |
| Binary splits for nominal columns | on |
| Data sampling | bootstrap: fraction 1.0, with replacement |
| Attribute sampling | square root, a different set for each tree node |
| Seed | 42 |

- **Tree Ensemble Predictor** on validation: probabilities appended, **soft voting ON**. scikit-learn averages the leaf probabilities. With hard voting almost every tree votes "0", so P1 is nearly always 0 and the AUC collapses.
- If KNIME runs out of memory, raise `-Xmx` in `knime.ini` (8 GB is enough) or use 100 models (as in Lesson 13). The AUC changes by less than 0.003.

## 8_Gradient_boosting

**Gradient Boosted Trees Learner.** KNIME has no early stopping, so the tree count is taken from the notebook:

| Setting | Value | Notebook equivalent |
|---|---|---|
| Limit number of levels | 5 | `max_leaf_nodes=31` (a depth-5 tree has at most 32 leaves) |
| Number of models | 300 | early stopping stopped at 314 trees |
| Learning rate | 0.05 | 0.05 |
| Data sampling | off | |
| Attribute sampling | all columns | |
| Minimum child node size (if offered) | 100 | `min_samples_leaf=100` |
| Seed | 42 | |

- **Gradient Boosted Trees Predictor** on validation, with class probabilities appended. Then P1 → Evaluate → model "Gradient boosting". This trained model is reused in sections 10, 11 and 12.

## 9_Boosting_depth_sweep

- **Table Creator** with columns `depth`, `models`, `learning_rate`. The rows copy the notebook's early-stopping tree counts:

| depth | models | learning_rate |
|---|---|---|
| 1 | 1200 | 0.2 |
| 2 | 1600 | 0.05 |
| 3 | 800 | 0.05 |
| 4 | 450 | 0.05 |
| 6 | 270 | 0.05 |

- **Table Row To Variable Loop Start** → Gradient Boosted Trees Learner, with the three settings controlled by flow variables → Predictor on validation → Evaluate → Loop End.
- Concatenate this table with the Logistic row (section 4) and the section 8 row (label it "depth 5, 300 trees").
- **Line Plot** of ROC AUC by step. Add the logistic regression value as a constant column so that it shows as a flat reference line.

## 10_Test_comparison

- Chain the predictors on the **test** table, as in the Lesson 12 tip, so that one table holds all five probabilities. The order is Logistic → Tree depth 3 → best tree → random forest → gradient boosting. Give each predictor its own prediction-column name and probability suffix (" LR", " T3", " Tbest", " RF", " GB"); otherwise names clash.
- **ROC Curve** node: class column `Default_cat`, positive class `"1"`, the five probability columns. It shows the five curves and outputs their AUCs, which must match the Evaluate AUCs within ±0.001.
- For each model: Column Filter (`Default_cat` + its probability column) → Column Renamer → P1 → Evaluate → Constant Value Column `model` → Concatenate.
- Then a **Bar Chart** of `ROC_AUC` by model and a **Table View**.

## 11_Permutation_importance

- **Row Sampler** on test: absolute 50,000 rows, random, seed 42. This sample is also the `base` table of section 12.
- **Baseline:** GB Predictor on the sample → Evaluate → Table Row To Variable (`base_auc`).
- **Table Creator** with the 13 feature names (column `feature`), **Cross Joiner** with a Table Creator `rep` = 1..5. That gives 65 rows → **Table Row To Variable Loop Start**.
- Inside the loop:
  - **Target Shuffling** on the sample, with the column set by the flow variable `feature` and the seed by `rep`;
  - GB Predictor → P1 → Evaluate;
  - Math Formula `drop = $${Dbase_auc}$$ - $ROC_AUC$`;
  - Variable to Table Column (`feature`, `rep`);
  - Loop End.
- After the loop: GroupBy `feature`, Mean(`drop`) → Sorter descending → horizontal Bar Chart.
- If Target Shuffling is not available, shuffle one column by hand:
  - Column Filter: the feature only → **Shuffle** (seed) → Column Appender (by position, keeping the row IDs of the first table);
  - in parallel, the sample without that feature.

## 12_What_if (partial dependence, Q1–Q6)

This is the course recipe from Lesson 13 ("Cross Joiner"). For each question:

1. Start from `base`, the 50k test sample of section 11.
2. A **Table Creator** builds the grid: the column(s) to set, with **the same name and type as in training**. Category strings must match exactly, e.g. `New (<2y)`, `Existing (2y+)`.
3. **Column Filter**: remove those column(s) from `base`.
4. **Cross Joiner**: `base` × grid.
5. Gradient Boosted Trees Predictor (the section 8 model) → GroupBy on the grid column(s), Mean(P1) → Math Formula × 100.
6. Pivot or plot as below.

| Q | Grid | Output |
|---|---|---|
| Q1 | `BusinessAgeNew` ∈ {Startup, New (<2y), Existing (2y+)} × `IsFranchise` ∈ {0, 1} | 3×2 table, plus Math Formula Franchise − Not franchise. Show next to the Q1 rate table from section 1 |
| Q2 | `Amount` ∈ {10k, 25k, 50k, 100k, 250k, 500k, 1M, 2M} × `HasCollateral` ∈ {0, 1}; Math Formula `LogAmount = ln($Amount$)/ln(10)` | Line Plot (x = `LogAmount`, one line per collateral value), plus the difference |
| Q3 | `ChannelGroup` ∈ the 6 channels | Joiner with the observed rate (full table: GroupBy `ChannelGroup`, Mean(`DefaultPct`)), then Bar Chart with both values |
| Q4 | no grid: a second GBT Learner (section 8 settings) **without** `InitialInterestRate` → test → Evaluate | 2-row table next to the GB test row |
| Q5 | `LenderType` ∈ {Bank, Credit union, Non-bank} | Joiner with observed count and rate (full table), plus **Crosstab** `LenderType` × `ChannelGroup` with row percentages |
| Q6a | `InitialInterestRate` ∈ {4, 5, …, 10} × `ApprovalFY` ∈ {2010, 2013, 2016, 2019} | Pivot (rows rate, columns year), Line Plot with one line per year, plus a row "increase 4% → 10%" |
| Q6b | no grid. GroupBy `ApprovalFY`, Median(`InitialInterestRate`) on **train only** → Joiner (left outer, on `ApprovalFY`) onto train and test → Math Formula `RateSpread = $InitialInterestRate$ - median` → drop `InitialInterestRate` and the median column → GBT Learner (section 8 settings) → test → Evaluate | Row "Spread instead of rate" added to the Q4 table |

## Expected results (from the notebook)

Tolerance: ±0.01 for ROC AUC and PR AUC, ±2 percentage points for capture@10%, ±1 percentage point for what-if values. The depth-3 tree may differ more, and its structure may change.

**Validation set**

| Model | ROC AUC | PR AUC | Capture@10% |
|---|---|---|---|
| Logistic regression | 0.680 | 0.115 | 24.9 |
| Tree depth 3 | 0.645 | 0.090 | 18.9 |
| Tree depth 8 | 0.684 | 0.118 | 25.6 |
| Random forest | 0.713 | 0.143 | 29.3 |
| Gradient boosting | 0.713 | 0.143 | 28.9 |

**Depth curve (train / validation AUC)**

| Depth | 2 | 3 | 4 | 5 | 6 | 8 | 10 | 12 | 15 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|
| Train | 0.628 | 0.647 | 0.658 | 0.673 | 0.682 | 0.699 | 0.716 | 0.738 | 0.785 | 0.876 |
| Validation | 0.631 | 0.645 | 0.655 | 0.671 | 0.680 | 0.684 | 0.683 | 0.680 | 0.659 | 0.611 |

**Boosting sweep (validation AUC)**

| Step | Logistic | Depth 1 | Depth 2 | Depth 3 | Depth 4 | Depth 6 |
|---|---|---|---|---|---|---|
| ROC AUC | 0.680 | 0.695 | 0.709 | 0.711 | 0.712 | 0.713 |

The pattern to reproduce: about half the gain comes from logistic → depth 1 and half from depth 1 → depth 2; the curve is flat after depth 2.

**Test set**

| Model | ROC AUC | PR AUC | Capture@10% |
|---|---|---|---|
| Logistic regression | 0.682 | 0.113 | 23.6 |
| Tree depth 3 | 0.649 | 0.091 | 18.8 |
| Tree depth 8 | 0.683 | 0.117 | 24.9 |
| Random forest | 0.715 | 0.137 | 28.8 |
| Gradient boosting | 0.717 | 0.138 | 28.1 |

**Permutation importance (drop in AUC)**

`InitialInterestRate` 0.091 > `LogAmount` 0.046 > `ChannelGroup` 0.030 ≈ `BorrState` 0.030 > `Sector` 0.025 > `ApprovalFY` 0.020. All other features are below 0.01. The top feature must be the rate; the order of the next five may change.

**What-if results**

| Q | Expected |
|---|---|
| Q1 | Franchise − not franchise: Startup +0.74, New +0.61, Existing +0.13 pp. All below 1 pp, while the raw gaps are much larger (startups 9.6% vs 6.0%) |
| Q2 | Collateral lowers risk at every size: about −1.2 to −1.5 pp from $25k to $250k, less than −0.8 pp at $10k and from $500k up |
| Q3 | observed → same loans: Specialty 3.5 → 5.9, Delegated 4.9 → 7.1, Standard 5.0 → 6.2, Express 5.9 → 4.7, Small-loan 7.2 → 7.7, Mission 13.0 → 8.0. Mission stays the highest; Express becomes the lowest |
| Q4 | test AUC 0.717 with the rate, 0.698 without |
| Q5 | observed → same loans: Credit union 4.5 → 5.5, Bank 5.6 → 5.8, Non-bank 10.0 → 5.5. Non-banks send 49.6% of their loans through Mission |
| Q6a | 2010: 3.7 at 4% → 9.6 at 10%; 2019: 2.0 → 8.5. The 2019 curve is shifted right (7% in 2019 ≈ 5.5–6% in 2013) |
| Q6b | spread model: test AUC 0.717, the same as with the rate |

**Sanity checks** (if one fails, fix it before going on):

- Any ROC AUC above 0.80 means the numeric `Default` leaked into the features.
- Random forest or the depth-3 tree near 0.5, or P1 values only 0/1, means soft voting is off.
- Partition sizes and default rates must be as in section 2.
- The ROC Curve node's AUC must equal the Evaluate AUC within ±0.001.
- Expected ranking: random forest ≈ gradient boosting > logistic ≈ best tree > depth-3 tree.

## If you write the `.knwf` file directly (outside KNIME)

- Copy the structure of the existing workflows (`created_by` 5.12.0, format version 5.1.0).
- For node types already present in workflows 01–03, copy their `settings.xml` and change only the values.
- **Do not guess `settings.xml` keys for node types the team has never used.** That covers:
  - learners and predictors;
  - Table Partitioner, Table Creator, the loop nodes;
  - Cross Joiner, Row Sampler, Target Shuffling, Pivot, ROC Curve, Constant Value Column, Variable to Table Column.

  A node with wrong keys either fails to load or silently falls back to its defaults, e.g. soft voting off, which gives plausible but wrong numbers. Choose one of two options instead:
  1. Ask the user to add one instance of each such node in KNIME, export it, and copy its `settings.xml`.
  2. Add the node unconfigured and write its exact settings in the node annotation and in the guide's "Se un nodo è giallo o rosso" table.
- If KNIME is installed where you run, execute the workflow in batch mode (`knime -nosplash -application org.knime.product.KNIME_BATCH_APPLICATION -workflowFile=<file> -reset`) and check the expected results before delivering.

The slowest parts are the random forest, the boosting sweep (the 1,600-tree run), and Q6a (1.4 million predictions). A full run should take minutes, not hours.
