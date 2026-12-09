# Why Do Shoppers Leave Without Buying?
**Purchase prediction and shopper segmentation in an online cosmetics store**
CSC 8000 Programming for Machine Learning · Villanova University · Jessica Kotlarek

Using about 20 million clicks from a real online cosmetics store (Oct 2019 – Feb 2020), this project:
- explores how shoppers move from view → cart → purchase and how activity changes around Black Friday and the holidays
- predicts whether a visit with an add-to-cart ends in a purchase (logistic regression and random forest, with balanced class weights; evaluated with F1 for buyers)
- groups shoppers into five types with K-means, visualized with PCA

The full write-up is in `Ecommerse_Project_Report.pdf`.

## Repository contents
| File | What it is |
|---|---|
| `ProgrammingForMLFinalProject.ipynb` | All code, with outputs: cleaning, feature engineering, models, clustering |
| `Ecommerse_Project_Report.pdf` | Final report (ACM format) |
| `requirements.txt` | Python packages used |
| `data/` | Empty in the repo. Put the Kaggle CSVs here (see below) |

## Getting the data
The data is too large for GitHub (about 2 GB), so it is not included.

1. Download the dataset from Kaggle: [eCommerce Events History in Cosmetics Shop](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop)
   (or with the Kaggle CLI: `kaggle datasets download -d mkechinov/ecommerce-events-history-in-cosmetics-shop`)
2. Unzip it and put the five CSV files in the `data/` folder:
   ```
   data/2019-Oct.csv
   data/2019-Nov.csv
   data/2019-Dec.csv
   data/2020-Jan.csv
   data/2020-Feb.csv
   ```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook ProgrammingForMLFinalProject.ipynb
```
Then run all cells from top to bottom (**Kernel → Restart & Run All**).

The notebook saves cleaned data and session tables to `data/` as `.pkl` files (`clean_data.pkl`, `all_sessions.pkl`, `cart_sessions.pkl`) so later sections can reload them instead of repeating the slow steps.

**Resources:** the full dataset is about 20 million rows, so the full run takes a while (the session aggregation and random forest cross-validation are the slowest steps). Random seeds are fixed (`random_state=1`), so results should match the report.

## Results at a glance
- 3.4% of visits include a purchase; 87% of visits with an add-to-cart end without buying
- Random forest (depth 14) catches 70% of buyers, with F1 = 0.40 for buyers (5-fold CV F1 = 0.399)
- K-means finds five shopper types, from quick browsers (52%) to decisive buyers (2.4%)
