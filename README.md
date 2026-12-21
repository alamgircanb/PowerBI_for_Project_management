# Power BI for Project Management

Power BI dashboards for project, program and portfolio management, by **Md Alamgir Hossain**, PMP, CSM, ITIL.

Each project sits in its own folder with its data, report file, screenshots and documentation.

**[View the full portfolio at pmport.ca](https://pmport.ca/portfolio)** · [About me](https://pmport.ca/about) · [LinkedIn](https://www.linkedin.com/in/alamgircanb)

## Projects

| Project | What it shows | Read more |
| --- | --- | --- |
| [PMO Portfolio Performance](PMO_Portfolio_Performance) | Messy PMO data cleaned in Power Query, a 15-table star schema, and earned value (CPI, SPI, EAC) across cost, schedule, risk and regions | [Case study](https://pmport.ca/portfolio/pmo-portfolio-performance-power-bi) |

[![PMO Portfolio Performance](PMO_Portfolio_Performance/images/page-1-portfolio-performance.png)](PMO_Portfolio_Performance)

## Explore this repo

| Where | What you get |
| --- | --- |
| [Wiki](https://github.com/alamgircanb/PowerBI_for_Project_management/wiki) | Page-by-page dashboard guide, earned value explained, data model diagram and how to open the report |
| [GitDiagram](https://gitdiagram.com/alamgircanb/PowerBI_for_Project_management) | Interactive diagram of the repo, generated automatically from its files |
| [Report PDF](PMO_Portfolio_Performance/report/PMO_Performance.pdf) | All three report pages, no Power BI needed |

## How the PMO project is built

```mermaid
flowchart LR
    A["Messy workbook<br/>14 raw sheets"] --> B["Power Query<br/>clean and reshape"]
    B --> C["Star schema<br/>5 facts, 10 dimensions"]
    C --> D["DAX measures<br/>CPI, SPI, EAC"]
    D --> E["Portfolio<br/>performance"]
    D --> F["Cost<br/>analysis"]
    D --> H["Schedule<br/>and regions"]
```

## Project map

The 28 projects in the PMO dashboard sit in six Saskatchewan cities. Select a marker to see its project count, SPI and CPI. Regina and Moose Jaw are close together, so zoom in to split them.

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {"type": "Feature", "properties": {"City": "Regina", "Projects": 4, "SPI": "1.00", "CPI": "0.99"}, "geometry": {"type": "Point", "coordinates": [-104.6189, 50.4452]}},
    {"type": "Feature", "properties": {"City": "Saskatoon", "Projects": 4, "SPI": "1.00", "CPI": "0.94"}, "geometry": {"type": "Point", "coordinates": [-106.67, 52.1332]}},
    {"type": "Feature", "properties": {"City": "Prince Albert", "Projects": 6, "SPI": "0.88", "CPI": "0.92"}, "geometry": {"type": "Point", "coordinates": [-105.7531, 53.2033]}},
    {"type": "Feature", "properties": {"City": "Moose Jaw", "Projects": 5, "SPI": "0.72", "CPI": "0.86"}, "geometry": {"type": "Point", "coordinates": [-105.5349, 50.3934]}},
    {"type": "Feature", "properties": {"City": "La Ronge", "Projects": 5, "SPI": "0.97", "CPI": "0.95"}, "geometry": {"type": "Point", "coordinates": [-105.2842, 55.1001]}},
    {"type": "Feature", "properties": {"City": "Swift Current", "Projects": 4, "SPI": "0.91", "CPI": "0.92"}, "geometry": {"type": "Point", "coordinates": [-107.7972, 50.2881]}}
  ]
}
```

Moose Jaw is furthest behind schedule (SPI 0.72). The [regional view](https://github.com/alamgircanb/PowerBI_for_Project_management/wiki/Regional-View) in the wiki has the figures for every city.

## Folder layout

Every project follows the same structure:

```
Project_Name/
├── README.md     Overview, findings, model and measures
├── data/         Source data
├── report/       Power BI Desktop file (.pbix)
├── images/       Page screenshots
└── docs/         Data model, cleaning steps, DAX measures
```

## About the data

Unless a project says otherwise, the data is fictional and built for practice. No real organization, person or vendor is shown.

## Author

**Md Alamgir Hossain**, PMP, CSM, ITIL · [pmport.ca](https://pmport.ca) · [LinkedIn](https://www.linkedin.com/in/alamgircanb)
