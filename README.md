# 🌍 Global Terrorism Data Analysis using Python

## 📌 Project Overview

This project analyzes the **Global Terrorism Database (GTD)** using Python to identify patterns, trends, and insights related to terrorist incidents worldwide. The analysis focuses on incidents that occurred between **2007 and 2017** and includes data cleaning, preprocessing, exploratory data analysis (EDA), and data visualization.

The project helps understand:

- Terrorism trends over time
- Countries and cities most affected
- Most common attack and weapon types
- Casualty analysis
- Terrorist organizations responsible for the highest number of deaths

---

## 🎯 Objectives

- Clean and preprocess the Global Terrorism Dataset.
- Handle missing and invalid values.
- Perform Exploratory Data Analysis (EDA).
- Visualize terrorism trends.
- Identify major affected regions and countries.
- Analyze attacks, weapons, targets, and terrorist groups.

---

## 📂 Dataset

**Dataset:** Global Terrorism Database (GTD)

The dataset contains information about terrorist incidents around the world, including:

- Date
- Country
- City
- Region
- Attack Type
- Weapon Type
- Target Type
- Terrorist Group
- Number of Killings
- Number of Wounded
- Hostage Information
- Property Damage
- Latitude & Longitude

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📚 Libraries Used

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

---

## 📋 Project Workflow

### 1. Import Libraries

Loaded all required Python libraries for data analysis and visualization.

---

### 2. Load Dataset

Loaded the Global Terrorism Database CSV file using Pandas.

---

### 3. Data Selection

Selected only the required columns such as:

- Year
- Month
- Day
- Country
- Region
- City
- Attack Type
- Weapon Type
- Target Type
- Terrorist Group
- Number of Killings
- Number of Wounded
- Property Damage
- Hostage Information
- Latitude
- Longitude

---

### 4. Data Cleaning

Performed several preprocessing steps:

- Renamed columns for readability.
- Simplified long category names.
- Filtered incidents between **2007–2017**.
- Removed doubtful terrorism cases.
- Replaced negative values with appropriate defaults.
- Filled missing values.
- Converted data types.
- Converted categorical columns into category datatype.

---

### 5. Exploratory Data Analysis (EDA)

Performed descriptive statistics and explored:

- Distribution of deaths
- Distribution of terrorist deaths
- Distribution of perpetrators
- Distribution of ransom amount
- Correlation among casualty-related variables

---

### 6. Time Series Analysis

Analyzed terrorism trends over time.

Visualizations include:

- Daily deaths
- Monthly cumulative deaths
- Deaths by calendar month

---

### 7. Attack Analysis

Studied:

- Top attack types
- Monthly attack trends

---

### 8. Weapon Analysis

Analyzed:

- Most used weapons
- Weapon-wise deaths
- Monthly weapon trends

---

### 9. Target Analysis

Studied:

- Most targeted sectors
- Deaths by target type
- Monthly target trends

---

### 10. Geographic Analysis

Identified:

- Top affected cities
- Top affected countries
- Most affected regions

---

### 11. Terrorist Group Analysis

Analyzed:

- Top terrorist organizations
- Deaths caused by each organization

---

## 📊 Visualizations

The notebook contains multiple visualizations including:

- Histogram of deaths
- Histogram of terrorist deaths
- Histogram of perpetrators
- Histogram of ransom amount
- Correlation Heatmap
- Daily deaths line chart
- Cumulative deaths line chart
- Monthly deaths bar chart
- Weapon trend scatter plot
- Target trend scatter plot
- Attack trend scatter plot
- Top 10 cities bar chart
- Top 10 countries bar chart
- Top 5 regions bar chart
- Property damage analysis
- Top attack types
- Top weapon types
- Top target types
- Top terrorist organizations

---

## 📈 Key Insights

- Terrorist incidents significantly increased after 2010.
- Explosions and bombings were the most common attack type.
- Explosives were the deadliest weapon category.
- Private citizens and government institutions were among the most targeted sectors.
- Iraq, Afghanistan, Pakistan, and Syria experienced the highest number of fatalities.
- Certain terrorist organizations were responsible for a large percentage of total casualties.

---

---

## ▶️ How to Run the Project

### Clone Repository

```bash
git clone https://github.com/Aakruti17/gtd-python-project.git
```

### Navigate to Project

```bash
cd Global-Terrorism-Analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Global_Terrorism_Python.ipynb
```

---

## 📦 Requirements

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

---

## 📸 Sample Outputs

- Distribution of Deaths
- Correlation Heatmap
- Terrorism Trends (2007–2017)
- Top Countries by Deaths
- Top Cities by Deaths
- Top Terror Groups
- Attack Type Analysis
- Weapon Type Analysis

---

## 🎓 Learning Outcomes

Through this project, I gained hands-on experience in:

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Time Series Analysis
- Statistical Analysis
- Python Programming
- Pandas & NumPy
- Matplotlib & Seaborn

---

## 🚀 Future Improvements

- Build an interactive Power BI dashboard.
- Create Tableau visualizations.
- Develop a Streamlit web application.
- Perform predictive analysis using Machine Learning.
- Integrate GIS-based maps for geographical visualization.

---

## 👩‍💻 Author

**Aakruti Gulhane**

Data Analyst | Python Developer | Business Analyst Enthusiast

---

## ⭐ If you found this project useful, don't forget to give it a star!
