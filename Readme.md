<h1 align="center">🍽️ Restaurant Analytics & Recommendation Project</h1>
<p align="center">Identifying Star Restaurants Using Exploratory Data Analysis & Dashboarding</p>

---

## 📌 **Project Overview**

A restaurant consolidator wants to revamp their B2C portal using intelligent automation.  
To support this transformation, they need a data-driven way to:

- Identify **star restaurants**
- Generate **restaurant recommendations**
- Understand **restaurant behavior** across cities and countries

The goal of this project is to analyze the provided datasets, extract key insights, and visualize the important factors influencing restaurant success.

This project includes:
- Data cleaning  
- Preprocessing  
- Exploratory Data Analysis (EDA)  
- Insight extraction  
- Tableau dashboarding  

---

## 🎯 **Problem Statement**

A restaurant consolidator aims to use intelligent automation to redesign their B2C portal.  
To enable a smart recommendation engine, the business needs new **metrics and matrices** to identify top-performing restaurants.

The datasets provided:

| Dataset | Description | Attributes |
|--------|-------------|------------|
| **data.csv** | Main restaurant dataset | 19 attributes |
| **Country-Code.csv** | Country reference dataset | 2 attributes |

You are required to determine the matrices that identify **star restaurants**, explore customer behavior, and generate insightful recommendations.

---

## 📁 **Project Files**

| File | Description |
|------|-------------|
| `data.csv` | Main restaurant dataset |
| `Country-Code.csv` | Country code mapping |
| `analysis.ipynb` | Python EDA & preprocessing file |
| `dashboard.twbx` | Tableau Dashboard Workbook |
| `README.md` | Project documentation |

---

## 🔍 **1. Data Import, Understanding & Inspection**

### ✔ Tasks Performed
- Loaded datasets
- Inspected structure, datatypes, summary stats
- Checked for:
  - Missing values
  - Duplicates
  - Inconsistencies
  - Null distributions
  - Outliers

### ✔ Actions
- Identified and removed duplicate restaurant entries  
- Standardized country codes using `Country-Code.csv`  
- Cleaned inconsistent ratings and cost values  

---

## 📊 **2. Exploratory Data Analysis (EDA)**

### 🗺️ **2.1 Geographic Distribution**
- Identified cities with **maximum** and **minimum** number of restaurants  
- Mapped restaurants by **country & city**  
- Highlighted top restaurant hubs

### 🍟 **2.2 Franchise Analysis**
- Discovered which franchises have the **widest national presence**  
- Compared local restaurants vs big franchise chains

### 🍽️ **2.3 Table Booking Availability**
- Computed ratio:  
  **restaurants that allow table booking vs those that do not**  
- Analyzed customer preferences related to booking options

### 🛵 **2.4 Online Delivery Insights**
- Calculated percentage of restaurants providing **online delivery**  
- Analyzed differences between delivery vs non-delivery restaurants  
- Compared **vote counts**, showing customer engagement levels

---

## 🍛 **3. Cuisine Analysis**

### 🔟 **3.1 Top 10 Cuisines Served**
Identified the most widely served cuisines across cities.

### 🍽️ **3.2 Cuisine Count per Restaurant**
- Maximum & minimum cuisines a restaurant serves  
- Found the **most served cuisine in each city**

### 💰 **3.3 Cost Distribution**
- Distribution of restaurant costs  
- Compared cost variations across cities & cuisines

### ⭐ **3.4 Rating Analysis**
- Distribution of ratings  
- Relationship between **cost, delivery options, cuisine variety, votes**, and ratings  
- Identified factors most influencing restaurant success

---

## 📈 **4. Dashboarding (Tableau)**

### ✔ Tableau Visualizations Include:
- Restaurant distribution by country, city  
- Cuisines heatmap  
- Ratings & cost distribution  
- Online delivery and table booking trends  
- Franchise presence analysis  
- Votes vs delivery comparison  
- Stars restaurant identification matrix  

### 🎨 **Dashboard Goals**
- Allow the user to **interactively explore restaurants**
- Show factors that influence ratings
- Identify what makes a restaurant a **“star restaurant”**

---

## 🧰 **Tools & Technologies**

| Category | Tools |
|----------|-------|
| Programming | Python, Pandas, NumPy, Matplotlib, Seaborn |
| Dashboard | Tableau |
| Data | CSV datasets |
| Development | Jupyter Notebook |

---

## 📊 **Key Insights (Summary)**

- Cities like **(fill in from your results)** host the highest number of restaurants  
- Certain franchise brands dominate multiple countries  
- Restaurants offering **delivery** tend to receive **higher votes**  
- Restaurants serving **multiple cuisines** attract broader audiences  
- Cost has a **moderate impact** on ratings  
- Online delivery percentage is a major customer preference metric  
- Cuisine variety, cost, and delivery options are all **strong indicators** of star restaurants  

(You can update these with your actual results.)

---

## 📌 **Project Structure**

