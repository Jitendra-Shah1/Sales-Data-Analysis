#  Sales Data Analysis — Superstore Dataset

A comprehensive exploratory data analysis (EDA) project on the Sample Superstore dataset, covering univariate, bivariate, and multivariate analysis to uncover actionable business insights around sales, profit, discounting, and customer behavior.

---

## Project Structure

```
Sales_Data_Analysis/
│
├── Sales_Data_Analysis.ipynb   # Main analysis notebook
├── Sample - Superstore.csv     # Dataset (see instructions below)
└── README.md                   # Project documentation
```

---

## 📌 Dataset

**Source:** [Superstore Dataset — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final/data)

The dataset contains **9,994 retail transactions** from a US-based superstore spanning **2014 to 2017**, with the following key fields:

| Column | Description |
|---|---|
| Order Date / Ship Date | Transaction and fulfillment dates |
| Region | US region (West, East, Central, South) |
| Category / Sub-Category | Product classification |
| Sales | Revenue per transaction |
| Profit | Net profit per transaction |
| Discount | Discount applied (0–0.8) |
| Ship Mode | Shipping method used |
| Customer Name | Customer identifier |

> **Note:** Download the CSV from the Kaggle link above and place it in the project root directory before running the notebook.

---

##  Analysis Performed

### Univariate Analysis
- Distribution of Sales, Profit, and Discount (skewness, outliers)
- Order frequency by Year, Region, Category, and Ship Mode
- Product catalog size and order concentration

### Bivariate Analysis
- Sales vs. Region — identifying high and low revenue markets
- Sales vs. Category — revenue contribution by product type
- Sales vs. Time — seasonality and year-over-year trend
- Sales vs. Discount — correlation analysis
- Sales vs. Profit — margin consistency
- Discount vs. Profit — impact of discounting on profitability

### Multivariate Analysis
- Category × Sales × Profit — joint performance evaluation
- Region × Category × Profit — geographic profitability heatmap
- Customer × Sales × Profit — top customer value analysis

---

##  Key Insights

- **Total Revenue:** $2,297,200 | **Total Profit:** $286,397 | **Overall Margin: ~12.5%**
- **Technology** is the most profitable category across all regions and drives the highest revenue per order.
- **Furniture records net losses in the Central and East regions**, despite generating moderate sales — a clear margin problem driven by discounting and cost structure.
- **Discounts above ~40–50% consistently result in losses**, making blanket discounting a value-destroying strategy.
- **West region dominates** in both order volume (~32%) and total sales (~$725,457); the **South is the weakest market** at ~$391,721.
- **November and December peak every year** — a consistent Q4 demand surge driven by holiday and year-end procurement cycles.
- **Top 10 customers contribute disproportionately to total profit**, highlighting high revenue concentration risk (Pareto effect).

---

## Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, and aggregation |
| `numpy` | Numerical operations |
| `matplotlib` | Custom bar charts and scatter plots |
| `seaborn` | Statistical visualizations (KDE, heatmaps, boxplots) |

---

## ▶️ How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/sales-data-analysis.git
   cd sales-data-analysis
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) and place `Sample - Superstore.csv` in the project root.

4. Launch the notebook:
   ```bash
   jupyter notebook Sales_Data_Analysis.ipynb
   ```


