# ☀️ Solar Energy Analytics | Power BI

## 📌 Project Overview

I initiated this project to help my husband better understand and manage our household's solar energy system.

The main challenge was determining how much usable energy remained in our battery, how long it could power our household and whether solar production was sufficient to cover our daily electricity consumption.

To address these challenges, I developed a two-page Power BI dashboard that transforms raw energy readings into meaningful and actionable insights.

Unlike projects based on publicly available or simulated datasets, this project uses **real-world data collected directly from our own residential photovoltaic system through the Home Assistant REST API.**

## 🎯 Project Objectives

- Monitor solar energy production and household electricity consumption.
- Identify energy surpluses and deficits.
- Calculate remaining and usable battery energy.
- Estimate battery autonomy based on household consumption.
- Calculate the energy and time required to fully charge the battery.
- Analyse historical energy performance.
- Support energy planning through weather and solar production forecasts.

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query (M)
- DAX
- REST API
- JSON
- Home Assistant
- Data Modelling
- Data Visualisation

## ⚙️ Technical Implementation

- Connected Power BI to the Home Assistant REST API.
- Extracted real-world historical and current energy readings.
- Cleaned and transformed data using Power Query.
- Established table relationships and developed a data model.
- Created custom DAX measures for energy and battery performance.
- Implemented dynamic KPIs and conditional formatting.
- Developed interactive date filters.
- Integrated weather and solar production forecast information.
- Designed a user-friendly, two-page dashboard.

## 🔋 Dashboard 1 — Solar Energy & Battery Management

![Battery Management Dashboard](Battery.png)

This dashboard focuses on energy balance, battery performance and household energy availability.

### Key Metrics

- Solar production versus household consumption
- Energy variance (kWh and %)
- Battery state of charge (SOC)
- Remaining battery energy
- Usable battery energy
- Estimated battery autonomy
- Battery charging and discharging status
- Energy required to reach full charge
- Estimated time to full charge

Battery autonomy is calculated using the available battery energy, a 20% reserve threshold and average household electricity consumption.

Dynamic colour indicators provide immediate visual feedback on battery status.

## 🌤️ Dashboard 2 — Solar Production & Forecast

![Solar Production and Forecast](Forecast.png)

The second dashboard focuses on historical solar production, consumption patterns and future energy availability.

### Key Metrics

- Today's solar production
- Previous day's solar production
- Day-over-day percentage change
- Total recorded solar production
- Average daily production
- Maximum and minimum daily production
- Weather forecast
- Estimated solar production
- Expected sunshine hours
- Household consumption trends

## 📊 Key Analytical Insights

Based on the dashboard snapshot from 10 December 2026:

| Metric | Value |
|---|---:|
| Total solar production | 40.90 kWh |
| Total household consumption | 56.60 kWh |
| Energy deficit | 15.70 kWh |
| Energy variance | -27.74% |
| Maximum daily production | 8.20 kWh |
| Minimum daily production | 3.70 kWh |
| Battery state of charge | 44% |
| Remaining battery energy | 7.04 kWh |
| Usable battery energy | 3.84 kWh |
| Estimated battery autonomy | 10.53 hours |

During the selected reporting period, household electricity consumption exceeded solar energy production by 27.74% of total consumption.

The battery autonomy calculation provides a practical estimate of how long the household can operate using the available battery energy, supporting more informed decisions about electricity usage.

## 🧠 Skills Demonstrated

- Stakeholder Requirements Analysis
- Real-World Problem Solving
- API Integration
- ETL Processes
- Data Cleaning and Transformation
- Data Modelling
- Advanced DAX Calculations
- Time-Series Analysis
- KPI Development
- Conditional Formatting
- Data Storytelling
- Dashboard Design

## 🚀 Project Outcome

What began as a personal initiative to help my husband manage our household's energy consumption became an end-to-end data analytics project.

This project demonstrates my ability to identify a genuine user need, translate stakeholder requirements into analytical metrics and develop a practical, data-driven solution.

It also highlights how data analytics can extend beyond traditional business environments and provide tangible value in everyday life.

## 🔒 Data Privacy

The dashboard uses real residential energy data. Private API credentials, authentication tokens and connection details are not publicly shared.

Dashboard screenshots are provided for demonstration purposes.

## 👩‍💻 Author

**Elena Chirita**

Microsoft Certified: Power BI Data Analyst Associate (PL-300)

Junior Data Analyst | SQL | Power BI | Python | Excel
