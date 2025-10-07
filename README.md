# 🧠 WiGE Hackathon 2025 – WettaPredict Challenge  
### Team: **Tectonic Divas**  
**Affiliation:** NAPE (Nigerian Association of Petroleum Explorationists)  
**Specialization:** Geoscience | Hydrogeology | Data Science  

---

## 🚀 Project Overview

The **WettaPredict Challenge** focuses on predicting the **contact angle** — a critical surface property influencing wetting behavior and reservoir wettability.  
Our team, **Tectonic Divas**, developed a robust machine learning pipeline to accurately predict contact angles from given mineralogical and environmental parameters.

This project blends **energy data science** and **hydrogeological insights** to demonstrate how predictive modeling can support **reservoir characterization, CO₂ sequestration, and enhanced oil recovery** studies.

---

## 🧩 Objectives

- Analyze and visualize the relationships between contact angles, minerals, and fluid conditions.
- Build regression models capable of accurately predicting *contact_angle* values.
- Compare baseline and advanced models to select the most reliable one for submission.
- Prepare reproducible outputs in the correct `.csv` format for leaderboard evaluation.

---

## 🔬 Data Description

The dataset provided by WiGE includes variables such as:

| Column | Description |
|---------|-------------|
| id | Unique sample identifier |
| mineral | Mineral type |
| pressure | Fluid pressure (MPa) |
| temperature | Temperature (°C) |
| salinity | Salt concentration (ppm) |
| theta0 | Initial contact angle reference |
| contact_type | Contact angle type (advancing / receding) |
| contact_angle | Target variable (°) |

---

## 🧰 Tools and Technologies Used

| Category | Tools / Libraries |
|-----------|-------------------|
| **Programming** | Python |
| **Data Handling** | pandas, NumPy |
| **Visualization** | seaborn, matplotlib |
| **Machine Learning** | scikit-learn (RandomForestRegressor, SVR) |
| **Development** | Google Colab |
| **Version Control** | GitHub |
| **Evaluation Metrics** | RMSE, AARE (%), Correlation Coefficient (R) |

---

## ⚙️ Workflow Summary

1. **Data Exploration & Visualization**  
   - Distribution plots, violin plots, and correlation heatmaps.  
   - Identified strong relationships between contact angles and physical parameters.

2. **Feature Engineering & Preprocessing**  
   - Label encoding of categorical variables.  
   - Normalization for SVR compatibility.

3. **Model Building**
   - **Baseline:** Random Forest Regressor.  
   - **Advanced:** Support Vector Regression (SVR) — fine-tuned for improved generalization.

4. **Evaluation**
   - **SVR Model Performance**  
     - AARE (%) = **35.1761**  
     - RMSE = **10.5520**  
     - R = **0.8614**

5. **Submission Preparation**
   - Predictions exported to CSV in leaderboard-compatible format.  
   - File name: `Team_[Tectonic Divas].csv`.

---

## 📊 Results and Insights

- The **SVR model** provided smoother predictions across minerals and reduced overfitting compared to ensemble baselines.
- High correlation (R ≈ 0.86) indicates solid alignment between predicted and actual values.
- Demonstrated potential for extending similar workflows to **energy exploration**, **reservoir wettability analysis**, and **geofluid dynamics** research.

---

## 📁 Repository Structure

