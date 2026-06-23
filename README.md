# 🚖 Rapido Ride Analysis Dashboard

## 📌 Project Description

Rapido Ride Analysis is a Power BI and Python-based data analytics project built on 50K ride records to analyze bookings, revenue, cancellations, travel distance, payment methods, and city-wise fares. The project includes data cleaning, KPI creation, interactive dashboarding, and business insights for ride-performance monitoring.

---

## 📖 Project Overview

The **Rapido Ride Analysis Dashboard** is a Data Analyst project created to analyze Rapido ride booking data and generate insights related to ride demand, revenue, cancellations, payment behavior, travel distance, and city-wise fare trends.

The project uses **Python for data cleaning and preprocessing** and **Power BI for dashboard creation**. The main goal is to convert raw ride booking data into a clean and interactive dashboard that helps understand operational and customer ride patterns.

---

## 🎯 Objectives

* Analyze total ride bookings and overall ride activity
* Measure total revenue generated from rides
* Track lost / cancelled bookings
* Monitor average distance and total distance travelled
* Analyze payment-method-based revenue contribution
* Study drop-off city wise fare performance
* Build an interactive Power BI dashboard for business reporting

---

## 🗂️ Dataset Files Used

This project is based on a Rapido ride booking dataset containing around **50,000 records**.

* **rapido_unclean_50k.csv** → Raw unclean ride booking dataset
* **rapido_clean_final.csv** → Final cleaned dataset after preprocessing
* **rapido_clean_for_powerbi.csv** → Cleaned dataset prepared for Power BI dashboarding
* **Rapido_deshbord.pbix** → Power BI dashboard file

---

## 🛠️ Tools & Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Power BI**

### Skills Used

* Data Cleaning
* Data Preprocessing
* KPI Analysis
* Dashboard Design
* Business Insight Generation

---

## ⚙️ Project Workflow

### 1) Data Collection

Loaded the raw Rapido ride dataset containing booking, revenue, city, payment, and ride-related fields.

### 2) Data Cleaning & Preprocessing

Performed cleaning using Python:

* checked null values
* handled missing values
* removed / validated duplicates
* formatted date-related columns
* prepared a clean Power BI-ready dataset

### 3) Feature Preparation

Prepared analytical fields to support:

* month-wise ride trends
* cancellation analysis
* payment method analysis
* city-wise fare analysis

### 4) Dashboard Development

Imported the cleaned dataset into Power BI and built an interactive dashboard with KPI cards, charts, and slicers.

---

## 📊 Dashboard KPIs

The dashboard includes the following KPIs:

* **Total Bookings**
* **Total Revenue**
* **Average Distance**
* **Total Distance Travelled**
* **Lost / Cancelled Bookings**

---

## 📈 Dashboard Visuals

The Power BI dashboard includes:

### 1. Total Rides by Ride Month

Shows month-wise ride booking trends.

### 2. Total Revenue by Ride Month

Tracks revenue contribution across months.

### 3. Total Revenue by Payment Method

Compares revenue generated through different payment methods.

### 4. Total Fare by Drop-off City

Analyzes city-wise fare generation.

### 5. Customer Rating Summary

Displays customer rating-related information.

### 6. Interactive Slicers

The dashboard contains filters for:

* **Month**
* **Ride Day**
* **Payment Method**

---

## 📌 Key Business Questions Answered

This dashboard helps answer questions such as:

* How many rides were booked in total?
* What is the total revenue generated?
* How many bookings were lost or cancelled?
* Which payment method contributes the most revenue?
* Which cities generate the highest fares?
* How does ride volume change month by month?
* What is the average travel distance per ride?

---

## 💡 Business Insights

This project can help identify:

* high and low ride demand periods
* lost booking / cancellation volume
* preferred customer payment methods
* top revenue-generating cities
* average distance and travel patterns
* overall business performance through KPIs

---

## 📂 Project Files

