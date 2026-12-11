# 📦 AI Demand Forecasting & Dynamic Inventory Optimization

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Scikit-Learn](https://img.shields.io/badge/ML-HistGradientBoosting-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Power BI](https://img.shields.io/badge/Power_BI-DAX_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![SQL](https://img.shields.io/badge/SQL-PostgreSQL_Queries-336791?style=for-the-badge&logo=postgresql&logoColor=white)]()

An interactive retail supply chain intelligence platform that solves the two biggest inventory challenges: **preventing stockout losses** while **minimizing excess holding capital** through Machine Learning demand forecasting and automated Operations Research math.

---

## ⚡ Quick Start

```bash
# 1. Clone repository
git clone https://github.com/Suniltkumartsk/AI-Based-Demand-Forecasting-and-Inventory-Optimization-.git
cd AI-Based-Demand-Forecasting-and-Inventory-Optimization-

# 2. Install dependencies
pip install -r requirements.txt

# 3. Train models & compute replenishment
python src/train_and_optimize.py

# 4. Launch interactive dashboard
streamlit run app.py
```
> 💡 *Dashboard opens automatically at `http://localhost:8501`.*

---

## 🚀 Live Interactive Dashboard Highlights

The Streamlit Control Tower (`app.py`) provides real-time supply chain visibility and interactive scenario planning:

- 🎨 **Dual-Theme Switcher**: Toggle seamlessly between **Dark Executive (Pro)** glassmorphism and **Light SaaS (Clean)** layouts.
- 🏬 **Multi-Store & Regional Filtering**: Drill down by Store Locations (`S001`–`S005`), Regions (`North`, `South`, `East`, `West`), Categories, SKUs, and Evaluation Date Range.
- 💰 **INR (₹) Financial Tracking & Paisa Toggle**: Real-time tracking of Realized Revenue, Stockout Lost Revenue, and Reorder Capital, with a one-click **Show Full Amount with Paisa** toggle (`₹4.07 Cr` $\leftrightarrow$ `₹40,748,434.43`).
- 📈 **AI vs. Actual Demand Trends**: Interactive Altair line charts with area shading, daily vs. 7-day moving average toggle, and a stockout impact timeline.
- ⚙️ **Interactive What-If Simulation Engine**: Adjust Target Cycle Service Level (`90%`–`99%`), Supplier Delay shocks (`-3` to `+7` days), and Order Cost multipliers (`0.5x`–`2.0x`) to dynamically recalculate Safety Stock, ROP, and EOQ.
- 📥 **Actionable Procurement Matrix**: Filterable by stock health (`All SKUs`, `Needs Attention`, `Healthy Only`) with color-coded alerts and one-click CSV export.

---

## 🔄 End-to-End Workflow

```mermaid
flowchart LR
    A["📊 Retail Inventory\n(73,100 Records)"] --> B["⚙️ Feature Pipeline\n(Lags, Rolling & Seasonality)"]
    B --> C["🤖 HistGradientBoosting\n(94.6% Accuracy)"]
    C --> D["📐 Operations Research\n(SS, ROP, EOQ Math)"]
    D --> E["🖥️ Streamlit App\n(Simulation & Procurement)"]
```

---

## 📊 Key Performance Benchmarks

| Metric | Baseline Forecast | AI Model (Ours) | Business Impact |
| :--- | :---: | :---: | :--- |
| **Forecast Accuracy** | 93.91% | **94.60%** | Higher predictability on high-velocity days |
| **WAPE (Error %)** | 6.09% | **5.40%** | Lower variance on promotional spikes |
| **MAE (Mean Error)** | 8.32 units | **7.38 units** | Closer replenishment tracking |
| **Forecast Bias** | +5.03 | **+0.048** | Eliminates chronic over-ordering |

---

## 🧮 Inventory Optimization Formulas

Rather than static rule-of-thumb ordering, dynamic parameters are computed using bivariate demand and lead-time uncertainty:

- **Safety Stock ($SS$)**:
  $$SS = Z \times \sqrt{L \cdot \sigma_D^2 + D^2 \cdot \sigma_L^2}$$
  *(Accounts for both daily demand fluctuations and supplier delivery delays)*

- **Reorder Point ($ROP$)**:
  $$ROP = (D \times L) + SS$$
  *(Triggers new replenishment orders automatically)*

- **Economic Order Quantity ($EOQ$)**:
  $$EOQ = \sqrt{\frac{2 \times D_{\text{annual}} \times S}{H}}$$
  *(Minimizes the sum of purchase order fees and holding costs)*

---

## 📂 Project Structure

```text
├── app.py                      # Interactive Streamlit Control Tower Dashboard
├── data/
│   ├── raw/                    # retail_store_inventory.csv (73,100 rows), products.csv & sales_inventory.csv
│   └── processed/              # Model predictions (test_predictions.csv) & inventory parameters
├── src/
│   ├── generate_data.py        # Dataset ingestion & schema standardization
│   ├── features.py             # Leak-free time-series lags & rolling features
│   ├── inventory.py            # Safety Stock, ROP, and EOQ calculations
│   └── train_and_optimize.py   # Model training & optimization pipeline
├── sql/                        # Star schema DDL & analytical window queries
├── power_bi/                   # DAX measures & Power BI dashboard guide
└── requirements.txt            # Project dependencies
```

---

## 🛠️ Tech Stack

- **Frontend**: Streamlit, Altair Charts, Custom HTML/CSS
- **Modeling & Machine Learning**: Scikit-Learn (`HistGradientBoostingRegressor`), Pandas, NumPy
- **Database & Analytics**: SQL (Star Schema & Window Functions)
- **Business Intelligence**: Power BI (DAX Measures & Dimensional Modeling)

---

### 📄 License
This project is open-source under the **MIT License**.
