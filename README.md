[**English**](README.md) | [Русский](README.ru.md)

# WANDS · Product Search Ranking

**Business goal.** Help shoppers find the right products faster by moving relevant items higher in search results. This project measures how much a learned reranker improves the top results over a lexical BM25 baseline.

## Results

| Method | Validation NDCG@10 | Test NDCG@10 | Test MAP@10 |
|---|---:|---:|---:|
| BM25 full | 0.77600 | 0.79947 | 0.89828 |
| Pointwise | 0.81209 | 0.79972 | 0.91799 |
| Pairwise | **0.82383** | 0.80333 | **0.93228** |
| LambdaMART | 0.82121 | **0.81352** | 0.90752 |

![Test NDCG@10 for the baselines and the three final models](assets/test-ndcg.png)

LambdaMART led on the primary metric, test NDCG@10, with a **+0.01405** difference over BM25 full. The paired 95% bootstrap interval across 72 test queries was **[−0.01278, +0.04109]**. This interval includes zero. Pairwise achieved the highest test MAP@10, which treats partial and exact matches as relevant. The full metric table, query slices and ranked examples are in [the comparison notebook](notebooks/09_model_comparison.ipynb).

## Data and methodology

- **Dataset.** Wayfair's WANDS product-search judgments. The local snapshot contains 233,448 judgments for 480 queries. After removing repeated judgments and quarantining conflicting labels, 231,859 query–product pairs remained. Labels are 0 for irrelevant, 1 for partial, and 2 for exact. [Original dataset](https://github.com/wayfair/WANDS) · [Dataset card](https://huggingface.co/datasets/shuttie/wands)
- **Split.** Train, validation and test contain 336, 72 and 72 queries, respectively. Vocabulary, IDF and imputation statistics were fitted on train. Feature selection and tuning used validation for evaluation. Test evaluation followed model selection and training.
- **Features.** The 60 candidates cover lexical overlap, BM25, TF-IDF, word order, text lengths, category and product metadata, and within-query scores. Starting from 29 `keep` features, 35 auxiliary LambdaMART fits tested additions and ablations. The three final models share [27 selected features](data/final_features.json).
- **Models.** CatBoost MultiClass for pointwise ranking, CatBoost PairLogit for pairwise ranking, and LightGBM LambdaMART. Each model was tuned over four configurations using validation NDCG@10.

![Validation NDCG@10 by feature count, with the selected 27-feature set highlighted](assets/feature-selection.png)

## What was done

1. **Prepared the ranking data.** Normalized query and product text, checked missing values, removed 1,559 duplicate judgments with matching labels, and quarantined 30 rows from 14 pairs with conflicting labels. Split by query so that each query appeared in a single partition.
2. **Built the baselines.** Compared random order, rating count, name TF-IDF, name BM25, and BM25 over combined product fields. The combined-field BM25 had the highest validation NDCG@10 among the baselines and became the reference for the final comparison.
3. **Tested the contribution of features.** Started from 29 `keep` features. Measured changes in NDCG@10 after shuffling features within queries, adding groups of `review` features, and retraining after feature removal. The final set gained `name_query_coverage` and `cat_overlap`. Four original features were removed after ablations that left validation NDCG@10 unchanged.
4. **Trained three models on the same 27 features.**
   - **Pointwise · CatBoost MultiClass.** Predicts the three relevance probabilities for each query–product pair. The ranking score is the expected NDCG gain, `P(partial) + 3 × P(exact)`. [Pointwise notebook](notebooks/06_pointwise.ipynb)
   - **Pairwise · CatBoost PairLogit.** Learns to score the more relevant product higher in a pair from the same query. CatBoost generates up to 3,000 pairs per query. [Pairwise notebook](notebooks/07_pairwise.ipynb)
   - **LambdaMART · LightGBM.** Also learns from within-query product comparisons. The weight of each comparison reflects how swapping the products would affect NDCG. [LambdaMART notebook](notebooks/08_lambdamart.ipynb)
5. **Compared the saved models on held-out queries.** Chose each model's hyperparameters by validation NDCG@10. On test, computed ranking metrics, estimated differences from BM25 with a paired bootstrap over queries, and inspected examples where models improved the ranking or fell behind the baseline. [Comparison notebook](notebooks/09_model_comparison.ipynb)

## Project structure

| Notebooks | Purpose |
|---|---|
| [01 · Preprocessing](notebooks/01_preprocessing.ipynb), [02 · Feature engineering](notebooks/02_feature_engineering.ipynb), [03 · Statistical screening](notebooks/03_feature_selection.ipynb) | Prepare the data, compute 60 features and assign initial `keep` / `review` statuses |
| [04 · Metrics and baselines](notebooks/04_baseline.ipynb), [05 · Feature selection](notebooks/05_feature_selection_models.ipynb) | Define the shared evaluation protocol and select the final features |
| [06 · Pointwise](notebooks/06_pointwise.ipynb), [07 · Pairwise](notebooks/07_pairwise.ipynb), [08 · LambdaMART](notebooks/08_lambdamart.ipynb) | Tune, train and save the three models |
| [09 · Model comparison](notebooks/09_model_comparison.ipynb) | Evaluate saved models on test and inspect ranking errors |

`data/` holds the source Parquet, cleaned pairs, feature table and feature lists. `models/` holds the three trained models. `assets/` holds the plots exported from the executed notebooks.

## Run locally

The notebooks are in `notebooks/` and were run with Python 3.13. Run these commands from the project root.

```bash
python -m pip install notebook ipykernel nbformat pandas numpy scipy scikit-learn pyarrow matplotlib catboost lightgbm
python -m notebook
```

- To reproduce the experiment from the raw dataset, run [notebooks 01–09](notebooks/) in order. Notebook 01 reads `data/wands.parquet`.
- To resume from the saved features, start at 04. With the saved models and executed notebooks available, open 09 directly to reproduce the test comparison.

## Scope

The experiment reranks judged candidates for unseen queries. Its offline metrics describe this candidate set. Effects on shoppers and business metrics would require online evaluation.

