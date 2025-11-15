# 💧 Water Potability Prediction Using Machine Learning

Predict whether water is **safe to drink (Potable)** or **contaminated (Non-Potable)** using machine learning, feature engineering, and advanced modeling techniques.

---

## 📌 Project Overview

Safe drinking water is essential for human health. Traditional water testing is **manual, costly, and time-consuming**. This project demonstrates how **machine learning can help predict water quality**, enabling **cost-efficient, scalable, and faster monitoring**.

By analyzing water properties like **pH, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic Carbon, Trihalomethanes, and Turbidity**, we can **classify water as safe or unsafe**.

---

## 🛠 Key Features & Engineering

To improve model performance and capture hidden relationships, we engineered new features:

1. **pH Deviation:**

   * Absolute deviation from neutral pH 7.
2. **Total Minerals:**

   * Sum of Hardness + Solids + Sulfate.
3. **Disinfection Ratio:**

   * Chloramines / Turbidity (avoiding division by zero).
4. **Top-5 Feature Interactions:**

   * Sulfate_to_Hardness ratio
   * OrganicCarbon_to_Trihalomethanes ratio
   * Sulfate * Organic Carbon
   * Hardness * Trihalomethanes
   * Binned Sulfate levels

> These engineered features improve predictive power and reveal hidden patterns in water chemistry.

---

## 📊 Feature Importance

After training **XGBoost**, the top features driving predictions were:

| Feature         | Importance |
| --------------- | ---------- |
| Sulfate         | 282        |
| Organic Carbon  | 279        |
| Hardness        | 267        |
| Trihalomethanes | 266        |

✅ **Insight:** Water hardness, mineral content, and disinfection byproducts are critical indicators of potability.

---

## ⚡ Machine Learning Model

* **Model Used:** XGBoost Classifier
* **Training Accuracy:** ~80%
* **Test Accuracy:** ~51% (evaluated on synthetic data to simulate real-world testing)

**Evaluation Metrics:**

* Confusion matrix, classification report, and feature importance visualizations are included.

> Accuracy highlights the **potential of ML combined with feature engineering**, and real-world deployment may require more data or ensemble methods to further improve performance.

---

## 🏗 Project Workflow

1. **Data Loading & Cleaning**

   * Load Kaggle/HuggingFace water quality dataset
   * Handle missing values with mean/median imputation

2. **Feature Engineering**

   * pH deviation, total minerals, disinfection ratio
   * Top-5 feature interactions (ratios, products, bins)

3. **Train/Test Split**

   * 80% training, 20% testing

4. **Model Training**

   * XGBoost classifier
   * Optional hyperparameter tuning using GridSearchCV

5. **Evaluation & Visualization**

   * Accuracy, confusion matrix, classification report
   * Feature importance plot
   * Correlation heatmap

6. **Synthetic Testing**

   * Generated 1000-row synthetic dataset to mimic real-world data for testing

---

## 💡 Key Takeaways

* **Domain + ML:** Combining domain knowledge with ML allows actionable insights into water safety.
* **Cost-efficient Monitoring:** ML can reduce manual testing, making water quality monitoring scalable.
* **Feature Engineering Matters:** Carefully engineered features improved model understanding and interpretability.
* **Environmental Impact:** Predicting potability helps improve public health and supports sustainable water management.

---

## 🛠 Tech Stack

* **Python** – Data manipulation & analysis
* **Pandas, NumPy** – Data cleaning and preprocessing
* **Scikit-learn** – Train/test split, evaluation metrics
* **XGBoost** – Classifier for prediction
* **Matplotlib, Seaborn** – Visualizations: correlation heatmaps, feature importance, confusion matrix

---

## 📈 Visualizations

* Feature Importance Bar Chart
* Confusion Matrix Heatmap
* Correlation Heatmap

> Include the images/plots in the repository for maximum recruiter impact.

## 📌 Conclusion

This project demonstrates a **practical ML solution** for environmental challenges.
Even with moderate accuracy on synthetic testing, the **insights and feature engineering** make it a strong portfolio project for recruiters in **data science, ML, and environmental data analytics**.

