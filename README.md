# OTT-Viewer-Churn-Prediction-BigData

# 📊 OTT Viewer Churn Prediction using Big Data Analytics

 Course: Big Data Analytics (MBA – Business Analytics)
Student Name:Erugurala Teja  
Roll No:24MBMB19  
Industry: Media & Entertainment  
Project Type: Capstone Project (40 Marks + Viva)  
Topic: Viewer Churn Prediction for OTT Platforms  

---

 Project Overview

This project explores how **Big Data Analytics** can help OTT platforms (like Netflix, Amazon Prime, Disney+ Hotstar, etc.) understand viewer behavior, predict churn, and optimize their business strategy.  
It demonstrates the power of **Apache Spark Ecosystem** — including **Spark Core**, **Spark SQL**, **Spark MLlib**, **Spark Streaming**, **Structured Streaming**, and **GraphX**.

All five use cases are implemented and demonstrated using **Databricks Community Edition**.


 Project Objectives

1. Analyze OTT viewer feedback data to understand user satisfaction.
2. Predict which viewers are likely to churn based on reviews and ratings.
3. Analyze subscription plans and optimize offerings.
4. Implement real-time streaming for customer retention and sentiment monitoring.
5. Visualize customer journey and influence using graph analytics.

 Use Cases Implemented

Use Case 1: Predictive Churn Model Development (Core + MLlib)**
- **Goal:** Predict which users are likely to unsubscribe (churn) based on review content and ratings.
- **Tools Used:** Spark Core, Spark MLlib  
- **Process:**
  - Data cleaning and preprocessing (Spark Core)
  - Text vectorization (TF-IDF)
  - Model training using Logistic Regression, Random Forest, Decision Tree
  - Accuracy comparison (AUC and Accuracy metrics)
- **Result:**  
  Random Forest achieved ~81% accuracy and was identified as the best churn prediction model.

Use Case 2: Subscription Plan Analysis & Optimization (Spark SQL)**
- **Goal:** Analyze churn and satisfaction trends across different OTT subscription plans.
- **Tools Used:** Spark SQL  
- **Process:**
  - Synthetic “plan_type” column generated (Basic, Standard, Premium)
  - SQL queries executed to find churn rate, average rating, and performance by plan
  - Identified high-churn plans requiring optimization
- **Result:**
  - **Basic Plan:** Highest churn (~42%)
  - **Premium Plan:** Highest satisfaction (~4.2 rating)
  - Suggested offering upgrade discounts for Basic users.


Use Case 3: Real-Time Personalized Retention Offer Triggering (Spark Streaming)**
- **Goal:** Detect real-time viewer dissatisfaction and trigger retention offers automatically.
- **Tools Used:** Spark Streaming  
- **Process:**
  - Simulated real-time stream using socket/text source
  - Streamed live reviews or events into Spark Streaming
  - Applied sentiment analysis and churn probability model
  - Triggered alert/offer for at-risk users
- **Result:**  
  Live alerts generated for negative reviews; demonstrated proactive retention.


 Use Case 4: Live Support Chat Quality Monitoring (Structured Streaming)**
- **Goal:** Analyze live customer support chat logs to monitor agent performance and sentiment in real-time.
- **Tools Used:** Spark Structured Streaming  
- **Process:**
  - Real-time JSON chat logs streamed into Spark
  - Applied NLP-based sentiment detection
  - Filtered low-sentiment messages for manager review
- **Result:**  
  Detected low-quality or frustrated user interactions instantly.

 Use Case 5: Customer Journey & Influence Mapping (GraphX)**
- **Goal:** Map relationships and influence between viewers (referrals, friends, followers).
- **Tools Used:** Spark GraphX (via GraphFrames in PySpark)
- **Process:**
  - Created graph with `user_id` as vertices and `referral` relationships as edges
  - Calculated PageRank, in-degree, and connected components
  - Identified top influencer viewers
- **Result:**  
  Found a group of highly influential users contributing to positive retention.

---

