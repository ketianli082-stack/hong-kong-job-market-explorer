# Hong Kong Job Market Explorer

COMP7507 — Visualization and Visual Analytics | Group 5

## Project Overview

An interactive, bilingual web application for exploring Hong Kong's labour market and supporting evidence-informed career decisions. The project combines historical employment, unemployment, income, participation and vacancy statistics with interactive visual analytics.

[Open the live website](https://ketianli082-stack.github.io/hong-kong-job-market-explorer/)

## Main Features

- **Review:** Compare Mainland China and Hong Kong labour-market indicators, and explore gender differences in employment, participation and pay.
- **Explore:** Investigate unemployment, crisis recovery, employment structure, industry shares and occupational composition.
- **Find Your Fit:** Explore career preferences, industry income and working hours, employment trends and vacancy patterns.
- Interactive charts, linked selections, filters and English/Chinese language switching.

## Data Sources

The project uses official labour-market statistics and data extracted from the team's Tableau workbooks. The processed datasets are included in `data/` and `reference-markets/data/`. Coverage varies by indicator.

Selected Hong Kong Census and Statistics Department tables:

- [210-06305 — Employment by industry and sex](https://www.censtatd.gov.hk/en/web_table.html?id=210-06305)
- [210-06316 — Median monthly employment earnings by industry and sex](https://www.censtatd.gov.hk/en/web_table.html?id=210-06316)
- [210-06201 — Labour force participation rates by age and sex](https://www.censtatd.gov.hk/en/web_table.html?id=210-06201)

The embedded market-comparison module includes additional source and methodological notes. See [reference-markets/SOURCE.md](reference-markets/SOURCE.md).

## Project Structure

| File or directory | Purpose |
| --- | --- |
| `index.html`, `app.js` | Landing page, Review and Explore dashboards |
| `fit.html`, `fit.js` | Career exploration dashboard |
| `styles.css` | Shared styling |
| `i18n.js` | English/Chinese interface translations |
| `scatter-labels.js`, `markets-bridge.js` | Chart labels and embedded module integration |
| `data/` | Processed datasets |
| `assets/` | Visual resources |
| `reference-markets/` | Embedded market-comparison module and its dependencies |
| `.github/workflows/` | GitHub Pages deployment configuration |

## How to Run

No installation or build step is required. After downloading and extracting the project, open a terminal in the project root and run:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/) in a modern web browser. Use a local HTTP server rather than opening the HTML file directly, because the application loads local JSON data. An internet connection is optional for loading the external Google Fonts.

The original Tableau workbooks are not included in this repository; the processed web datasets are included.
