# AI-Powered Business Analytics Agents

A collection of AI-powered agents designed to automate business analytics, monitor performance, improve data quality, and generate actionable business insights.

The project includes three independent AI agents built with n8n, Google Sheets, JavaScript, and Large Language Models (LLMs).

## 1. KPI Business Analyst Agent

An AI-powered agent that automates business performance monitoring and KPI reporting.

**What it does:**
- Retrieves business data from Google Sheets.
- Automatically calculates key metrics: Conversion Rate, AOV, ROAS, Revenue, and Orders.
- Analyzes performance trends and identifies significant changes.
- Generates business insights and actionable recommendations.
- Checks data quality.
- Delivers automated reports to Telegram on a scheduled basis.

**Business Purpose:**

Helps business owners and marketing teams monitor performance, identify potential problems, and make data-driven decisions without manually preparing reports.

## 2. Data Quality Agent

An AI-powered agent that automatically monitors datasets and identifies data quality issues.

**What it does:**
- Retrieves customer data from Google Sheets.
- Detects missing values and duplicate records.
- Identifies invalid formats and inconsistent data.
- Checks data completeness and consistency.
- Calculates an overall data quality score.
- Uses AI to analyze detected issues and generate recommendations.
- Generates structured HTML reports and sends email notifications through Gmail.

**Business Purpose:**

Helps businesses maintain reliable and consistent data, detect potential problems early, and reduce manual data validation efforts.

## 3. Sales Analysis Agent

An AI-powered agent that automates sales performance analysis and generates business reports.

**What it does:**
- Retrieves sales data from Google Sheets.
- Calculates key sales metrics: Revenue, Profit, Orders, and Units Sold.
- Compares current and previous reporting periods.
- Calculates revenue, profit, and order growth.
- Identifies top-performing and declining products.
- Analyzes sales trends and highlights important business changes.
- Generates AI-powered insights and actionable recommendations.
- Delivers automated business reports.

**Business Purpose:**

Helps business owners and sales teams understand sales performance, identify growth opportunities, detect declining products, and make informed business decisions.

## Tools & Technologies

- **n8n** – workflow automation and agent orchestration.
- **Google Sheets** – business data source.
- **JavaScript** – data processing, calculations, and KPI logic.
- **LLMs (Groq / OpenAI API)** – AI-powered analysis and insight generation.
- **Telegram Bot API** – automated report delivery.
- **Gmail** – email notifications and report delivery.
- **HTML & CSS** – structured business report formatting.

## Project Architecture

Each agent follows an automated workflow:

Data Source → Data Processing → Business Logic & Calculations → AI Analysis → Report Generation → Automated Delivery

## Project Status

**Three working AI agent prototypes developed and tested.**

- KPI Business Analyst Agent – implemented and tested with automated Telegram reporting.
- Data Quality Agent – implemented and tested with automated data validation and email reporting.
- Sales Analysis Agent – implemented and tested with automated sales calculations, performance comparisons, and AI-generated insights.

## Project Goals

- Automate repetitive business analytics tasks.
- Reduce manual reporting efforts.
- Improve data quality and reliability.
- Transform raw business data into actionable insights.
- Demonstrate practical applications of AI in business analytics.
