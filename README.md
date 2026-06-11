# Amazon Product Recommendation System

## Introduction

E-commerce sites like Amazon have a vast number of products, making it hard for consumers to find products that would be interesting to them. Recommendation engines help with that issue through understanding consumer preferences and giving out products that consumers are most likely to buy or give high ratings to.

In this project, I have developed a recommender system using Amazon Electronics data. The system understands consumer-product interaction and makes recommendations based on Collaborative Filtering and Matrix Factorization approaches.

The main objective of this project was to learn about current recommender systems' functioning and develop a model that can make personalized recommendations.

---

## Problem Statement

Finding relevant products among hundreds of thousands is very challenging for users.

Showing top products to users works well for new customers but does not offer personalized recommendations.

Goals of the project include:

- Analyzing user-product interaction.
- Identifying consumer preferences.
- Predicting product ratings.
- Giving personalized product recommendations.

## Dataset

Dataset represents user rating of their experience while purchasing electronic products from Amazon.

### Details of the Dataset

| Feature | Description |
|----------|------------|
| user_id | ID of the individual customer |
| product_id | ID of the product bought |
| rating | Rating assigned to the product (1-5) |
| timestamp | Date and time of the rating assignment |

### After Data Cleansing

| Feature | Number of Entries |
|----------|----------|
| Total Rating Entries | 58,691 |
| Total Unique User IDs | 11,538 |
| Total Unique Product IDs | 4,205 |

---

## Workflow of the Project

### 1. Data Loading

Data was loaded through Pandas.

### 2. Data Cleaning

Some of the preprocessing steps carried out include:

- Removal of missing data.
- Removal of unnecessary data.
- Exclusion of inactive users.
- Exclusion of products with very low numbers of ratings.

### 3. Exploratory Data Analysis (EDA)

Different visualizations were made in order to understand the dataset.

#### Rating Distribution

- The ratings mostly comprised of 4 and 5-star ratings.
- Ratings showed that most users provided positive feedback on their experience.

#### Most Active Users

- Determination of active users who gave the most ratings.

#### Most Rated Products

- Identification of the most rated products among all users.

---
## Recommendation Techniques

### Popularity-Based Recommendation

Such technique recommends items that:

- Have high average scores.
- Receive a large number of reviews.

Strengths:

- Easy to implement
- Quick process

Shortcoming:

- Identical results for all users

---

### Collaborative Filtering

The Collaborative Filtering approach uses commonalities between users’ behaviors to recommend items.

Strengths:

- Personalized recommendations
- Improved user experience

Shortcoming:

- Suffers from sparsity when there are fewer user interactions

### Matrix Factorization (SVD)

In order to enhance the quality of recommendations, Singular Value Decomposition (SVD) technique was applied using Surprise package.

SVD uncovers the hidden interactions between users and items using lower dimensional space for their representation in terms of latent features.

Such technique is broadly used in recommendation systems and serves as the core for many industrial recommendation engines.

---

## Model Training

### Algorithm

- Singular Value Decomposition (SVD)

### Libraries Used

- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Surprise

---

## Model Evaluation

Model performance was estimated through different evaluation metrics.

| Metric   | Value    |
|-----------|---------:|
| RMSE     | 1.1055  |
| Precison@10   | 74.04% |
| Recall@10   | 74.48% |
| F1 Score | 74.26% |

### Interpretation

#### RMSE

Evaluates the prediction errors.

The lower the RMSE value, the better is the rating prediction accuracy.

#### Precision@10

Determines how many recommendations among 10 products are relevant.

A Precision@10 of 74% implies that about 7 products among 10 recommended are relevant.

#### Recall@10

Determines the proportion of relevant recommendations.

#### F1 Score

A metric of Precision and Recall.

---

## Recommendation Example

Sample recommendations for a user.

| Product ID      | Prediction score |
| --------------- | ----------------- |
| B0000BZL1P     | 4.9566           |
| B000ENUCR4     | 4.9269           |
| B000053HH5     | 4.9263           |
| B0001A06GW     | 4.9147           |
| B00009R6WO     | 4.9079           |

These products were identified as the most relevant unseen products for the user.

## Technologies Utilized

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Surprise Library
- Jupyter Notebook

---

## Folder Structure

```
Amazon-Product-Recommendation-System
│
├── Amazon_Product_Recommendation_System.ipynb
├── amazon_recommender.pkl
├── filtered_electronics.csv
├── README.md
├── requirements.txt
│
└── screenshots
    ├── rating_distribution.png
    ├── active_users.png
    └── top_products.png
```

---

## Further Enhancements

Some improvements that could be added to the project include:

- Deployment using Streamlit
- Developing a user-friendly web interface
- Using the additional product data
- Using Deep Learning-based recommendation algorithms
- Hybrid Recommendation System approach
- Deployment on cloud platforms

---

## Learnings

Through this assignment, I got hands-on experience with:

- Data Cleaning
- Exploratory Data Analysis
- Recommendation Systems
- Collaborative Filtering
- SVD Matrix Factorization
- Model Evaluation
- Machine Learning Pipeline

---

## Author

**Varshitha Sai Reddy Alla**

B.Tech | Machine Learning Learner | Future Software Engineer