# Project Charter

## Project Name

Modern Financial Risk Analytics Lakehouse

---

## Project Overview

The Hope & Harlee Group is a fictional mid-sized retail bank that provides consumer lending products including credit cards, personal loans, auto loans, and mortgages.

The bank currently relies on manually assembled reports from multiple data sources to monitor consumer credit risk, customer complaints, and macroeconomic indicators. This process is slow, difficult to scale, and limits executive visibility into emerging portfolio risks.

The objective of this project is to design and implement a modern Databricks Lakehouse that centralizes financial risk data, standardizes reporting, improves data quality, and provides executive stakeholders with timely insights through Power BI dashboards.

---

## Business Problem

Risk analysts currently spend significant time gathering and reconciling data from multiple systems before producing reports.

As a result:

* Reporting cycles are slow
* Data quality issues are difficult to identify
* Executives receive delayed visibility into emerging risks
* Analysts spend more time preparing data than analyzing it

The organization requires a scalable analytics platform capable of integrating complaint data, economic indicators, and banking performance data into a single reporting environment.

---

## Business Users

The primary consumers of this solution include:

* Chief Risk Officer (CRO)
* Risk Management Teams
* Portfolio Managers
* Collections Managers
* Business Analysts
* Executive Leadership

---

## Business Questions

The platform should help answer the following questions:

* Which financial products show increasing signs of customer distress?
* Which geographic regions exhibit elevated risk indicators?
* How are macroeconomic conditions impacting consumer financial health?
* Which institutions are experiencing higher complaint concentrations?
* How can risk monitoring be improved through automated reporting?

---

## Success Metrics

Project success will be measured through the following outcomes:

* Automated daily reporting pipeline
* Single source of truth for risk analytics
* Standardized and validated reporting datasets
* Reduced manual reporting effort
* Improved visibility into emerging risk trends
* Executive-ready Power BI dashboard

---

## Data Sources

The project will integrate data from the following public sources:

### CFPB Consumer Complaint Database

Used to analyze consumer complaint trends across financial products and institutions.

### FFIEC Public Banking Data

Used to provide institution-level financial and regulatory reporting information.

### FRED Economic Indicators

Used to enrich risk analysis with macroeconomic measures such as unemployment, inflation, and interest rates.

---

## Technical Architecture

The solution will be implemented using a Medallion Architecture pattern.

### Bronze Layer

Raw source ingestion with source fidelity preserved.

### Silver Layer

Standardized, cleansed, and validated datasets.

### Gold Layer

Business-ready dimensional models optimized for analytics and reporting.

---

## Technology Stack

* Databricks
* PySpark
* Spark SQL
* Delta Lake
* Power BI
* Databricks Workflows
* Unity Catalog
* GitHub
* Python

---

## Key Engineering Objectives

This project is designed to demonstrate competency in:

* Data Lakehouse Architecture
* PySpark Data Engineering
* Delta Lake Optimization
* Spark SQL Development
* Data Quality Framework Design
* Dimensional Modeling
* Workflow Orchestration
* Performance Tuning
* Production-Ready Data Pipelines
* Business Intelligence Enablement

---

## Final Deliverables

* Architecture Diagram
* Databricks Bronze Layer
* Databricks Silver Layer
* Databricks Gold Layer
* Data Quality Framework
* Delta Lake Optimization Summary
* Databricks Workflow Orchestration
* Power BI Executive Dashboard
* GitHub Repository
* Portfolio Case Study
* Interview Readiness Documentation
