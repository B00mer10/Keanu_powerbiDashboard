# Keanu Reeves — Filmography Analytics Dashboard

## Overview

This Power BI dashboard is a comprehensive analytical deep-dive into the filmography of Keanu Reeves. It covers financial performance, critical reception, audience ratings, and franchise breakdowns across his career. The dashboard combines financial metrics with film review scores to provide a multi-dimensional view of his body of work.

---

## Dashboard Pages

### 1. Home
The landing page featuring navigation buttons to all sections of the report, providing a clean entry point to the dashboard.

### 2. Financials
A financial performance overview of Keanu Reeves' films, covering:

- **Budget vs. Box Office** — Area chart comparing production budget against box office earnings by title
- **ROI Flow** — Sankey diagram visualizing return on investment flow across franchises
- **Budget by Title** — Bar chart ranking films by production budget
- **Box Office by Title** — Bar chart ranking films by total box office revenue
- **ROI by Title** — Bar chart showing return on investment per film
- **KPI Cards** — At-a-glance metrics for IMDb Rating, Box Office, ROI, and Budget

**Slicers:** Title, Sequel/Prequel status, Franchise order, Release Year, Director

### 3. Storytelling
Narrative-driven visualizations exploring the relationship between critical reception, audience opinion, and commercial performance:

- **Critic, Audience & ROI** — Combo chart overlaying Metacritic score, Rotten Tomatoes Critic score, RT Audience score, and ROI percentage by title
- **Box Office by Franchise** — Drill-Down Donut Chart breaking down box office share across franchises
- **IMDb & Box Office** — Line chart tracking IMDb rating alongside box office performance across titles
- **Metrics Pivot Table** — Tabular summary of Budget, IMDb, Metacritic, RT Critic, and RT Audience scores per film
- **Scrolling Title Ticker** — Animated scroller displaying film titles and release years

### 4. Classics
A film-by-film profile card view, allowing users to select individual titles and view a full snapshot of key metrics:

- IMDb Rating
- Metacritic Score
- Rotten Tomatoes Audience Score
- Box Office (USD millions)
- Budget (USD millions)
- Release Year
- Runtime (minutes)
- Genre
- Film poster display

---

## Data Fields

| Field | Description |
|---|---|
| Title | Film title |
| Release Year | Year of theatrical release |
| Director | Film director |
| Genre | Film genre classification |
| Franchise | Franchise the film belongs to (e.g. John Wick, The Matrix) |
| Franchise_Order | Chronological order within a franchise |
| Sequel_Prequel | Indicates whether the film is a sequel or prequel |
| Budget_MillionUSD | Production budget in USD millions |
| BoxOffice_MillionUSD | Worldwide box office gross in USD millions |
| ROI_Percent | Return on investment percentage |
| IMDb_Rating | IMDb user rating |
| Metacritic | Metacritic critic score |
| RT_Critic | Rotten Tomatoes critic score |
| RT_Audience | Rotten Tomatoes audience score |
| Runtime Mins | Film runtime in minutes |
| Poster | Film poster image URL |

---

## Custom Visuals Used

| Visual | Purpose |
|---|---|
| Sankey Diagram | ROI flow across franchises |
| Drill-Down Donut Chart (ZoomCharts) | Franchise box office share |
| Animated Bar Chart Race | Comparative ranking animation |
| Scroller | Scrolling film title ticker |
| Play Axis | Timeline animation slicer |
| Infographic Designer | Stylized metric display |
| Sunburst | Hierarchical data breakdown |
| Word Cloud | Frequency-based text visualization |
| Histogram | Distribution analysis |
| BCI Calendar | Calendar-based data view |

---

## How to Use

1. Open `KEANU.pbix` in Power BI Desktop
2. Start on the **Home** page and use the navigation buttons to move between sections
3. Use the slicers on the **Financials** page to filter by title, director, year, or franchise
4. On the **Classics** page, select a title from the slicer to view its individual film profile
5. Hover over chart elements for detailed tooltips

---

## Tools & Technologies

- **Power BI Desktop** — dashboard design and visualization
- **DAX** — calculated measures and KPI logic
- **Power Query (M)** — data transformation and preparation
- **Custom Visuals Marketplace** — extended visualization capabilities

---

## Data Sources

Film data sourced from publicly available databases including IMDb, Metacritic, and Rotten Tomatoes. Financial figures (budget and box office) sourced from publicly reported industry data.
