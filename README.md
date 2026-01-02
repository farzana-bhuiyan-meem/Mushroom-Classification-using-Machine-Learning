# 🍄 Mushroom Classification Project

This project aims to build a machine learning model that predicts whether a mushroom is **edible** or **poisonous** based on various physical features. It uses a cleaned version of the UCI Mushroom dataset with semicolon-separated values.

---

## 📂 Project Structure

- `CSE422_mushroom_project.ipynb`: Main Jupyter Notebook containing all preprocessing, visualization, model training, and evaluation code.
- `mushroom_dataset_semicolon.csv`: Dataset with mushroom characteristics and target labels.
- `README.md`: Project documentation.

---

## 📊 Dataset Overview

- **Source**: UCI Mushroom Dataset (modified with semicolon `;` separator)
- **Target variable**: `class` (edible = `e`, poisonous = `p`)
- **Features**: 22 categorical attributes like cap-shape, odor, gill-size, stalk-color, spore-print-color, etc.

---

## 🧠 Models Used

- Decision Tree Classifier
- K-Means Clustering (for exploratory unsupervised learning)
- Logistic Regression (optional baseline)
- Accuracy, Precision, Recall, F1-score, and Confusion Matrix were used for evaluation.

---

## 🔍 Key Steps

1. **Data Loading & Cleaning**
   - Semicolon-separated CSV parsed using pandas
   - Missing values handled (`?` replaced appropriately)

2. **Label Encoding**
   - All categorical features were label-encoded using `LabelEncoder`

3. **EDA & Visualization**
   - Class distribution
   - Feature correlation heatmaps
   - Bar plots for key features

4. **Model Training & Evaluation**
   - Decision Tree classifier trained with default and tuned parameters
   - Performance evaluated using classification report
   - Confusion Matrix plotted for visual inspection
   - K-Means used to observe natural clustering

5. **Model Comparison**
   - Comparison between supervised and unsupervised approaches

---

## 📈 Performance Metrics

- **Decision Tree Accuracy**: ~98%+
- **K-Means**: Used for understanding unsupervised cluster separation (not directly for classification)
- **Insights**:
  - Odor, spore color, and gill characteristics were strong indicators of mushroom edibility.

---

## 🚀 How to Run

1. Clone the repository or download the notebook and dataset.
2. Install required dependencies:
   ```bash
   pip install pandas scikit-learn matplotlib seaborn
