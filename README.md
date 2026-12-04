# python-data-analysis-case-study
# 📱 PhonePe Digital Payments Case Study (2018–2021)

## 📌 Project Overview
This project analyzes digital payment transaction data from **PhonePe** alongside regional demographic data across **36 states/UTs and 736 districts in India** (Q1 2018 – Q2 2021)  . Using Python, this case study covers data cleaning, consistency auditing, exploratory data analysis (EDA), demographic correlation, and data visualization  .

---

## 📂 Repository Structure
* `PhonePe_Digital_Payments_Case_Study.ipynb` – Complete Python notebook with code, outputs, and visualizations   .
* `phonepe-pulse_raw-data_q12018-to-q22021-v0-1-5-1720351752.xlsx` – Multi-sheet raw dataset   .
* `district_code_mapping.csv` – Clean mapping of 742 unique district names to district codes exported during EDA  .
* `Visuals/` – Saved charts and plots from the analysis   .
* `requirements.txt` – Python dependencies required to run the notebook.

---

## 📊 Key Findings & Insights (From Analysis)
* **Explosive Growth Trajectory:** Total quarterly transactions grew steadily from Q1 2018 to peak in **2021 Q2** (with only a brief pandemic dip in 2020 Q2 before a strong rebound)  .
* **Top Performing States:** **Karnataka** (2.98B transactions), **Maharashtra** (2.83B), and **Telangana** (2.35B) led the country in overall transaction volume  .
* **Highest Spend Per User:** **Telangana** (₹30,654) and **Andhra Pradesh** (₹24,431) recorded the highest average transaction amount per registered user  .
* **Dominant Device & Payment Mode:** **Xiaomi** was the #1 device brand across 35 out of 36 states/UTs (with Samsung leading in Sikkim)  . In Maharashtra (2019 Q3), **Peer-to-peer payments** and **Merchant payments** accounted for the vast majority of transaction volume.
* **Demographic Correlation:** Population density and transaction volume showed a moderate positive correlation (**r = 0.419**), indicating that densely populated districts drive higher digital payment adoption, though infrastructure and awareness also play key roles .
* **Data Quality Audit:** Cross-checking district-level aggregates against state-level totals confirmed 100% consistency in transaction counts and user totals, while flagging a reporting discrepancy in **Andhra Pradesh's** total INR amount.

---

## 💡 Actionable Recommendations
1. **Target High-Growth Districts:** Expand merchant onboarding and digital payment services in districts showing rapid quarterly transaction growth  .
2. **Scale Infrastructure:** Optimize app performance and server capacity to handle sustained peak transaction volumes seen in 2021  .
3. **Boost Low-Adoption Regions:** Run targeted user-acquisition and cashback campaigns in lower-volume states (such as Lakshadweep, Andaman & Nicobar Islands, and Mizoram)  .

---

## 🛠️ Tech Stack
* **Python 3** (`pandas`, `matplotlib`, `openpyxl`)  
* **Jupyter Notebook**

---

## 🚀 How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com
