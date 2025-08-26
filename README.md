# Hotel Bar Inventory Forecasting (Simplified Version)  
**Author:** Rishit Kumar Ojha  
**Dataset:** Consumption Dataset - Dataset.csv  
**Objective:** Forecast item-level demand using simple statistical methods and recommend daily par levels to reduce stockouts and overstocking.

---

## 1. Business Context & Problem
The hotel chain’s bars frequently face **stockouts of high-demand items** and **overstocking of slow movers**, leading to higher costs and unhappy guests. The goal is to create a **lightweight forecasting and recommendation system** that can run daily on bar data to guide managers on how much to stock.

---

## 2. Assumptions
- **Daily demand** is taken from `Consumed (ml)` aggregated by Bar × Brand × Date.  
- **Lead time** is assumed to be **1 day** (orders placed today arrive next day).  
- **Target service level**: ~90% (implied in safety stock).  
- **Inventory balance** is taken from `Closing Balance (ml)`.  
- **Short-term fluctuations** are handled using rolling averages.  

---

## 3. Modeling Choices
- We use a **7-day moving average** for demand forecasting.  
  - Smooths out daily noise while capturing weekly seasonality.  
  - Simple, interpretable, robust with limited data.  
- Safety stock is based on **7-day rolling standard deviation**.  
- Avoided advanced ML (e.g., ARIMA, Prophet) to keep the solution easy to explain and deploy.

---

## 4. Inventory Logic
- **Par Level** = Forecast (7-day average) + Safety Stock (7-day rolling std).  
- **Replenishment Needed** = max(0, Par − Closing Balance).  
- Ensures enough stock to meet expected demand plus buffer for variability.

---

## 5. Simulation
We compared two simple policies over the historical data:
- **Baseline (reactive):** Reorder only after stockout; order quantity = difference from last stock.  
- **Proposed (proactive):** Maintain Par Level daily; replenish before stockout.  

We tracked **stockout days** and **average inventory** as key performance indicators.

---

## 6. Results (Executive Summary)
- The **moving average forecast** gave reasonable demand trends for most items.  
- The **proposed par policy** reduced simulated stockout days while keeping average inventory slightly higher than baseline.  
- Managers now get a clear **per-bar, per-brand recommendation table**: current stock, forecast, par level, and replenishment needed.

---

## 7. How This Runs in a Real Hotel
- Each night, sales/consumption data is aggregated from POS.  
- The system updates forecasts, par levels, and replenishment needs.  
- Managers can view results in a simple dashboard or CSV and adjust orders.  
- Over time, managers can tune the safety stock window (e.g., 7-day → 14-day).  

---

## 8. What to Improve Next
- Handle **special events/holidays** that cause demand spikes.  
- Allow **different lead times** per supplier/bar.  
- Incorporate **minimum order quantities** or supplier constraints.  
- Test alternative forecasting (ARIMA, ETS, Prophet) for longer horizons.  

---

## 9. Reproducibility
All code runs end-to-end on the provided CSV.  
Outputs include:  
- Forecasted demand  
- Recommended par levels  
- Simulation comparison (baseline vs proactive)  
- Exported recommendation tables  
