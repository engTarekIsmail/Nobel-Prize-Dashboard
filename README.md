# 🏆 Nobel Prize Dashboard

An interactive Excel dashboard analyzing Nobel Prize data from 1901 to present.

![Dashboard Preview](assets/dashboard-preview.png)

## 📊 Dashboard Overview

This Excel-based dashboard provides a comprehensive visual analysis of Nobel Prize awards, including:

- **Total Awards** — 1,000 prizes tracked
- **Nobel Laureates** — 992 individual/organization recipients
- **Top Category** — Medicine leads with 227 awards
- **Top Organization** — University of California
- **Top Country** — United States of America

## 📁 Project Structure

```
nobel-prize-dashboard/
│
├── 📊 Book1.xlsx                  # Main Excel dashboard file
├── 📄 README.md                   # Project documentation
├── 📋 data/
│   └── nobel_prizes_raw.csv       # Raw dataset used for the dashboard
├── 🖼️ assets/
│   └── dashboard-preview.png      # Screenshot of the dashboard
└── 📝 docs/
    └── data-dictionary.md         # Field descriptions and data sources
```

## 📈 Dashboard Features

### KPI Cards
| Metric | Value |
|--------|-------|
| Total Awards | 1,000 |
| Nobel Laureates | 992 |
| Top Category | Medicine |
| Top Organization | University of California |
| Top Country | United States of America |

### Charts & Visualizations

1. **Prizes Awarded per Category** — Bar chart comparing all 6 Nobel categories
2. **Top Countries** — Horizontal bar chart of awards by country
3. **Top 10 Awarding Institutions** — Bar chart of academic institutions
4. **Average Age at Award** — Line chart by category
5. **Trend Over Time** — Time-series of annual awards
6. **Nobel Prizes by Gender** — Pie chart (Male 91%, Female 6%, Organization 3%)

### Interactive Filters
- 🔘 **Category** — Filter by Chemistry, Economics, Literature, Medicine, Peace, Physics
- 🔘 **Gender** — Filter by Female, Male, Organization
- 🌍 **Country** — Filter by laureate's birth country

## 🗃️ Data Source

- **Primary Source:** [Nobel Prize Official API](https://nobelprize.org/about/developer-zone-2/)
- **Kaggle Dataset:** [Nobel Prize Winners Dataset](https://www.kaggle.com/datasets/nobelprizewinnersdata)
- **Coverage:** 1901 – 2023

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Microsoft Excel | Dashboard creation & visualization |
| Power Query | Data cleaning & transformation |
| Pivot Tables | Data aggregation |
| Slicers | Interactive filtering |

## 🚀 How to Use

1. **Download** `Book1.xlsx`
2. **Open** in Microsoft Excel 2016 or later (recommended)
3. **Enable macros** if prompted
4. Use the **slicers** on the left to filter by Category, Gender, or Country
5. The dashboard updates **automatically** with your selections

## 📌 Key Insights

- 🇺🇸 The **United States** dominates with **291** laureates — more than the next 9 countries combined
- 👨 **91%** of Nobel laureates are **male**; only **6%** female
- 🏥 **Medicine** has the most prizes (**227**), followed closely by **Physics** (**225**)
- 🎓 **University of California** leads all institutions with **36** laureates
- 📅 Average age at award ranges from **57** (Physics) to **67** (Economics)

## 🤝 Contributing

Feel free to fork this repo and enhance the dashboard:
- Add more recent data (2024 prizes)
- Translate filters to Arabic
- Add new visualizations (maps, network graphs)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---
*Created with ❤️ using Microsoft Excel*