### **rapido_unclean_50k.csv**
[rapido_unclean_50k.csv](https://github.com/user-attachments/files/29235359/rapido_unclean_50k.csv)

### **rapido_clean_final.csv**
[rapido_clean_final.xlsx](https://github.com/user-attachments/files/29235373/rapido_clean_final.xlsx)

### **Rapido_deshbord.pbix**

### **rapido_ride_analysis.ipynb**

[rapido_set.html](https://github.com/user-attachments/files/29235480/rapido_set.html)

### **dashboard_overview.png**

Main dashboard screenshot showing total bookings, revenue, cancellations, and overall ride analysis.

### **month_filter_view.png**

Dashboard screenshot showing month-wise filtered ride analysis.

### **payment_filter_view.png**

Dashboard screenshot focused on payment-method-based revenue analysis.

### **city_fare_view.png**

Dashboard screenshot showing drop-off city wise fare analysis.

---

## 📁 Project Structure

```bash id="j6y9up"
Rapido-Ride-Analysis-Dashboard/
│
├── data/
│   ├── rapido_unclean_50k.csv
│   ├── rapido_clean_final.csv
│   └── rapido_clean_for_powerbi.csv
│
├── dashboard/
│   └── Rapido_deshbord.pbix
│
├── notebook/
│   └── rapido_ride_analysis.ipynb
│
├── screenshots/
│   ├── dashboard_overview.png
│   ├── month_filter_view.png
│   ├── payment_filter_view.png
│   └── city_fare_view.png
│
└── README.md
```

---

## 📸 Dashboard Preview

### Dashboard Overview

<img width="1300" height="730" alt="Screenshot 2025-11-13 171625" src="https://github.com/user-attachments/assets/e9af85ec-b364-4836-8f9c-16d0910f2315" />

```md id="7m0dzw"
![Dashboard Overview](screenshots/dashboard_overview.png)
```

### Month Filter View

<img width="1338" height="727" alt="Screenshot 2025-11-13 172446" src="https://github.com/user-attachments/assets/ef281ded-afbf-40db-9a20-fe546e42364e" />
```md id="3nt11v"
![Month Filter View](screenshots/month_filter_view.png)
```

### Payment Method View

<img width="1340" height="730" alt="Screenshot 2025-11-13 172416" src="https://github.com/user-attachments/assets/20434a24-068c-4fbe-9274-76f7"/>

```md id="mglh6o"
![Payment Method View](screenshots/payment_filter_view.png)
```

### City Fare View

<img width="1299" height="723" alt="Screenshot 2025-11-13 172542" src="https://github.com/user-attachments/assets/ed08c030-154a-4851-825d-eea1b3a3586d" />

```md id="y2jx2p"
![City Fare View](screenshots/city_fare_view.png)
```

---

## 🔍 KPI Formulas / Metrics

Some important dashboard metrics used in this project:

* **Total Bookings** = Count of ride records
* **Total Revenue** = Sum of fare / billable amount
* **Cancelled Bookings** = Count of cancelled rides
* **Average Distance** = Average of distance travelled
* **Total Distance** = Sum of distance travelled
* **Lost Booking Rate** = Cancelled Bookings / Total Bookings × 100

---

## 📊 Sample DAX Measures

```DAX id="4im3yl"
Total Bookings = COUNT('Rapido'[ride_id])

Total Revenue = SUM('Rapido'[billable_amount])

Cancelled Bookings =
CALCULATE(
    COUNT('Rapido'[ride_id]),
    'Rapido'[cancelled_flag] = 1
)

Average Distance = AVERAGE('Rapido'[distance_km])

Total Distance = SUM('Rapido'[distance_km])
```

---

## 🚀 How to Use This Project

### Python side

* load the raw CSV dataset
* clean null values and duplicates
* transform and prepare ride data
* export the cleaned dataset for Power BI

### Power BI side

* open `Rapido_deshbord.pbix`
* refresh the data if required
* explore KPIs and visuals using slicers

---

## 🧠 Skills Demonstrated

This project demonstrates:

* Data Cleaning using Python
* Data Preprocessing
* KPI Design
* Power BI Dashboard Development
* Business Insight Generation
* Ride-booking data analysis

---

## 📌 Why This Project Matters

This project reflects a practical ride-booking business analytics use case. It shows how raw ride data can be cleaned, transformed, and visualized to support decisions around bookings, revenue, cancellations, payment behavior, and city performance.

It is useful for a **Data Analyst fresher portfolio** because it demonstrates:

* analytical thinking
* dashboarding skills
* KPI reporting
* business-oriented analysis

---

## 🔮 Future Improvements

This project can be improved by:

* adding cancellation reason analysis
* creating weekday/weekend and peak-hour analysis
* analyzing customer and captain ratings in detail
* integrating SQL with Power BI workflow
* building a predictive model for ride cancellations

---

## 👨‍💻 Author

**Ved Suthar**
Aspiring Data Analyst | Data Science & GenAI Learner
Ahmedabad, India
