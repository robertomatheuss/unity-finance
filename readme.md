# WealthTrack Central

A comprehensive Full-Stack Personal Finance and Investment Manager.

## 🚀 Overview
WealthTrack Central is designed to consolidate monthly expenses and investment portfolios (Crypto, B3, and Global Markets). It uses **Unitized Accounting (Cota)** to track real-time profitability without distortion from new capital injections.

## 🛠 Tech Stack
- **Backend:** Java 17, Spring Boot 3, PostgreSQL.
- **Frontend:** Angular 16+, Tailwind CSS/PrimeNG.
- **External APIs:** Brapi (B3), CoinGecko (Crypto), Alpha Vantage (Global).

## 📁 Structure
- `/backend`: Spring Boot REST API.
- `/frontend`: Angular SPA.

## 📈 Key Logic: Unitized Accounting
Unlike average price tracking, this system treats the portfolio as a mutual fund. New deposits purchase "units" at the current market price, preserving historical performance metrics.