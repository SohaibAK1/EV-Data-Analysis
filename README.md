# 🚗 Electric Vehicle Population Data Analysis

A data analysis project exploring real-world Electric Vehicle (EV) registration data using Python.  
Completed as part of the **GROWAI Data Analysis Internship** (Mar–Jun 2025).

---

## 📌 Project Objectives

- Clean and prepare the dataset for analysis
- Explore key trends in EV adoption over time
- Visualise insights like model distribution, CAFV eligibility, and location-based patterns
- Build a linear regression model to predict electric range based on EV specifications

---

## 🗂️ Dataset

- **Source:** Real-world Electric Vehicle Population dataset
- **Contents:** EV registrations including make, model, year, electric range, CAFV eligibility, and location data

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| pandas | Data cleaning and manipulation |
| matplotlib | Data visualisation |
| seaborn | Statistical charts |
| scikit-learn | Linear regression model |
| Jupyter Notebook | Analysis environment |

---

## 📊 Key Analysis Performed

### 1. Data Cleaning
- Handled missing values and null entries
- Standardised data types and column formats
- Removed duplicates and irrelevant records

### 2. Exploratory Data Analysis (EDA)
- EV adoption trends over time (year-wise growth)
- Top EV makes and models by registration count
- Distribution of Battery Electric Vehicles (BEV) vs Plug-in Hybrid (PHEV)
- Location-based patterns — state and city-wise EV distribution

### 3. CAFV Eligibility Analysis
- Breakdown of Clean Alternative Fuel Vehicle eligibility across the dataset
- Comparison of eligible vs non-eligible vehicles by model and range

### 4. Predictive Modelling
- Built a **Linear Regression model** to predict electric range based on vehicle specifications
- Evaluated model performance using standard regression metrics

---

## 📈 Sample Visualisations

> Charts generated during analysis include:
> - Year-wise EV registration growth (line chart)
> - Top 10 EV models by count (bar chart)
> - BEV vs PHEV distribution (pie chart)
> - State-wise EV population (bar chart)
> - Electric range distribution (histogram)
> - Regression model fit plot

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/SohaibAK1/EV-Data-Analysis.git
   ```

2. Install required libraries:
   ```bash
   pip install pandas matplotlib seaborn scikit-learn jupyter
   ```

3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

4. Run all cells from top to bottom.

---

## 💡 Key Insights

- EV registrations have grown significantly year over year, with the sharpest rise post-2018
- Tesla and Nissan dominate EV registrations in the dataset
- Battery Electric Vehicles (BEV) account for the majority of registrations vs PHEVs
- Electric range varies significantly across makes — luxury brands consistently show higher range
- The regression model confirms a positive relationship between model year and electric range

---

## 👤 Author

**Sohaib Akhtar**  
Data Analyst (Transitioning) | WordPress Developer  
📧 akhtersohaib5@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/sohaib-akhter-5655ba134)

---

*This project was completed as a course assignment during the GROWAI Data Analysis Internship, 2025.*
