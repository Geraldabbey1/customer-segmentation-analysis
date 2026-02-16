# Customer Segmentation & RFM Analysis (Python)

## Project Overview
**Goal:** Segment the customer base of an online retailer to identify high-value customers ("Champions") and those at risk of churning.

**Business Context:** The marketing team currently treats all customers the same. By applying **RFM (Recency, Frequency, Monetary)** modeling, we can create targeted campaigns (e.g., "Win-Back" emails for at-risk users vs. "VIP Offers" for champions).

## Dataset
- **Source:** [Online Retail II (UCI Machine Learning Repository)](https://archive.ics.uci.edu/ml/datasets/Online+Retail+II)
- **Size:** ~1 million transactions (2009-2011).
- **Key Columns:** `Customer ID`, `InvoiceDate`, `Quantity`, `Price`.

## Methodology
1.  **Data Cleaning:** Removed null Customer IDs (~22% of data) and cancelled orders (Invoices starting with 'C').
2.  **Feature Engineering:** Calculated **Recency** (days since last buy), **Frequency** (total transactions), and **Monetary** (total spend) for each customer.
3.  **Scoring:** Assigned scores (1-5) for R, F, and M using Quintiles.
4.  **Segmentation:** Grouped customers into 10 named segments (e.g., "Champions", "Hibernating") based on the R and F scores.

## Insights & Visualizations

### 1. Customer Distribution
**Insight:** A large portion of the user base is "Hibernating" (Low Recency, Low Frequency). This suggests a need for a re-engagement campaign.  
![Customer Segments](images/customer_segments.png)

### 2. Value Analysis
**Insight:** "Champions" and "Loyal Customers" have the highest Average Spend. These users should be rewarded with exclusive perks to maintain retention.  
![Average Spend](images/avg_spend_by_segment.png)

## How to Run
1. Clone the repo.
2. Install dependencies: `pip install -r requirements.txt`
3. Run `notebooks/01_customer_segmentation.ipynb`.