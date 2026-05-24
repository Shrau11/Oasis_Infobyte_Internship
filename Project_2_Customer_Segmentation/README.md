# Customer Segmentation Analysis

## Project Overview
This project performs Customer Segmentation Analysis using Machine Learning techniques. The objective is to identify different customer groups based on purchasing behavior and income patterns to help businesses create targeted marketing strategies.

---

## Problem Statement
An e-commerce company wants to understand its customers better by grouping them into meaningful segments based on:
- Income
- Spending behavior
- Purchase patterns

Customer segmentation helps businesses:
- Improve marketing strategies
- Increase customer satisfaction
- Target the right audience
- Improve sales performance

---

## Dataset Information
The dataset contains:
- Customer income
- Product spending details
- Purchase frequency
- Customer demographics
- Campaign response data

Dataset used:
`ifood_df.csv`

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Collection
Loaded the customer dataset for analysis.

### 2. Data Cleaning
- Checked missing values
- Removed unnecessary columns
- Verified data types

### 3. Exploratory Data Analysis (EDA)
Performed:
- Statistical analysis
- Correlation analysis
- Distribution analysis
- Outlier detection

### 4. Feature Scaling
Used StandardScaler to normalize features before clustering.

### 5. K-Means Clustering
Applied K-Means clustering algorithm to segment customers.

### 6. Elbow Method & Silhouette Score
Used to determine the optimal number of clusters.

### 7. Visualization
Created charts and plots to visualize customer segments.

---

## Key Visualizations

### Correlation Heatmap
![Correlation Heatmap](Charts/correlation_heatmap.png)

### Income Distribution
![Income Distribution](Charts/income_distribution.png)

### Elbow Method
![Elbow Method](Charts/elbow_method.png)

### Silhouette Score
![Silhouette Score](Charts/silhouette_score.png)

### Customer Segments
![Customer Segments](Charts/customer_segments.png)

### Cluster Sizes
![Cluster Sizes](Charts/cluster_sizes.png)

### Age Distrr=ibution
![Age Distribution](Charts/age_distribution.png)

---

## Key Insights
- High-income customers spend significantly more on products.
- Customers were grouped into 4 meaningful clusters.
- Some customer groups prefer premium products.
- Low-spending customers can be targeted with discounts and loyalty programs.

---

## Business Recommendations
- Create personalized marketing campaigns for each customer segment.
- Offer premium products to high-value customers.
- Provide discounts and loyalty rewards for low-value customers.
- Improve customer retention strategies.

---

## Results
Successfully segmented customers into different groups using K-Means clustering, enabling better business decision-making and targeted marketing.

---

## Folder Structure

```bash
Project_2_Customer_Segmentation/
│
├── Charts/
├── Dataset/
├── Customer_Segmentation_Analysis.ipynb
└── README.md
```

---

## Author
**Shravani Pankhade**

Data Analytics Intern Project - Oasis Infobyte