Customer Segmentation Analysis

Titel: Marketing Analytics: Customer Segmentation 

📋 Project Overview

This project performs customer segmentation analysis for an e-commerce company using Python. By analyzing customer behavior and purchase patterns, we group customers into distinct segments to enable targeted marketing strategies, improve customer satisfaction, and optimize business decisions.

Problem Statement
The company lacks a data-driven framework to distinguish between various customer types—such as high-value loyalists, occasional bargain hunters, or customers at risk of churning. Without clear customer segmentation, marketing efforts are inefficiently distributed, resulting in lower conversion rates, wasted advertising spend, and missed opportunities for personalized customer engagement.

🎯 Objective

The primary goal is to identify meaningful customer segments based on purchasing behavior and demographic data. This segmentation helps businesses:

· Personalize marketing campaigns for different customer groups
· Identify high-value customers for retention strategies
· Understand customer preferences and shopping patterns
· Optimize product recommendations and promotions
· Improve overall customer experience and loyalty



🛠️ Tools and Technologies

· Python 3.8+ - Primary programming language
· Pandas - Data manipulation and analysis
· NumPy - Numerical computations
· Matplotlib & Seaborn - Data visualization
· Scikit-learn - Machine learning (clustering algorithms)
· Jupyter Notebook - Interactive development and analysis


Steps Performed

1. Data Collection

2. Data Exploration and Cleaning

3. Feature Engineering

4. Exploratory Data Analysis (EDA)

5. Customer Segmentation

6. Visualization

7. Insights and Recommendations

📈 Key Findings

SEGMENT: High-Value At-Risk (Wine-Focused) (Cluster 0)
============================================================
Size: 843 customers (38.2%)

Key Characteristics:
- Average Income: $71,726
- Average Spending: $1,190
- Days Since Last Purchase: 50
- RFM Score: 11.7
- Top Product: Wines
- Preferred Channel: Store 
- Family Status: No Children
- Deal Seeking: Low

Strengths:
- High customer value
- Responsive to marketing campaigns
- High spending

Opportunities:
...
- Purchase Frequency: 8.17
- Customer Lifetime Value: $597.05
- Predicted Churn Risk: Medium


Recommendation: Precision Engagement Strategy

Based on the analysis of Cluster 0, your highest-value segment is currently sitting in a precarious "At-Risk" state. While they represent 38.2% of your customer base and boast a significant average income, their average recency (50 days) and medium churn risk suggest that your most profitable customers are beginning to drift.

The Strategic Priority: High-Value Retention
Your primary objective should be re-engaging Cluster 0 before they transition from "At-Risk" to "Churned." Because this group is high-spending ($1,190 avg.) but low on deal-seeking, traditional discount-heavy marketing will likely waste margin without driving true loyalty.

1. Personalized "Wine Club" Experience
Since Wines are their top product and they prefer Store channels, move away from digital-only mass marketing.

Action: Implement a "VIP Store Invitation" program. Invite this segment to exclusive in-store wine tastings or early-access releases.

Goal: Leverage their high spending power by reinforcing the premium nature of the brand.

2. Multi-Channel Synchronization
Despite their preference for physical stores, their "Responsive to marketing campaigns" trait suggests they are paying attention to your communications.

Action: Use email or SMS to trigger "Restock" reminders based on their average purchase frequency (8.17). If they haven't visited in 45 days, send a personalized recommendation for a new wine vintage available at their local branch.

3. Family-Status Tailored Messaging
Data shows this group typically has "No Children."

Action: Ensure marketing imagery and copy reflect a lifestyle relevant to childless professionals or empty-nesters (e.g., entertaining guests, sophisticated dining, travel) rather than "back-to-school" or family-bulk savings.
