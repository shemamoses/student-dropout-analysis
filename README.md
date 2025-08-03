# 🎓 Student Dropout Analysis & Prediction Project

This repository presents a complete end-to-end data science and business intelligence solution focused on predicting and analyzing student dropout, graduation, and enrollment patterns in higher education using Python, Power BI, machine learning, and R visuals.

---

## 📌 Problem Statement

The goal is to use available student data — including demographics, academic history, and socioeconomic indicators — to:

- Predict student outcomes (`Dropout`, `Graduate`, or `Enrolled`)
- Analyze the key drivers behind these outcomes
- Provide actionable visual insights via dashboards and reports

---

## 📁 Folder Structure

```
📦 Student-Dropout-Project/
├── data/                          # Raw and processed Excel/CSV datasets
│   └── Final_combined_data.xlsx
├── notebooks/                    # Jupyter notebooks for each step
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_innovation_tuning.ipynb
│   ├── 05_export_powerbi.ipynb
├── outputs/                      # Exported CSVs used in Power BI
│   ├── cleaned_student_data.csv
│   ├── feature_importance.csv
│   ├── predictions.csv
│   └── powerbi_data.xlsx
├── dashboards/                   # Power BI files and layout images
│   └── Student_Dropout_Analysis.pbix
├── presentation/                 # Final summary slides
│   └── Student_Dropout_Analysis_Enhanced.pptx
├── README.md                     # This documentation file
```

---

## 🛠 Tools & Technologies

- **Python** (pandas, sklearn, seaborn, matplotlib)
- **Power BI** (Dashboards, DAX, KPIs, Slicers)
- **R Visuals in Power BI** (`ggplot2` for boxplot/violin plots)
- **Jupyter Notebook**
- **Excel & CSV for data exchange**

---

## 🔍 Project Workflow

### Part 1: Data Understanding & Preparation

- Source: UCI Student Performance Dataset (4424 records, 36+ features)
- Cleaned column names, removed missing values
- Encoded categorical variables and engineered grade-based features

### Part 2: Python Analytics

- Performed EDA with histograms, boxplots, and correlation heatmaps
- Trained a **Random Forest Classifier** with ~85% accuracy
- Tuned hyperparameters with `GridSearchCV`
- Ranked top predictive features (admission grade, semester GPA, scholarship)

### Part 3: Power BI Dashboard

- Integrated cleaned and prediction data into Power BI
- Created interactive visuals:
  - 📊 Dropout by Gender, Course, Scholarship
  - 🎯 KPIs: Dropout Rate, Accuracy, Total Students
  - 🧪 R Visuals: Boxplots for grades vs outcome
  - 📈 Feature Importance Bars
- Used slicers for Gender, Course, Age, Scholarship status

### Part 4: Presentation & Deployment

- Final PPTX file explaining methodology, findings, and business impact
- All code, visuals, and results documented and shared

---

## 📈 Sample Visual Insights

- Dropout rate: 27.6% overall
- Dropouts more frequent among males and non-scholarship students
- Early semester grades are strong predictors of outcome
- Financial support correlated with academic success

---

## 📎 Recommendations

- Monitor low-performing students early in the semester
- Expand scholarship access where possible
- Implement data-driven interventions per course and demographic

---

## 📄 Deliverables

- ✅ Python Notebooks (5)
- ✅ Cleaned and Enhanced Datasets
- ✅ Trained Random Forest Model
- ✅ Exported feature importance & predictions
- ✅ Power BI Dashboard (`.pbix`)
- ✅ Presentation Slides (`.pptx`)
- ✅ R-enhanced Visual Analytics
- ✅ This GitHub documentation

---

## 👨‍💻 Author

**Shema Moses**

📬 [LinkedIn](#) | 🌐 [Portfolio](#)

---
