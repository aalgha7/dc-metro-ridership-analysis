# 🚇 DC Metrorail Ridership & Weather Analysis

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Quarto](https://img.shields.io/badge/Quarto-47525d?style=for-the-badge&logo=quarto&logoColor=white)
![Tidyverse](https://img.shields.io/badge/Tidyverse-white?style=for-the-badge&logo=tidyverse&logoColor=000)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

**A statistical study exploring how environmental factors and the COVID-19 pandemic influenced ridership patterns for the Washington Metropolitan Area Transit Authority (WMATA).**

This project analyzes over a decade of Metrorail data (2012–2023) alongside NOAA weather records to quantify the impact of rain, snow, and global health events on urban transit behavior.

---

## 📊 Key Insights

- **The Pandemic "Floor":** Identified a plummet in ridership to as low as 15,000 daily riders during 2020 lockdowns, with a recovery trajectory that suggests a permanent shift in commuting behavior due to Work-From-Home (WFH) policies.
- **Weather Sensitivity:** Found that snowfall has a significantly more aggressive negative impact on ridership than rainfall, with even minor accumulation causing steep declines in transit usage.
- **Event-Driven Outliers:** Successfully pinpointed and verified high-ridership outliers, including the **Washington Capitals Stanley Cup Parade** (Tuesday) and the **March for Our Lives** protest (Saturday).
- **Weekly Predictability:** Established that ridership typically peaks on Wednesdays and Thursdays, with consistent predictable dips on weekends.

---

## 🔬 Methodology

### Data Integration
The analysis combines two disparate datasets:
1.  **WMATA Ridership Portal:** Daily entries and exits (excluding holidays) for all Metrorail stations.
2.  **NOAA NOWData:** Daily precipitation, snowfall, and temperature records for the DC Metropolitan area.

### Tech Stack
- **R (Tidyverse):** Used for data cleaning, pivoting, and feature engineering.
- **ggplot2:** Used for creating faceted scatter plots, box plots, and time-series line charts.
- **Quarto:** Used to generate a self-contained, reproducible analytical report.
- **Lubridate:** Used for complex date manipulation and time-series alignment.

---

## 📁 Project Structure

```
dc-metro-ridership-analysis/
├── report.qmd          # Main Quarto analytical report (R code)
├── data_raw/           # Raw Excel files from WMATA and NOAA
├── figs/               # Rendered visualizations
├── report.Rproj        # R Project configuration
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- R (≥ 4.0)
- RStudio
- Required packages: `tidyverse`, `readxl`, `lubridate`, `ggplot2`, `here`

### Usage
1. Open `report.Rproj` in RStudio.
2. Open `report.qmd`.
3. Click **Render** to generate the full HTML report with code-folding and interactive tables.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 👤 Contributors
- **Abdullah Alghamdi** — [@aalgha7](https://github.com/aalgha7)
- **Ziqian Yang**
