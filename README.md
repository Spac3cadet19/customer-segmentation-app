#  Customer Segmentation App

![Streamlit](https://img.shields.io/badge/Built%20with-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![License](https://img.shields.io/badge/License-MIT-green)

This is a **Streamlit-based Machine Learning Web App** that segments customers into distinct groups based on their purchasing behavior using **K-Means Clustering**.  
This helps businesses identify patterns and tailor marketing strategies for each customer group.

---

##  Live App
 **Try it here:** [Customer Segmentation App](https://customer-segmentation-app-mw7paserdiwiwqr8uxpaen.streamlit.app/)

---

##  Overview
This app allows users to input customer information such as:
- Age  
- Income  
- Total Spending  
- Number of Web Purchases  
- Number of Store Purchases  
- Number of Web Visits per Month  
- Recency (Days since last purchase)

The app then predicts the **customer segment (cluster)** that the individual belongs to, based on a pre-trained **K-Means model**.

---

##  Features
-  Simple, interactive UI built with Streamlit  
-  Real-time predictions using a trained ML model  
-  Scaled feature inputs for consistent clustering  
-  Fast and easy-to-deploy web interface  

---

##  Tech Stack
- **Language:** Python  
- **Framework:** Streamlit  
- **Libraries:** Pandas, NumPy, Scikit-learn, Joblib  
- **Model:** K-Means Clustering  

---
## How It Works

The user enters customer details through the Streamlit interface.

The inputs are scaled using a pre-trained StandardScaler.

The scaled data is passed to a K-Means model loaded via joblib.

The model predicts the appropriate customer segment.

## Example Use Case

Businesses can use this app to:

Identify high-value customers

Personalize marketing campaigns

Predict and analyze spending behavior

Segment users for loyalty programs
