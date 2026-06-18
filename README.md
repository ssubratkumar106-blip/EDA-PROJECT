# 🚢 Exploratory Data Analysis (EDA) on Titanic Dataset

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Titanic dataset using Python. The main objective is to understand the dataset, clean the data, visualize important patterns, identify relationships between variables, and extract meaningful insights about passenger survival.

---

## 🎯 Objectives

* Explore the Titanic dataset.
* Clean and preprocess the data.
* Handle missing values.
* Generate statistical summaries.
* Visualize the dataset using different plots.
* Identify relationships between variables.
* Analyze correlations among numerical features.
* Draw meaningful conclusions from the data.

---

## 📂 Dataset

**Dataset:** Titanic Dataset

The dataset contains information about **891 passengers** and includes the following features:

* PassengerId
* Survived
* Pclass
* Name
* Sex
* Age
* SibSp
* Parch
* Ticket
* Fare
* Cabin
* Embarked

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 📊 Exploratory Data Analysis Performed

### Data Exploration

* Loaded the dataset
* Viewed the first and last records
* Checked dataset shape
* Inspected column names and data types
* Generated descriptive statistics

### Data Cleaning

* Checked for missing values
* Filled missing values in the **Age** column using the median
* Filled missing values in the **Embarked** column using the mode
* Removed the **Cabin** column due to a large number of missing values
* Checked and removed duplicate records

### Data Visualization

The following visualizations were created:

* Age Distribution (Histogram)
* Gender Distribution (Count Plot)
* Passenger Class Distribution (Count Plot)
* Survival Distribution (Count Plot)
* Survival by Gender
* Survival by Passenger Class
* Age vs Fare (Scatter Plot)
* Correlation Heatmap
* Box Plot for Age
* Box Plot for Fare

---

## 🔍 Key Insights

* Female passengers had a higher survival rate than male passengers.
* First-class passengers were more likely to survive than third-class passengers.
* Most passengers were between 20 and 40 years old.
* Higher ticket fares were generally associated with a better survival rate.
* Passenger Class showed a negative correlation with survival.
* Fare showed a positive correlation with survival.

---

## 📁 Project Structure

```text
EDA_PROJECT/
├── eda.ipynb
└── titanic.csv
```

---

## ▶️ How to Run

1. Clone this repository.

```bash
git clone <repository-url>
```

2. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the project.

```bash
jupyter notebook
```

4. Open **eda.ipynb** and run all the cells.

---

## 📚 Learning Outcomes

Through this project, I learned:

* Data cleaning and preprocessing
* Handling missing values
* Statistical analysis using Pandas
* Data visualization with Matplotlib and Seaborn
* Correlation analysis
* Extracting meaningful insights from real-world data

---

## 📌 Conclusion

This project demonstrates the complete Exploratory Data Analysis (EDA) process on the Titanic dataset. By analyzing and visualizing the data, valuable insights were discovered about passenger demographics and the factors influencing survival. This project strengthened my understanding of data exploration, visualization, and analytical thinking using Python.

---

## 👨‍💻 Author

**Subrat Kumar Sahoo**

B.Tech Computer Science & Engineering
Python | Data Science | Machine Learning Enthusiast
