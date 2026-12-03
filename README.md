# 📊 HR Analytics & Employee Directory Dashboard (Power BI)

An interactive, two-page HR Analytics solution built in **Power BI Desktop**, featuring data cleaning in **Microsoft Excel / Power Query**, custom **DAX benchmarking measures**, and a modern dark-and-teal SaaS interface.

---

## 🖼️ Dashboard Preview

### 1. Executive Overview
High-level workforce analytics tracking total compensation by department, active vs. inactive headcount, remote work distribution, and regional workforce concentration.
![Overview Dashboard](Images/Overview_Page.png)

### 2. Interactive Employee Directory
Single-employee profile lookup powered by a searchable `Employee_ID` slicer, displaying dynamic KPI cards alongside individual-vs-department benchmarking visuals.
![Employee Directory](Images/Employee_Directory_Page.png)

---

## 🎯 Key Features & Analytical Highlights

* **Data Cleaning & Transformation:** Standardized raw employee records (`Raw_Employee_Dataset.csv` `Cleaned_Employee_Data.xlsx`) by resolving missing values, formatting dates, and structuring categorical attributes.
* **Custom DAX Measures:**
  * **Department Average Salary Benchmark:** Dynamically calculates the average salary of the selected employee's department (`ALLEXCEPT`) for direct compensation comparison.
  * **Department Average Age & Company Max Age:** Powers a radial gauge benchmark comparing individual employee age against department and company baselines.
* **App-Like Navigation & UX:** Built custom sidebar page navigation with active/inactive states, rounded card containers, and a clean `#2B2B2B` dark theme accented with `#26D0CE` teal.

---

## 🛠️ Tools & Technologies Used

* **Power BI Desktop** (Data Modeling, DAX, Interactive Visuals, Bookmarks/Navigation)
* **Power Query & Microsoft Excel** (ETL, Data Cleaning, Standardization)

---

## 📂 Dataset & Data Source

* **Original Raw Dataset:** Sourced from [Kaggle — Messy Employee Dataset](https://www.kaggle.com/datasets/desolution01/messy-employee-dataset).
* **Cleaned Dataset:** Included in this repository under `data/Cleaned_Employee_Data.xlsx` after standardizing date formats, handling missing/duplicate entries, and structuring categorical fields in Excel & Power Query.

---

## 🚀 How to View & Use

1. Download `HR_Analytics_Dashboard.pbix` from this repository.
2. Open the file in **Power BI Desktop** (free download from Microsoft).
3. Use the left sidebar buttons to switch between **Overview** and **Emp Directory**, or search any `Employee_ID` (e.g., `EMP1000`) to inspect individual compensation and demographic benchmarks.
