# 🌾 AgriSense-LK

**Weekly Automated Machine Learning for Sri Lankan Produce Prices, Market Intelligence, Cultivation Targeting, and Yield-Quality Valuation**

---

## 📘 Overview

**AgriSense-LK** is an AI-driven decision-support system designed for Sri Lanka’s agriculture sector.
It automates weekly machine learning workflows that forecast produce prices, rank markets, recommend cultivation strategies, and estimate yield quality from images.

The system helps farmers, traders, and policymakers make data-backed decisions for fairer trade, better crop planning, and improved income prediction.

---

## 🧠 Project Description

AgriSense-LK integrates over 9 years of daily market data from the **Central Bank of Sri Lanka (CBSL)** to produce four key ML services:

1. **Price & Demand Forecasting** – Predicts next-week wholesale and retail prices for vegetables, fruits, and rice.
2. **Market Analytics** – Ranks economic centers by opportunity and proximity for buyers and sellers.
3. **Cultivation Targeting** – Suggests what to plant next using short-term price momentum and risk analysis.
4. **Yield Quality & Income Estimation** – Grades produce images and predicts income using vision models.

All components are built on a **weekly automated pipeline** with drift monitoring, retraining, and MLOps practices.

---

## 👨‍💻 Team Members

* Matharaarachchi C.J
* Samarasinghe R.T
* Vidyasarani G.G.T
* Fasnas M.F.M

**Supervisor:** Mr. Deemantha Siriwardana
**Co-Supervisor:** Ms. Ayesha Wijesooriya

---

## ⚙️ Dependencies

* **Programming:** Python 3.10+
* **Libraries:** pandas, numpy, scikit-learn, lightgbm, xgboost, pytorch/keras, flask
* **Database:** MongoDB (Atlas or on-premise)
* **Scheduler:** Airflow / Cron / GitHub Actions
* **Containerization:** Docker + Nginx + Gunicorn
* **Optional Tools:** Redis (for caching), OSRM (for distance cost), MS Planner (for project tracking)

---

## 🧩 System Architecture

![System Architecture](architecture.jpg)

```

+-------------------+
| CBSL Price Data   |
+---------+---------+
          |
          v
+-------------------+
| Data Ingestion &  |
| Validation Layer  |
+---------+---------+
          |
          v
+---------------------------+
| Feature Engineering & ML  |
| Models (S1–S4)            |
| - Forecast                |
| - Rank & Proximity        |
| - Cultivation Targeting   |
| - Quality & Income        |
+-------------+-------------+
              |
              v
+---------------------------+
| Flask API Services        |
| /forecast  /rank          |
| /cultivate /quality/score |
+-------------+-------------+
              |
              v
+---------------------------+
| MongoDB + Frontend + API  |
+---------------------------+
```

---

## 🧪 How to Run the Project

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-team>/agrisense-lk.git
   cd agrisense-lk
   ```

2. **Set up dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Configure MongoDB and environment variables**

   * Add `.env` file with connection details.

4. **Run Flask API**

   ```bash
   python app.py
   ```

5. **Access endpoints**

   * `/forecast?market=Pettah&item=Beans&price_type=retail`
   * `/rank?item=Tomato&role=buyer&lat=6.93&lon=79.85`
   * `/cultivate?region=Matale&top_k=5`
   * `/quality/score`

---

## 💻 Technologies Used

* **Backend:** Python (Flask), Gunicorn, Nginx
* **Machine Learning:** LightGBM, XGBoost, Temporal Fusion Transformer, EfficientNet
* **Database:** MongoDB
* **Automation:** Airflow / GitHub Actions
* **Version Control:** Git + GitHub
* **DevOps:** Docker, MLOps (model registry, retraining, monitoring)

---

## 🧾 Version Control Info

* Repository: [GitHub – AgriSense-LK](https://github.com/Charakajayamith2002/AgriSense-LK)
* Branching Model: `main` (stable) + `dev` (active development)
* Weekly commits align with project milestones (PP1 → PP2 → Final).
* CI/CD: Automated testing & deployment via GitHub Actions.

---

## 🗂️ License

This project is developed for academic and research purposes under the IT Research Project guidelines of the Faculty of Computing.

---
