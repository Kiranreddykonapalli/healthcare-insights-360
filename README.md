# Healthcare Insights 360 🏥

A 4-page interactive Power BI dashboard analyzing 512,000+ Medicare claims across 52,000+ Florida providers using real CMS government data.

## Live Dashboard
[View on Power BI Service](https://app.powerbi.com/groups/me/reports/cd1b5b5d-ce4a-4b8e-a9df-db696f14d270/fe9d90e6480d6396d5a8?experience=power-bi)

## Screenshots

### Landing Page
![Landing Page](screenshots/01_landing_page.png)

### Executive Overview
![Executive Overview](screenshots/02_executive_overview.png)

### Provider Analysis
![Provider Analysis](screenshots/03_provider_analysis.png)

### Service Analysis
![Service Analysis](screenshots/04_service_analysis.png)

## Dashboard Pages
- Overview - Landing page with key stats and insights
- Executive Overview - 5 KPI cards, payments by provider type, place of service breakdown
- Provider Analysis - Interactive slicer, styled table sorted by top earners, city-level chart
- Service Analysis - Most billed services, drug vs non-drug breakdown, highest paid procedures

## Key Insights
- Jacksonville leads Florida in Medicare payments
- 96.7% of Medicare services are non-drug
- Diagnostic Radiology is the #1 Medicare payment category in FL
- Implantable neurostimulators have the highest avg payment (~/service)
- 62% of services occur in Office/Non-Facility settings

## Tech Stack
- Python + Pandas - ETL pipeline, subsetting 3GB CMS dataset
- Power Query - Data cleaning and transformation
- Power BI Desktop - Dashboard development
- DAX - 5 custom measures
- Star Schema - 1 fact table + 3 dimension tables
- CMS Open Data - Real government Medicare dataset 2023

## Data Source
CMS Medicare Physician and Other Practitioners by Provider and Service
- 512,000+ Florida records subset from 10M+ national dataset
- 52,855 unique providers
- 3,045 unique medical services
- 20 provider specialty types

## Built By
Kiran Kumar Reddy Konapalli
M.S. Data Science and Analytics, Florida Atlantic University
