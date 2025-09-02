# Customer Churn Prediction with Decision Trees

This repo contains my implementation of decision tree models in Python using Jupyter Notebooks.  
The goal was to predict **customer churn** and explore feature relationships using interpretable ML methods.

## 📂 Project Structure

- **/notebooks**
  - `cameron_bell_decision_tree.ipynb` → Customer churn prediction with Decision Trees
- **/data**
  - `customers_churn.csv` (dataset used for training/testing)

## 🚀 How to Run

1. Clone the repo:

   ```bash
   git clone https://github.com/cam-bell/customer-churn-prediction-trees.git
   cd customer-churn-prediction-trees
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open Jupyter Notebook or VS Code:
   ```bash
   jupyter notebook
   ```

## ✨ Highlights

- Built decision tree classifier to predict customer churn
- Visualized feature importance & decision boundaries
- Compared performance metrics (accuracy, precision, recall, F1-score)
- Applied SMOTE for handling class imbalance
- Implemented cross-validation for robust model evaluation
- Explored overfitting control with tree depth limitations

## 🛠️ Tech Stack

- **Python** (pandas, numpy, scikit-learn, matplotlib, seaborn, Jupyter)
- **Machine Learning**: Decision Trees, Random Forest, Gradient Boosting, Logistic Regression
- **Data Processing**: SMOTE for class balancing, StandardScaler for normalization
- **Visualization**: Matplotlib, Seaborn, Decision Tree visualization with pydotplus

## 📊 Key Findings

- **Class Imbalance**: Dataset has 85% non-churn vs 15% churn customers
- **Overfitting Control**: Limited tree depth to 4 for better generalization
- **Model Performance**:
  - Decision Tree (unrestricted): 89.4% test accuracy, 100% train accuracy (overfitting)
  - Decision Tree (max_depth=4): 94.3% test accuracy, 95.4% train accuracy
  - Cross-validation shows optimal depth around 4-5 for best generalization

## 🔧 Advanced Features

- **SMOTE Implementation**: Synthetic Minority Over-sampling for balanced training
- **Multiple Models**: Comparison of Decision Trees, Random Forest, and Gradient Boosting
- **Comprehensive Metrics**: Accuracy, Precision, Recall, F1-Score, and ROC AUC
- **Feature Engineering**: Categorical encoding and feature scaling

## 👨‍💻 Author

**Cameron Bell**

## 📝 Best Practices

**Commit history:** Commit notebooks in stages ("Add decision tree model", "Implement SMOTE balancing", "Add model comparison")

**Colab badge:** Click to open the notebook directly in Google Colab:
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cam-bell/customer-churn-prediction-trees/blob/main/notebooks/cameron_bell_decision_tree.ipynb)
