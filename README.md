# 🌳 Classification and Regression with Decision Tree

This repository explores how **Decision Tree algorithms** can be applied to both **classification** and **regression** problems using Python. The project was created as part of an Artificial Intelligence coursework to better understand how machines can learn patterns from data and make predictive decisions.

The implementation focuses on building a clear, interpretable model that helps visualize how data is split at each step, how decisions are made, and how tree depth affects model accuracy and generalization. By working through both classification and regression cases, this project provides a practical foundation for understanding one of the most intuitive algorithms in machine learning.

---

## 🧠 What This Project Does

In simple terms, a **Decision Tree** works like a flowchart — it asks a series of “if-then” questions to reach a conclusion.  
This project demonstrates that concept through two main experiments:

1. **Classification Tree** — predicting categorical outcomes (e.g., Low, Medium, High risk).  
2. **Regression Tree** — predicting continuous values (e.g., numerical scores or prices).

Both notebooks include data preprocessing, model training, evaluation, and visualization. Each step is carefully commented to help readers understand *why* each action is performed.

---

## ⚙️ How It’s Built

The project is written in **Python**, mainly using:
- `scikit-learn` for model building,
- `pandas` and `numpy` for data manipulation,
- `matplotlib` and `seaborn` for visualization,
- and Jupyter Notebook as the main workspace.

🔍 Insights and Observations

Through the experiments, several key findings were observed:

For classification, the Decision Tree clearly shows how splitting criteria (like Gini Impurity or Entropy) influence the model’s decisions. Visualization of the tree helps reveal which features contribute most to predictions.

For regression, adjusting parameters such as maximum depth and minimum samples per leaf demonstrates the trade-off between bias and variance shallow trees underfit, while overly deep trees tend to overfit.

The models perform best when balanced between interpretability and generalization, making Decision Trees not just accurate but also transparent.

Visual outputs, including tree diagrams, confusion matrices, and error plots, are provided to enhance understanding of how the algorithm behaves under different configurations.

💡 Why Decision Trees?

Decision Trees are one of the most intuitive machine learning models easy to explain, visualize, and debug.
They require minimal data preparation and can handle both numerical and categorical data.
This project showcases how they can serve as the foundation for more advanced ensemble methods like Random Forests and Gradient Boosted Trees, making them a perfect starting point for beginners in AI and data science.
