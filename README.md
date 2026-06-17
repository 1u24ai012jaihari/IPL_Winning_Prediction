# 🏏 IPL Player Batting Hand Prediction using Machine Learning
> A Machine Learning classification project that predicts whether an IPL cricket player bats **Right-Handed** or **Left-Handed** based on player profile attributes.
---
## 📌 Project Overview
This project uses a real IPL player dataset containing **566 players** to build a classification model.
Five different Machine Learning algorithms were trained, evaluated, and compared — with the best model 
saved for future predictions.
**Target Variable:** `Batting_Hand` → `Right_Hand` or `Left_Hand`
---
## 📂 Dataset
| Feature | Description |
|---|---|
| `Player_Name` | Name of the IPL player |
| `DOB` | Date of Birth |
| `Batting_Hand` | Right Hand / Left Hand *(Target Variable)* |
| `Bowling_Skill` | Bowling style (e.g., Right-arm medium, Left-arm fast) |
| `Country` | Player's country of origin |
- **Total Records:** 566 players
- **Total Missing Values:** 257 (handled during preprocessing)
- **Countries Represented:** 11 (India, Australia, South Africa, etc.)
- **Unique Bowling Styles:** 16
---
## 🔬 Project Workflow
Import Libraries & Dataset
Exploratory Data Analysis (EDA)
Data Preprocessing & Cleaning
Feature Engineering
Train-Test Split (80:20)
Model Training (5 Algorithms)
Model Evaluation & Comparison
Best Model Selection & Saving
---
## 📊 Exploratory Data Analysis
- Distribution of **Batting Hand** (Target Variable)
- **Country-wise** player distribution
- **Bowling Skill** category analysis
- **Missing Value** heatmap
- **Age distribution** from DOB
- **Correlation Matrix**
---
## ⚙️ Preprocessing Steps
- Handled **257 missing values** across multiple columns
- **Label Encoding** for categorical target variable (`Batting_Hand`)
- **Column Transformer** for encoding categorical features (`Bowling_Skill`, `Country`)
- **80:20 Train-Test Split** with stratified sampling
  - Training Set: **374 samples**
  - Testing Set: **94 samples**
---
## 🤖 Models Trained
| # | Model | Train Accuracy | Test Accuracy |
|---|---|---|---|
| 1 | Decision Tree | 81.28% | 81.91% |
| 2 | **Logistic Regression** | **81.01%** | **82.97% ✅** |
| 3 | Random Forest | 84.49% | 81.91% |
| 4 | Support Vector Machine (SVM) | 73.79% | 73.40% |
| 5 | Neural Network (MLP) | 81.28% | 80.85% |
> 🏆 **Best Model: Logistic Regression** with **82.97% Test Accuracy**
---
## 🛠️ Tech Stack
| Tool | Purpose |
|---|---|
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) | Core Language |
| ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white) | Data Manipulation |
| ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) | Numerical Computing |
| ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white) | Machine Learning |
| ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat) | Visualization |
| ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat) | Statistical Plots |
---
## 📁 Project Structure
IPL_Winning_Prediction/ │ ├── dataset/ │ └── IPL dataset.xlsx # Raw dataset │ ├── IPL Winning Prediction.ipynb # Main Jupyter Notebook │ ├── column_transformer.pkl # Saved Column Transformer ├── label_encoder_target.pkl # Saved Label Encoder ├── logreg_model.pkl # Logistic Regression (Best Model) ├── tree_model.pkl # Decision Tree Model ├── forest_model.pkl # Random Forest Model ├── svm_model.pkl # SVM Model ├── neural_nets_model.pkl # Neural Network Model │ └── README.md

---
## 🚀 How to Run
1. **Clone the repository**
   ```bash
   git clone https://github.com/1u24ai012jaihari/IPL_Winning_Prediction.git
   cd IPL_Winning_Prediction
Install dependencies

bash
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl jupyter
Launch Jupyter Notebook

bash
jupyter notebook "IPL Winning Prediction.ipynb"
Run all cells to reproduce the analysis and results.

📈 Key Learnings
Real-world datasets always have missing values — learning to handle them is crucial
Feature engineering (encoding strategies) greatly impacts model performance
Comparing multiple algorithms before finalizing a model is best practice
Stratified splitting ensures balanced class distribution in train/test sets
