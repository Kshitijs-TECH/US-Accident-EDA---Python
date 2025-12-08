# 🚗 US Accidents Dataset – Exploratory Data Analysis (EDA)

This project performs an in-depth **Exploratory Data Analysis (EDA)** on the **US Accidents (2016–2020)** dataset.  
The goal is to uncover insights, identify accident patterns, analyze severity factors, and understand the influence of environmental and temporal conditions on road accidents across the United States.

---

## 📌 **Project Objectives**

- Understand dataset structure, columns, and missing values  
- Perform data cleaning and feature engineering  
- Analyze accident distribution across:
  - Time (hour, day, month, year)
  - Geography (states, cities, weather conditions)
  - Severity level  
- Visualize patterns, correlations, and accident hotspots  
- Identify factors contributing to high accident severity  

---

## 📂 **Dataset Information**

- **Source:** US Accidents (Kaggle: “US Accidents Dec20 Updated”)  
- **Size:** ~2.8 million records  
- **Type:** Real-world traffic accident data collected via multiple APIs  
- **Key Columns:**
  - `Start_Time`, `End_Time`
  - `Severity`
  - `City`, `State`, `Zipcode`
  - `Temperature`, `Visibility`, `Weather_Condition`
  - `Humidity`, `Wind_Speed`
  - `Sunrise_Sunset`, `Civil_Twilight`, etc.

---

## 🧹 **Data Cleaning & Preprocessing**

### ✔ Steps Performed
- Checked and handled missing values  
- Converted **Start_Time** → datetime  
- Extracted new time-based features:
  - `Hour`
  - `Month`
  - `Year`
  - `Day_of_Week`
- Removed unnecessary columns for EDA  
- Generated missing-value visualizations  
- Ensured no additional NaNs were created after feature engineering  

---

## 📊 **Exploratory Data Analysis**

### 🔎 Key Analyses
- Accident frequency by **hour**, **day**, **month**, **year**
- Severity-level distribution  
- Top states and cities with highest accident occurrences  
- Weather factors affecting accidents:
  - Fog, rain, low visibility, temperature drops  
- Traffic and environmental correlation analysis  
- Heatmap showing relationships between numerical features  

### 📈 Visualizations Include:
- Bar Charts  
- Countplots  
- Line plots  
- Pairplots  
- Heatmaps (Missing values + Correlation)  

---

## 🛠 **Tech Stack**

| Tool | Purpose |
|------|---------|
| **Python** | Main analysis language |
| **Pandas** | Data handling & cleaning |
| **NumPy** | Numerical operations |
| **Matplotlib / Seaborn** | Visualizations |
| **Jupyter Notebook** | Interactive development |

---

## 📁 **Project Structure**



