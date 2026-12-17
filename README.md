# AI_Agents_Portfolio
nataweb/AI_Agents_Portfolio-README.md
# KPI Business Analyst Agent

An AI-powered agent that automates business performance monitoring and KPI reporting.

### What it does
- Retrieves business data from Google Sheets.
- Automatically calculates key metrics: Conversion Rate, AOV, ROAS, Revenue and Orders.
- Analyzes performance trends and identifies important changes.
- Generates concise business insights and actionable recommendations.
- Checks data quality.
- Delivers reports to Telegram automatically on a scheduled basis.

### Business Purpose
Helps business owners and marketing teams monitor performance, understand key metrics, identify potential problems and make data-driven decisions without manually preparing reports.

### Tools & Technologies
- **n8n** – workflow automation
- **Google Sheets** – data source
- **JavaScript** – KPI calculations and data processing
- **OpenAI API** – AI-powered analysis and reporting
- **Telegram Bot API** – automated report delivery

### Workflow
Google Sheets → Data Processing → KPI Calculations → AI Analysis → Telegram Report

### Project Status
Working prototype. Core workflow implemented and tested, with scheduled reporting configured.
