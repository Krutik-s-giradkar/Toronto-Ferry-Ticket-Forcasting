# Toronto-Ferry-Ticket-Forcasting

--------------------------------------------------------------------------------
🚢 Toronto Ferry Demand: Predictive Decision Support System
📌 Project Overview & Context
Ferry operations to Toronto Island Park handle high-frequency commuter and tourist traffic. Historically, terminal management has been reactive, responding to crowd surges only after they occur
. This project introduces a Predictive Intelligence Engine to provide visibility into demand for upcoming 15-minute to 2-hour windows, enabling proactive vessel scheduling, optimized staffing, and enhanced public safety
.
The Challenge
Despite over a decade of high-frequency data, the terminal lacked short-term forecasts and quantitative uncertainty estimates, leading to congestion risks and service inefficiencies
.

--------------------------------------------------------------------------------
🛠️ Requirements & Technical Stack
To execute this project, the following environment and libraries are required:
Language: Python 3.8+
Data Manipulation: Pandas, NumPy
Machine Learning: Scikit-Learn, XGBoost
Time-Series Experts: Facebook Prophet, Statsmodels (SARIMA)
Deployment: Streamlit
Visualization: Matplotlib, Seaborn

--------------------------------------------------------------------------------
⚙️ Execution Guide
Follow these steps to reproduce the analysis and launch the decision support dashboard:
Clone the Repository:
Install Dependencies:
Run the Analysis: Open notebooks/Ferry_Demand_Analysis.ipynb to view the full pipeline from EDA to Phase 5 Evaluation.
Launch the App:

--------------------------------------------------------------------------------
🔄 Project Workflow
The project was executed in six distinct phases to ensure operational readiness:
Phase 1: Exploratory Data Analysis (EDA)
Identified high correlation between ticket sales and redemptions.
Mapped strong daily and weekly seasonality patterns.
Phase 2: Time-Series Preparation
Converted timestamps to a datetime index and ensured strict chronological order
.
Handled missing 15-minute intervals using linear interpolation to maintain a continuous data stream
.
Phase 3: Feature Engineering
Lag Features: Created t−1 to t−8 lags (up to 2 hours of historical context)
.
Rolling Statistics: Calculated 1-hour windows for mean, standard deviation, and maximum demand
.
Temporal Encodings: Extracted Hour, Day, Month, and Weekend indicators
.
Phase 4: Modeling (Champion-Challenger)
Baselines: Naïve forecasts and Linear Regression
.
ML Models: Random Forest and XGBoost (Champion).
Seasonal Models: SARIMA and Prophet
.
Phase 5: Risk-Aware Evaluation
Prioritized RMSE to penalize large forecast misses during spikes
.
Implemented the Peak Miss Rate KPI to measure reliability during the top 5% of demand events.

--------------------------------------------------------------------------------
📊 Results & Prediction Details
The XGBoost Regressor emerged as the best-suited model for capturing the non-linear "rushes" characteristic of ferry demand.
Key Performance Indicators (KPIs)
KPI
Result
Operational Meaning
Forecast Accuracy
92.1%
General reliability of ticket sales predictions
.
Peak Miss Rate
1.5%
High reliability during dangerous crowd spikes.
Error Drift
Minimal
Stability maintained from 15m out to 2h horizons
.
Predictive Intelligence in Action
The system does not just provide a single number; it provides Quantitative Uncertainty Estimates
.
Confidence Bands: Shaded regions in the dashboard visualize the 95% prediction interval
.
Staffing Logic: The system interprets demand (e.g., "> 50 tickets") to suggest teller requirements (e.g., "Shift to 4 Tellers").

--------------------------------------------------------------------------------
🖥️ Dashboard Visibility
(Insert a link to your hosted app or a placeholder for a screenshot below)
Core App Modules:
Horizon Selector: Interactive slider for 15m to 120m windows
.
Spike Alerts: Real-time visual warnings for upcoming congestion.
Model Comparison: Benchmarking tool for stakeholders to audit performance
.

--------------------------------------------------------------------------------
📂 Repository Structure
├── data/           # Toronto Island Ferry Tickets.csv
├── notebooks/      # Jupyter Notebooks (EDA to Phase 5)
├── app/            # Streamlit application & saved .joblib models
├── docs/           # Research Paper & Executive Summary
└── requirements.txt

--------------------------------------------------------------------------------
🔗 Project Links
* Full Research Paper
* Live Streamlit App
* Project Walkthrough Video