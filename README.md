# PolovniAutomobiliDealHunter

## Project Overview
This project is an end-to-end Data Science solution designed to identify **undervalued vehicles** on the used car market. Unlike simple price aggregators, this system uses **Machine Learning** to estimate the "fair market value" of a vehicle and highlights high-ROI (Return on Investment) opportunities.

The system scrapes real-time data, processes unstructured text using NLP techniques to find hidden features (like "S-Line" or "Quattro"), and uses a **Random Forest Regressor** to predict prices.

## Tech Stack
* **Language:** Python 3.13
* **Data Collection:** Selenium WebDriver
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (Random Forest)
* **Database:** SQLite
* **Visualization:** Matplotlib, Seaborn

## Project Structure
```text
used-car-deal-hunter/
│
├── main.py            # Selenium Scraper (Extracts data & stores to DB)
├── backend.py         # Database management (SQLite wrapper)
├── deal_hunter.py     # Data Cleaning, NLP, ML Model & Analysis
├── automobili.db      # SQLite Database containing raw data
├── top_deals.csv      # Output file with identified "Best Buys"
├── requirements.txt   # Python dependencies
└── README.md          # Project documentation
