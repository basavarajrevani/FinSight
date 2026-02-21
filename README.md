# PortfolioManager - FinSight Portfolio Manager

A comprehensive investment portfolio management application featuring a Spring Boot backend, a React-based frontend, and a Python-powered live price and risk analysis service.

## 🚀 Features

- **Portfolio Tracking**: Manage and track your stock, ETF, and crypto holdings.
- **Live Price Updates**: Real-time asset pricing via Yahoo Finance.
- **Risk Analysis**: Advanced portfolio risk scoring based on diversification and volatility.
- **Investment Insights**: Similar stock suggestions and historical price visualizations.
- **Reporting**: Export portfolio summaries to PDF.

## 🛠️ Tech Stack

- **Backend**: Java 17, Spring Boot 3.2.2, Spring Data JPA, MySQL.
- **Frontend**: React 18, Vite, Recharts, Axios, Tailwind CSS (via Vanilla CSS patterns).
- **Python Service**: Flask, yfinance, NumPy, Requests (hosted on port 8000).

## 📋 Prerequisites

- Java 17+
- Node.js 18+
- Python 3.9+
- MySQL Server

## ⚙️ Setup Instructions

### 1. Database Setup
Create a MySQL database named `portfolio_db`.

### 2. Backend (Spring Boot)
Navigate to the `PortfolioManager` directory:
```bash
cd PortfolioManager
# Set your database password as an environment variable
export DB_PASSWORD=your_password_here
./mvnw spring-boot:run
```

### 3. Frontend (React)
Navigate to the `frontend` directory:
```bash
cd frontend
npm install
npm run dev
```

### 4. Python Service (Live Prices)
Navigate to the `YahooLivePrice` directory:
```bash
cd YahooLivePrice
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
python app.py
```

## 🔐 Environment Variables

| Variable | Description |
| --- | --- |
| `DB_PASSWORD` | Your MySQL database root password |

## 📝 License

Distributed under the MIT License.
