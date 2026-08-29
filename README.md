# Analyzing Students' Mental Health Trends with SQL

## 📌 Executive Problem & Impact
Academic institutions frequently lack systematic, automated visibility into how demographic factors—such as an international student's length of stay (`stay`)—directly impact core psychological wellness trends. This project transforms unstructured student profiles into a structured relational analysis.

## 🛠️ The Production Stack
* **Language Environment:** SQL (PostgreSQL via DataCamp Datalab)
* **Core Mechanisms Deployed:** Multi-column aggregation, explicit numeric rounding (`ROUND`), conditional demographic isolating (`WHERE`), descending index sorting (`ORDER BY`)

## 📊 Relational View & Dataset Truths
The executed script successfully outputs a structured 9-tier view, exposing direct correlations between long-term residency and diagnostic shifts:

* **Long-Term Stay (10 Years):** 1 Student | Avg PHQ-9: 13.00 | Avg SCS: 32.00 | Avg ASISS: 50.00
* **Mid-Term Stay (5 Years):** 1 Student | Avg PHQ-9: 0.00 | Avg SCS: 34.00 | Avg ASISS: 91.00
* **Short-Term Stay (1 Year):** 95 Students | Avg PHQ-9: 7.48 | Avg SCS: 38.11 | Avg ASISS: 72.82
