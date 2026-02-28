Big Data Machine Learning Project
Medicare Physician Payment Prediction & Scalability Analysis
1. Project Overview

This project applies Big Data engineering and distributed Machine Learning techniques using PySpark to analyze and predict Medicare physician payment amounts. The objective is to demonstrate the complete Big Data analytics lifecycle, including data ingestion, preprocessing, feature engineering, distributed model training, hyperparameter tuning, scalability analysis, and business insight generation.

The dataset used is:

Medicare Physician & Other Practitioners by Provider and Service (2023)

The project integrates:

Distributed data processing with PySpark

Machine Learning with Spark MLlib

Hyperparameter tuning using CrossValidator

Scalability and cost-performance analysis

Tableau dashboards for visualization

2. Dataset Description

Source: Medicare public dataset (2023)
Format: CSV
Processing size (for experimentation): 10,000 rows (sampled)
Execution environment: Apache Spark

Key Features:

Provider information (State, Type, ZIP)

Service information (HCPCS Code)

Volume metrics (Total Services, Beneficiaries)

Cost metrics (Submitted Charge, Allowed Amount, Payment Amount)

Engineered features (Payment Ratio, Service Intensity, Log Features)

Target Variable:

Avg_Mdcr_Pymt_Amt (Average Medicare Payment Amount)

3. Technical Implementation
3.1 Data Engineering

Data loaded using SparkSession

Repartitioned for distributed execution

RDD-based cleaning applied

Numeric columns cleaned and cast to double

Missing values handled

Feature engineering implemented

Partition distribution verified

Storage Format: CSV
Partition Strategy: Repartition(8) for balanced distributed execution

3.2 Feature Engineering

Engineered features include:

services_per_bene

days_per_bene

allowed_ratio

payment_ratio

log_services

log_benes

Categorical features were encoded using StringIndexer.
Feature vectors assembled using VectorAssembler.
StandardScaler applied before model training.

4. Machine Learning Models

Four baseline regression models were implemented:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

Gradient Boosted Trees Regressor

Evaluation Metrics:

RMSE

R²

5. Hyperparameter Tuning

Each model was tuned using:

CrossValidator (3-fold)

ParamGridBuilder

Parallelism enabled

Parameters tuned:

Linear Regression → regParam

Decision Tree → maxDepth

Random Forest → numTrees

GBT → maxIter

Performance comparison was conducted between baseline and tuned models.

6. Scalability Analysis

Three scalability experiments were conducted:

6.1 Strong Scaling

Fixed dataset size
Increased number of partitions
Measured training time

6.2 Weak Scaling

Increased dataset fraction proportionally
Adjusted partitions
Measured training time

6.3 Cost-Performance Analysis

Simulated computational cost based on partitions
Compared time vs cost trade-offs

Results exported in structured format for Tableau visualization.

7. Tableau Dashboards

Four structured CSV files were generated:

Dashboard 1: Data Quality & Pipeline Monitoring

Missing value percentage

Dataset summary

Schema information

Partition configuration

Dashboard 2: Model Performance & Feature Importance

Baseline RMSE & R²

Tuned RMSE & R²

Performance improvement

Feature importance (Random Forest)

Dashboard 3: Business Insights

State-level average payment

Provider-type comparison

HCPCS-level analysis

Dashboard 4: Scalability & Cost Analysis

Strong scaling results

Weak scaling results

Cost-performance tradeoff

All dashboards are built from four consolidated CSV files.

8. Key Findings

Ensemble models (Random Forest, GBT) outperform Linear Regression.

Payment-related variables show strong multicollinearity.

Healthcare payments are highly right-skewed.

Distributed training improves scalability but introduces shuffle overhead.

Cost-performance tradeoff analysis shows diminishing returns beyond optimal partition size.

9. Big Data Challenges Identified

High cardinality categorical variables

Skewed financial distributions

Potential shuffle bottlenecks

Memory considerations during feature assembly

Tradeoff between scalability and execution cost

10. Tools & Technologies Used

Python

PySpark

Spark MLlib

Pandas

Matplotlib / Seaborn

Tableau

11. Conclusion

This project demonstrates the complete Big Data Machine Learning lifecycle using distributed computing. It integrates data engineering, model development, hyperparameter tuning, performance evaluation, scalability testing, and business analytics into a unified analytical framework suitable for large-scale healthcare payment prediction.