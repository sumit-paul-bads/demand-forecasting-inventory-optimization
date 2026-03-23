📦 Demand Forecasting & Inventory Optimization (Prescriptive Analytics)

🚀 Project Overview

This project presents an end-to-end analytics pipeline that integrates predictive modeling with prescriptive decision-making for inventory management.

The objective is to forecast product demand and convert those predictions into actionable inventory decisions such as safety stock and reorder points, enabling efficient and data-driven supply chain operations.

---

🎯 Key Objectives

- Forecast product demand using machine learning models
- Handle high-cardinality categorical variables efficiently
- Compare and tune multiple models for optimal performance
- Translate predictions into inventory decisions
- Build a practical, business-ready solution

---

📊 Dataset

The dataset consists of historical demand data with features such as:

- Product Code
- Warehouse
- Product Category
- Date
- Order Demand

---

🔍 Exploratory Data Analysis (EDA)

- Identified strong skewness and outliers in demand
- Observed seasonality trends across months and years
- Detected high-cardinality features (Product_Code)
- Applied log transformation to stabilize variance

---

⚙️ Feature Engineering

- Extracted month and year from date
- Applied target encoding for high-cardinality features
- Removed negative demand values (returns/cancellations)
- Created a clean modeling dataset

---

🤖 Machine Learning Models

The following models were trained and evaluated:

- Linear Regression (Ridge, Lasso)
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

📈 Model Selection

After hyperparameter tuning:

- Random Forest achieved the best performance (lowest RMSE)
- Demonstrated robustness to non-linearity and demand variability

---

📏 Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

Predictions were transformed back from log scale to ensure meaningful evaluation.

---

📦 Prescriptive Analytics (Core Contribution)

The project extends beyond prediction to decision-making:

Inventory Optimization:

- Safety Stock Calculation
- Reorder Point (ROP) Determination

Formulas:

- Safety Stock = Z × σ × √(Lead Time)
- Reorder Point = (Average Demand × Lead Time) + Safety Stock

---

📊 Output

Final output includes:

- Predicted Demand
- Demand Variability
- Safety Stock
- Reorder Point

Results were exported as an Excel file for business usability.

---

💼 Business Impact

- Reduces stockout risk
- Prevents overstocking
- Improves inventory planning
- Enables data-driven decision-making

---

🧠 Key Learnings

- Handling high-cardinality features is critical for scalability
- Tree-based models outperform linear models for complex demand patterns
- Prescriptive analytics adds real business value beyond prediction

---

🛠️ Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn
- Google Colab

---

📌 Future Improvements

- Incorporate real-time demand updates
- Add cost-based optimization (EOQ, holding vs shortage cost)
- Deploy as a dashboard or API
- Use advanced encoding techniques (e.g., CatBoost encoding)

---

🔗 Conclusion

This project demonstrates how machine learning can be effectively integrated with business logic to create a scalable inventory optimization system, bridging the gap between data science and real-world applications.
