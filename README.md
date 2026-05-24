# Asynchronous Arbitrage Data Pipeline Engine

## 📌 Project Overview
A high-performance, asynchronous data engineering pipeline built in Python to ingest, parse, and monitor real-time market data streams. The system uses non-blocking network requests to track line movements and detect multi-source inefficiencies instantly.

## 🛠️ Tech Stack
* **Core Logic:** Python 3.10+
* **Networking:** `asyncio` & `aiohttp` (Asynchronous Ingestion)
* **Data Processing:** `pandas` (Local normalization baseline)
* **Storage Layer:** Structured local database tracking logs

## 🚀 System Features
* **Zero Bottlenecking:** Multi-threaded parallel API polling to beat odds movements before lines sync.
* **Fault Tolerance:** Automated try-catch handling loops mapping connection drops without crashing the core pipe.
* **Production Ready:** Pre-configured setup scripts for immediate deployment.

## 💻 Local Quickstart
```bash
# Clone the repository
git clone [https://github.com/obaageng-byte/arbitrage-data-pipeline.git](https://github.com/obaageng-byte/arbitrage-data-pipeline.git)

# Enter the working directory
cd arbitrage-data-pipeline

# Install required asynchronous dependencies
pip install -r requirements.txt

# Execute the parallel scanner
python scanner.py
