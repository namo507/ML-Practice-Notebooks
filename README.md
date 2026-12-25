# Machine learning practice in Python

Two groups of customers can have nearly identical incomes and very different spending patterns. In the [clustering notebook](17July_KMeans.ipynb), two of the five cluster centers sit near annual incomes of $87,000, yet their spending scores are roughly **82** and **17**. The difference is easy to see once both variables are plotted.

This collection of 18 Jupyter notebooks follows questions like that from a raw table to a model and a way to check its predictions. It includes small datasets, illustrated explanations and a separate collection of data structures lectures.

## Why five clusters?

The [customer table](customers.csv) has 200 rows. The notebook keeps annual income in thousands of dollars and spending score on a 1–100 scale. Both features enter the distance calculation in their original units.

```mermaid
flowchart TD
    A["200 customers"] --> B["Plot income against spending score"]
    B --> C["Fit 1 to 19 clusters"]
    B --> D["Fit 2 to 14 clusters"]
    C --> E["Look for an elbow in within-cluster variation"]
    D --> F["Compare silhouette scores"]
    E --> G["Plot the three- and five-cluster solutions"]
    F --> G
    G --> H["Inspect centroid locations"]
```

Within-cluster variation tends to fall as more centers are added. The silhouette score complements that curve by asking how close each observation is to its own cluster compared with its nearest alternative.

| Number of clusters | 3 | 4 | 5 | 6 | 7 |
|---|---:|---:|---:|---:|---:|
| Saved silhouette score | 0.468 | 0.493 | **0.554** | 0.540 | 0.528 |

Five gives the highest saved score among the values tested. To check whether the result depends on the units, repeat the comparison after standardizing both columns. The notebook leaves initialization unseeded, so compare the positions of centers across runs. Cluster numbers can change even when the grouping is similar.

## Choose a notebook

| Question | Notebook and data |
|---|---|
| How do arrays become a table and a chart? | [NumPy](20July_Numpy.ipynb) · [First DataFrame](3Jul_Pandas_intro_.ipynb) · [Pandas](20July_Pandas.ipynb) · [Matplotlib and statistics](22July_Matplotlib%20and%20Stats.ipynb) |
| How big is a prediction error in the original units? | [Regression basics](4Jul_Regression.ipynb) with [six houses](house_price2.csv), then [house prices](10Jul_House_Price_Prediction.ipynb) with [545 records](Housing.csv) and [petrol consumption](11July_Petrol_Consumption_Prediction.ipynb) with [48 records](petrol_consumption.csv) |
| What does a classification error cost? | [Confusion matrices](4Jul_Confusion_matrix%20and%20Classification%20Metrics.ipynb) · [Logistic regression](6July_LogReg.ipynb) using the [insurance workbook](insurance_data.xlsx) |
| How do classifiers behave on different targets? | [Diabetes](10July_Diabetic_patients_classification.ipynb) · [Wine quality](11Jul_WineQuailty_Classification.ipynb) · [Titanic survival](15July_Titanic_Survivor_Prediction.ipynb) |
| What does each algorithm learn? | Illustrated notes on [nearest neighbors](6July_KNN%20-Ex1.ipynb), [trees](8July_Decision_Trees.ipynb), [random forests](8July_Random%20Forest.ipynb) and [support vectors](10July_SVM.ipynb) |
| What changes before fitting? | [Feature engineering](24July_Feature_Engineering_Techniques.ipynb) explores encoding, scaling, dates and cross-validation splits. |

## Run a notebook

Keep the notebooks, tables and PNG diagrams together. In a Python environment at the repository root, run the following.

```sh
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn openpyxl
python -m jupyterlab 17July_KMeans.ipynb
```

The notebooks preserve intermediate classroom examples. In the Pandas lesson, a set raises a `TypeError` because it is unordered. In the feature engineering lesson, continue to the `pd.to_datetime` conversion before using `.dt.year`. For week numbers in recent pandas versions, use `.dt.isocalendar().week`.

## Algorithms behind the models

The [introductory slides](Introduction_to_ML.pptx) accompany the ML material. The 28 data structures PDFs form a separate course reference, from [data representation](DS_Lecture_1.pdf), [sorting](DS_Lecture_9.pdf) and [hashing](DS_Lecture_15.pdf) to [balanced trees](Lec%2022_23%20%28AVL%20Trees%29.pdf), [graph traversal](Lec%2030_31%20Elementary%20Graph%20Algorithms.pdf) and [shortest paths](Lec%2034_35%20SSSP.pdf). Credit for the teaching materials belongs to the instructors identified in the slides.
