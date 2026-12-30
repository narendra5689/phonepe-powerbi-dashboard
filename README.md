# 📱 PhonePe Analysis — Power BI Dashboard

An interactive Power BI dashboard analyzing 300K+ PhonePe transactions, built on a synthetic dataset covering payments, insurance, money transfers, recharges & bill payments, and loans. The dashboard delivers a 360° view of transaction volume, value, user demographics, and payment behavior — styled to match PhonePe's brand identity.

---

## 📊 Dashboard Preview

### Main Insights Page

![PhonePe Dashboard Overview](Dasboard_Image/image01.png)

### Service Type Breakdown (Tooltip Page)

![Service Type Breakdown](Dasboard_Image/image02.png)

---

## 🔑 Key Metrics

| Metric | Value |
| --- | --- |
| Total Transactions | 300K (+0.09% MoM) |
| Total Value | ₹3.47bn (+8.98% MoM) |
| Unique Users | 108K |
| Successful Rate | 96.00% |

---

## 🧩 Dashboard Features

- Transactions Over Time — monthly trend line (Jan–Dec) tracking transaction volume fluctuations
- Age Segment Contribution — donut chart splitting users into Gen Z, Millennials, Gen X, and Boomers
- Service Transaction Value Analysis — bar chart comparing transaction value across Loans, Insurance, Money Transfer, and Recharge/Bill Payment
- Top 5 Users (By Transaction Value) — highlights highest-value customers
- Weekday vs Weekend Usage — donut chart comparing usage patterns (Weekday: 71%, Weekend: 29%)
- Service Type Breakdown (Tooltip Page) — drill-down bar chart of Money Transfer sub-types (To UPI ID, To Self Account, To Mobile Number, To QR Code) and Loan sub-types (Bike Loan)
- Dynamic Filters — Month slicer and Payment Status filter (Failed / Pending / Successful)
- Auto-generated Insights — natural-language callouts (e.g., "On Weekdays the number of transactions are maximum")

---

## 🗂️ Dataset

A synthetic dataset simulating real-world PhonePe transaction logs, with fields:

| Column | Description |
| --- | --- |
| Transaction_ID | Unique transaction identifier |
| Amount | Transaction value (₹) |
| User_ID | Unique user identifier |
| Service | Insurance / Money Transfer / Recharge & Bill Payment / Loan |
| Service_Type | Sub-category (Term Life, Bike, Car, Health, To UPI ID, To Self Account, etc.) |
| Payment_Status | Successful / Pending / Failed |
| Reason | Status reason |
| Date | Transaction date |

---

## 🛠️ Tech Stack

- Power BI Desktop — data modeling, DAX measures, dashboard design
- Excel — data cleaning & pre-processing
- DAX — MoM % calculations, KPI cards, dynamic tooltips

---

## 📁 Repository Structure

```text
phonepay-powerbi-dashboard/
│
├── Dasboard_Image/
│   ├── image01.png          # Main dashboard view
│   └── image02.png          # Service type tooltip page
│
├── Image Assets/            # Icons & brand assets used in the report
├── PhonePe-Analysis.pbix    # Power BI project file
├── Phonepe-Final-Dataset.xlsx  # Source dataset
└── README.md
```

---

## 🚀 How to Use

1. Clone the repository

```bash
git clone https://github.com/<your-username>/phonepay-powerbi-dashboard.git
```

2. Open PhonePe-Analysis.pbix in Power BI Desktop
3. Refresh the data source if prompted, pointing to Phonepe-Final-Dataset.xlsx
4. Explore filters, tooltips, and drill-downs interactively

---

## 💡 Key Insights

- Weekday transactions consistently outpace weekend activity, accounting for 71% of total volume
- Gen X and Millennials together drive over 70% of platform activity
- Loans and Insurance contribute the highest share of total transaction value
- Overall success rate remains strong at 96%, indicating high platform reliability
