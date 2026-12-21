# Data Science Internship Projects | Corizo

This repository contains two projects completed during my **3-month Data Science Internship at Corizo**, where I worked as a **Data Scientist Intern**.

The projects demonstrate practical experience in Python programming, Exploratory Data Analysis (EDA), statistical analysis, data visualization, and Machine Learning.

## Internship Details

| Details | Description |
|---|---|
| Company | Corizo |
| Role | Data Scientist Intern |
| Duration | 3 Months |
| Projects Completed | 1 Minor Project and 1 Major Project |

## Projects Overview

| # | Project Name | Type | Domain |
|---|---|---|---|
| 1 | Body Measurement Analysis (NHANES 2020) | Minor Project | Healthcare / Public Health |
| 2 | Semiconductor Yield Prediction (Pass/Fail Classifier) | Major Project – Group 8 | Semiconductor Manufacturing |

## 🛠️ Tools & Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Joblib
- Google Colab / Jupyter Notebook

---

## Project 1: Body Measurement Analysis (NHANES 2020)

### Project Overview
An Exploratory Data Analysis and statistical analysis project using the NHANES 2020 dataset. The project compares male and female body measurements and explores relationships between physical measurements and health indicators.

### Dataset
- Female Dataset: 4,221 records
- Male Dataset: 4,081 records
- Features: Weight, Height, Arm Length, Leg Length, Arm Circumference, Hip Circumference, and Waist Circumference.

### Key Activities
- Data loading and cleaning using NumPy and Pandas.
- Exploratory Data Analysis (EDA).
- Descriptive statistical analysis.
- Data visualization using histograms and box plots.
- Feature engineering: BMI, Waist-to-Height Ratio, and Waist-to-Hip Ratio.
- Z-score standardization.
- Pearson and Spearman correlation analysis.
- Outlier detection using the IQR method.

### Key Findings
- Male participants had a higher average weight (approximately 88.4 kg) compared to female participants (approximately 77.4 kg).
- Both weight distributions were right-skewed.
- BMI, weight, waist circumference, and hip circumference showed strong positive correlations.
- Outlier analysis identified participants with unusually high body measurement ratios.

---

## Project 2: Semiconductor Yield Prediction

### Project Overview
A Machine Learning classification project that predicts whether a semiconductor manufacturing unit will pass or fail quality inspection based on sensor data.

The objective is to explore sensor patterns and develop a model that can support early detection of potential manufacturing defects.

### Dataset
- Dataset: `signal-data.csv`
- Records: 1,567
- Original Columns: 592
- Sensor Features: 590
- Target Variable: Pass/Fail
- Pass Label: -1
- Fail Label: 1

### Key Activities
- Data cleaning and missing-value treatment.
- Removal of constant and zero-variance features.
- Exploratory Data Analysis.
- Feature correlation analysis.
- Median imputation.
- Class balancing using SMOTE.
- Feature scaling using StandardScaler.
- Feature selection using Random Forest.
- Dimensionality reduction using PCA.
- Model development using:
  - Random Forest
  - Logistic Regression
  - Support Vector Machine (SVM)
  - K-Nearest Neighbours (KNN)
- Hyperparameter tuning using GridSearchCV.
- Model evaluation using Accuracy, Precision, Recall, F1-Score, and Confusion Matrix.
- Model saving using Joblib.

### Model Performance

| Model | Accuracy |
|---|---:|
| SVM | **99.66%** |
| Random Forest | 98.98% |
| Logistic Regression | 95.05% |
| KNN | 90.27% |

**Best Model:** Support Vector Machine (SVM), with a reported accuracy of 99.66%.

### Key Findings
- Data preprocessing reduced the number of columns from 592 to 443.
- SMOTE was used to handle class imbalance.
- SVM achieved the highest reported performance among the evaluated models.
- Feature selection helped explore the importance of sensor signals.

### Future Improvements
- Apply SMOTE only to training data to avoid data leakage.
- Evaluate using an untouched test set with the original class distribution.
- Explore additional metrics such as PR-AUC.
- Experiment with advanced classification algorithms.

---

## Repository Structure

```text
Data-Science-Internship-Projects/
│
├── Minor_Project.ipynb
├── Major_Project.ipynb
│
├── data/
│   ├── nhanes_adult_female_bmx_2020.csv
│   ├── nhanes_adult_male_bmx_2020.csv
│   └── signal-data.csv
│
├── models/
│   └── svm_final_model.pkl
│
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repository-name>.git
cd <your-repository-name>
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks and execute the cells in sequence.

**Note:** The datasets are not included in the repository. Add the required CSV files to the `data/` folder and update file paths if necessary.

## Skills Demonstrated

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Statistical Analysis
- Data Visualization
- Feature Engineering
- Correlation Analysis
- Outlier Detection
- Machine Learning
- Classification Algorithms
- SMOTE and Imbalanced Data Handling
- Feature Selection and PCA
- Hyperparameter Tuning
- Model Evaluation

## Author

**Omkar Kadam**

Data Scientist Intern | Corizo

- GitHub: https://github.com/omkar658
- LinkedIn: https://www.linkedin.com/in/omkar-kadam-25913a389?utm_source=share_via&utm_content=profile&utm_medium=member_android

**Internship Duration:** 3 Months

**Major Project:** Semiconductor Yield Prediction – Group 8

---

⭐ If you found this repository useful, consider giving it a star
