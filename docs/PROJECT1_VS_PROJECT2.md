# Project 1 vs. Project 2: Overview and Comparison

## Side-by-Side Comparison

| Aspect | Project 1 (Stage 1: Data Engineering & Audit) | Project 2 (Stage 2: scikit-learn ML Pipeline) |
|---|---|---|
| **Main Goal** | Data Engineering, ETL, Validation, and Exploratory Data Analysis (EDA) | Supervised Machine Learning for Code Similarity Prediction |
| **Core Question** | Is our Python code dataset clean, safely parsed, deduplicated, and ready for modeling? | Given two Python solutions, can a trained ML model predict whether they solve the same problem? |
| **Unit of Data** | **Single solutions** (2,299 individual Python scripts stored in SQLite) | **Labeled pairs of solutions** (Code A + Code B, where `1` = same `problem_id` and `0` = different `problem_id`) |
| **Features Used** | Per-solution static metrics (`lines`, `token_count`, `node_count`, `code_hash`, `canonical_hash`) | Pairwise similarity features defined in `common.py` (`token_jaccard`, `shingle_jaccard`, `ast_cosine`, `line_ratio`, `token_ratio`, `node_ratio`) |
| **Tools Used** | `requests`, `pandas`, `pydantic`, `ast`, `tokenize`, `sqlite3`, `matplotlib`, `streamlit` | `scikit-learn` (`Pipeline`, `SimpleImputer`, `StandardScaler`, `GridSearchCV` / `RandomizedSearchCV`, classifiers) and `joblib` |
| **Main Output** | Verified SQLite database (`data/code_similarity.db`), quality counts (`reports/quality.json`), and audit report (`reports/eda.md`) | Saved end-to-end `.joblib` ML pipeline, cross-validation tables, and held-out test set evaluation metrics and plots |
| **Trains an ML Model?** | **No.** Performs zero model training; focuses strictly on data integrity and static analysis. | **Yes.** Fits preprocessing and classifiers inside a `Pipeline`, tunes hyperparameters via CV, and evaluates on unseen test data. |

---

## How Project 1 Feeds Into Project 2

* **Verified Pair Supply:** Project 1 confirmed that **485 out of 500 problems** in `data/code_similarity.db` contain at least two distinct, syntactically valid Python solutions, providing the ground-truth positive and negative pairs required for supervised learning.
* **Leakage-Free Splitting:** Project 1 enforces `problem_id` as the unit of splitting so that Project 2 can separate training problems from held-out test problems prior to constructing solution pairs, ensuring the model is evaluated on completely unseen programming tasks.
* **Reusable Static Feature Engine:** The `common.py` module already provides safe, non-executing AST and token analysis (`analyze()` and `pair_features()`), producing the six bounded numerical similarity channels ready for a `scikit-learn` preprocessing and classification `Pipeline`.
* **Validated Ground Truth:** By removing 39 structural AST duplicates and quarantining malformed entries in Stage 1, Project 2 avoids training or testing on duplicate code clones or syntax errors.

---

## Project Description for Professor (Copy-Paste Ready)

> We are building a `scikit-learn` machine learning pipeline that predicts whether two Python programs solve the same coding problem. First, we split the problems into separate training and test sets to avoid data leakage, form pairs of solutions, and measure six safe static similarity features (such as token overlap, syntax tree structure, and code length ratios) without running the code. We then place data preprocessing (handling missing values and feature scaling) together with our classifier inside a single `scikit-learn` `Pipeline`, tune its settings using cross-validation on the training data, and evaluate the final saved model once on the unseen held-out test set.
