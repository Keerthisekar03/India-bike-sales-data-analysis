## 🏍️India Bike Sales — Data Cleaning & Interactive Dashboard
A complete end-to-end data project: raw CSV cleaning, PowerBI-style presentation, and a live interactive dashboard built with HTML + Chart.js — all based on 10,000 real bike sales records across India.

## 📊 Dataset Overview
PropertyValueRecords10,000 rowsColumns15 (original) → 18 (after cleaning)Brands8 (Bajaj, Hero, Honda, Kawasaki, KTM, Royal Enfield, TVS, Yamaha)Models40 unique modelsStates10 Indian statesYears2015 – 2024
Columns: State, Avg Daily Distance, Brand, Model, Price (INR), Year of Manufacture, Engine Capacity (cc), Fuel Type, Mileage (km/l), Owner Type, Registration Year, Insurance Status, Seller Type, Resale Price (INR), City Tier

## 🧹 Data Cleaning Steps
All cleaning was done using Python (pandas). Here's a summary of every issue found and fixed:
Step 1 — Insurance Status (String Placeholder)

Issue: "Not Available" was used as a string instead of a proper null value
Fix: Replaced with NaN using .replace('Not Available', pd.NA)
Rows affected: 3,250

Step 2 — Engine Capacity (Incorrect Values)

Issue: Engine capacity (cc) contained random values between 100–1000cc regardless of model. A Hero Splendor Plus (real: 97cc) was showing values up to 991cc.
Fix: Re-mapped all values using a model-to-cc reference dictionary based on known real-world specifications
Rows affected: 10,000

Step 3 — Late Registration Flag

Issue: 735 bikes were registered more than 5 years after their manufacture date
Fix: Added two new columns — Reg Delay (Years) and Late Registration Flag (boolean)
Rows affected: 735 flagged

Step 4 — Mileage Unit Issue (Electric Bikes)

Issue: Mileage (km/l) is not a valid unit for Electric bikes
Fix: Added Mileage Unit Note column to flag the discrepancy per row
Rows affected: 3,283 (Electric bikes)

## ✅ No Issues Found

Duplicate rows: 0
Price/Resale logic errors: 0
Year range errors: 0
Categorical typos: 0

##📈 Key Insights

Balanced Market: All 8 brands have near-equal sales (1,207–1,291 units), indicating a highly competitive market with no dominant player
Even Fuel Split: Hybrid (33.6%), Petrol (33.6%), and Electric (32.8%) are almost equally distributed — reflecting India's EV transition
Resale Consistency: Resale price holds at ~59.6% of original across all owner types (First/Second/Third hand)
Punjab Leads Volume: Punjab tops all states with 1,051 units; Delhi has the highest average price at ₹2,28,110
Insurance Gap: Only 33.2% of bikes have active insurance; 34.3% are expired and 32.5% are unknown — a regulatory risk
Engine Data Caution: Engine capacity column contained synthetic/random values and was corrected using a reference map


## 🖥️ Interactive Dashboard
The file bike_dashboard_interactive.html is a fully self-contained single-page dashboard — no server, no install, no dependencies needed.
Just open the file in any browser.
Features

## 📊 8 live charts (bar, donut, pie, line)
✏️ Edit Mode — click "Edit Data" to change any value; all charts update instantly
↺ Reset button — restores original cleaned dataset values
KPI cards, city tier bars, model table, seller split — all reactive

What you can edit in real time

Total Records, Avg Price, Avg Resale Price, Mileage, Resale Retention %, Dealer %
All 8 brand unit counts
Fuel type split (Hybrid / Petrol / Electric)
Owner type distribution
Insurance status counts
State-wise sales volumes


## 📑 PowerPoint Dashboard
Bike_Sales_India_Dashboard.pptx — a 7-slide PowerBI-style presentation ready to present:
SlideContent1Title slide2Data Cleaning Summary3Key Performance Indicators4Brand & Fuel Type Analysis5State & City Tier Analysis6Ownership & Market Trends7Key Insights & Recommendations

## 🛠️ Tech Stack
ToolPurposePython (pandas, numpy,

# Built with Python · Chart.js · PptxGenJS
# Dataset: India Bike Sales (10,000 records, 2015–2024)
