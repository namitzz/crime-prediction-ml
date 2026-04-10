# Crime Prediction & Analysis (Machine Learning Project)

## Overview

This project analyses over 1 million real-world crime records from the UK Metropolitan Police dataset to understand patterns in crime and predict future crime levels across different areas.

The goal was to take a large, messy dataset and turn it into something structured and usable for modelling, while ensuring the results remain realistic and not artificially inflated.

The project covers the full data science pipeline, from cleaning and feature engineering to predictive modelling, clustering, and scalable data processing concepts.

---

## Dataset

* Source: https://data.police.uk
* Size: ~1.1 million rows
* Data type: Street-level crime incidents (UK Metropolitan Police)

The dataset is not included in this repository due to its size.

To run this project:

1. Download the dataset from the link above
2. Place the CSV file in the project root
3. Update the file path in the notebook if needed

---

## Project Structure

```text
crime-prediction-ml/
├── crime_prediction.ipynb
├── README.md
├── requirements.txt
├── report.pdf
└── images/
```

---

## Key Steps

### 1. Data Cleaning & Preparation

* Removed duplicates (~100k rows)
* Dropped redundant columns (e.g. Crime ID, Context)
* Handled missing values appropriately
* Standardised text fields (whitespace cleaning)
* Reduced dataset from 1.13M → ~1.00M rows

---

### 2. Feature Engineering

Key features created:

* `prev_month_crime` → strongest predictor
* `crime_type_variety` → diversity of crimes per area
* `month` → temporal context
* `most_common_crime` → dominant crime type (encoded)

Care was taken to **avoid data leakage**, removing:

* `crime_change`
* `area_avg_crime`
* `theft_count`

---

### 3. Exploratory Data Analysis

Key insights:

* Crime is heavily concentrated in a small number of areas
* Strong temporal persistence (previous month predicts next)
* Slight seasonal variation but weak standalone correlation
* Violence-related crimes dominate overall distribution

---

### 4. Predictive Modelling

Models implemented:

* Linear Regression (baseline)
* Decision Tree
* Random Forest (final model)

Evaluation metrics:

* R²
* RMSE
* MAE
* 10-fold cross-validation

#### Final Results (Random Forest):

* Test R²: **0.83**
* CV R²: **0.88**
* RMSE: ~10.85

Key finding:

> Previous month crime is by far the most important predictor.

---

### 5. Clustering (Unsupervised Learning)

K-Means clustering was used to identify patterns without using the target variable.

* Optimal clusters: **K = 4**
* Silhouette score: ~0.36

Key cluster:

* A small group of high-activity hotspots (inner London)
* Extremely high crime persistence and diversity

This validated modelling insights independently.

---

### 6. MapReduce Implementation

A simplified MapReduce pipeline was implemented in Python:

* **Map:** (LSOA, crime_count)
* **Shuffle:** group by LSOA
* **Reduce:** aggregate counts

This demonstrates how large-scale datasets can be processed in parallel systems like Spark.

---

## Key Learnings

* Real-world datasets require extensive cleaning before modelling
* Data leakage can severely mislead model performance
* Ensemble models (Random Forest) improve generalisation
* Temporal features dominate spatial prediction problems
* Clustering provides insights beyond prediction
* Large-scale data processing benefits from parallel paradigms like MapReduce

---

## Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* Jupyter Notebook

---

## Setup Instructions

1. Clone the repository:

```bash
git clone https://github.com/namitzz/crime-prediction-ml.git
cd crime-prediction-ml
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the notebook:

```bash
jupyter notebook
```

---

## Author

Namit Singh Sarna

* Final-year Computer Science student (University of Leicester)
* Focus: Machine Learning, AI systems, and backend engineering

---

## Notes

* Dataset not included due to size
* Designed to reflect real-world modelling constraints
* Focused on interpretability and realistic performance rather than inflated metrics
