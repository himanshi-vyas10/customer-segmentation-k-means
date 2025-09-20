## Customer Segmentation using K-Means Clustering  

# Project Overview  

This project applies K-Means Clustering to segment customers based on their purchasing behavior. The objective is to identify distinct customer groups
that businesses can target with personalized strategies to improve customer satisfaction and revenue.
The analysis was performed in Google Colab using Python and libraries such as pandas, matplotlib, seaborn, and scikit-learn.

# Key Features  
Data cleaning and preprocessing

Exploratory Data Analysis (EDA) with visualizations

Applying K-Means Clustering for customer segmentation

Determining the optimal number of clusters using the Elbow Method

Visualizing clusters for business insights

# Repository Contents  
customer-segmentation-kmeans.ipynb – Google Colab Notebook with full code and analysis

customer-segmentation-kmeans.pdf – PDF export of the notebook for quick viewing

customer-segmentation.csv – Dataset used for clustering

# Tech Stack  

Language: Python

Libraries: pandas, matplotlib, seaborn, scikit-learn

Platform: Google Colab

# Insights from Customer Segmentation (K-Means)  
 Based on clustering of customers by Annual Income (x-axis) and Spending Score (y axis):

 Cluster 1 (Red, High Income – High Spending)
 Premium segment → wealthy customers who spend a lot.
 These are the most valuable customers to retain with exclusive loyalty programs.
  
 Cluster 2 (Blue, Low Income – High Spending)
 Impulsive buyers → limited income but high spending.
 Risky group (may not sustain long-term), but can be engaged with affordable deals.
 
 Cluster 3 (Pink, Low Income – Low Spending)
 Budget-conscious customers → low income and cautious spending.
 Not profitable to heavily target with marketing campaigns.
 
 Cluster 4 (Green, Mid Income – Mid Spending)
 Standard customers → average income and balanced spending.
 Can be nurtured with personalized offers to increase loyalty.
 
 Cluster 5 (Yellow, High Income – Low Spending)
 Potential customers → wealthy but spend little.
 Huge opportunity to increase revenue by encouraging them through premium offers,
 discounts, or bundled services.
 
# Recommendations Based on Clusters  

 Cluster 2 (Red – High Income: ~70–140k, High Spending Score: ~60–100)
 Retain these premium customers with exclusive loyalty programs, luxury
 offers, and VIP services.
 
 Cluster 5 (Blue – Low Income: ~15–40k, High Spending Score: ~60–100)
 Engage them with discounts, festival offers, and affordable luxury
 products.
 Be cautious with credit-based schemes since their income is limited.
 
 Cluster 3 (Pink – Low Income: ~15–40k, Low Spending Score: ~0–40)
 Least profitable group.
 Offer basic, budget-friendly products, but don’t spend too much on
 marketing here.
 
 Cluster 1 (Green – Mid Income: ~40–70k, Mid Spending Score: ~40–60)
 Stable customer base.
 Provide personalized offers, loyalty rewards, and bundled deals to
 steadily increase spending.
 
 Cluster 4 (Yellow – High Income: ~70–140k, Low Spending Score: ~0–40)
 Target with premium memberships, upselling, and cross-selling.
 Special campaigns can convert them into high spenders.
