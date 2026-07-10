# Automated Report Generator

A Python tool that pulls data from multiple APIs, processes it, and generates a branded PDF report—fully automated with daily email delivery.

---

## 🚀 Features

- Pulls data from Salesforce, Google Analytics, and Stripe
- Processes data with Pandas
- Generates branded PDF reports
- Sends reports via email automatically
- Configurable via `config.json`
- Lightweight and extensible

---

## 🛠️ Tech Stack

- Python 3.9+
- Pandas
- ReportLab
- Requests
- smtplib

---

## 📦 Installation

```bash
git clone https://github.com/aspacv/automated-report-generator.git
cd automated-report-generator
pip install -r requirements.txt
