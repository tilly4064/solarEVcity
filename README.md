# SolarEV Cities

A visual communication tool for exploring Australia’s postcode-level solar, electric vehicle (EV), and battery transition.

SolarEV Cities brings together postcode-level data on battery-electric vehicle registrations, rooftop solar photovoltaic (PV) installations, PV capacity, battery installations, battery capacity, and Australia’s top 50 cities. By making these datasets spatially accessible, the tool helps researchers, planners, policymakers, industry stakeholders, and the public explore the distribution of technologies that could support integrated urban energy and mobility systems.

**Live map:** https://tilly4064.github.io/solarEVcity/

**Data reference date:** 31 January 2026

Best viewed on desktop. Mobile access is supported, although screen space is limited by the interactive map controls and information panels.

---

## What it does

SolarEV Cities brings multiple postcode-level datasets onto one interactive map, allowing users to explore the spatial distribution of rooftop solar, electric vehicles, and household batteries across Australia.

The map is designed around the **SolarEV Cities** concept: urban energy and mobility systems in which rooftop PV, EV batteries, household batteries, smart charging, and bidirectional charging technologies, including vehicle-to-home (V2H) and vehicle-to-grid (V2G), are integrated rather than treated as separate systems.

### Map layers

One postcode choropleth layer is displayed at a time, while the city overlay can be combined with any selected layer.

| Layer | What it shows |
|---|---|
| **Top 50 cities** | Light-purple proportional circles representing Australia's largest cities and towns by population. |
| **EV registrations** | Battery-electric vehicle (BEV) registrations by postcode as of 31 January 2026. |
| **PV installations** | Cumulative small-scale solar PV installation counts by postcode up to 31 January 2026. |
| **PV capacity** | Cumulative rated small-scale solar PV capacity by postcode, displayed using a light-blue to dark-blue colour scale. |
| **Battery installations** | Recorded small-scale battery installations by postcode between 1 July 2025 and 31 January 2026. |
| **Battery capacity** | Recorded usable battery storage capacity by postcode between 1 July 2025 and 31 January 2026. |

### Tools and interface

- **Homepage / landing screen** — introduces the SolarEV Cities concept before opening the map.
- **About the concept** — explains the integration of rooftop solar, EVs, household batteries, and V2H/V2G technologies.
- **Layer sidebar** — switches between postcode-level indicators and the independent city overlay.
- **Summary dashboard** — displays aggregate EV registrations, PV installations, PV capacity, battery installations, and battery capacity.
- **Draggable postcode popup** — displays local technology adoption and capacity figures.
- **City popup** — displays population and ranking information.
- **Numeric legends** — provide layer-specific value ranges and colour classifications.
- **Collapsible interface** — provides a map-focused layout with floating information panels.

---

## Data sources

The datasets are pre-processed, aggregated by postcode, and embedded directly into the web application for static deployment.

| Layer / variable | Source | Reference period |
|---|---|---|
| Postcode boundaries | Australian Bureau of Statistics (ABS), Australian Statistical Geography Standard, Postal Areas 2021 | 2021 |
| EV registrations | Australian Automobile Association (AAA), EV Index, based on BITRE registration data | 31 January 2026 |
| PV installations | Clean Energy Regulator (CER), small-scale solar installation postcode data | Up to 31 January 2026 |
| PV capacity | Clean Energy Regulator (CER), small-scale solar capacity postcode data | Up to 31 January 2026 |
| Battery installations | Clean Energy Regulator (CER), small-scale battery installation postcode data | 1 July 2025 – 31 January 2026 |
| Battery capacity | Clean Energy Regulator (CER), small-scale usable battery capacity postcode data | 1 July 2025 – 31 January 2026 |
| Top 50 cities | .id / ABS Significant Urban Area population ranking | As supplied in the underlying dataset |
| Basemap | CARTO Positron / OpenStreetMap contributors | Online basemap |

### Official data providers

- Australian Automobile Association (AAA): https://www.aaa.asn.au/research-data/electric-vehicle/
- Clean Energy Regulator (CER): https://cer.gov.au/markets/reports-and-data/small-scale-installation-postcode-data
- Australian Bureau of Statistics (ABS): https://www.abs.gov.au/
- Bureau of Infrastructure and Transport Research Economics (BITRE): https://www.bitre.gov.au/

### Current dataset summary

The following aggregates represent the postcode areas included in the web map.

| Indicator | Value |
|---|---:|
| Registered battery-electric vehicles | 355,764 |
| Small-scale solar PV installations | 4,332,086 |
| Rated solar PV capacity | 28.59 GW |
| Recorded battery installations | 236,268 |
| Recorded usable battery capacity | 5.862 GWh |

Battery figures reflect the reporting period beginning on 1 July 2025 and should not be interpreted as Australia's total installed household battery stock.

---

## Technology stack

- **MapLibre GL JS** — interactive geospatial rendering.
- **Vanilla JavaScript** — application logic without additional frameworks.
- **HTML and CSS** — application structure and responsive interface.
- **GeoJSON** — postcode geometries and associated technology attributes.
- **GitHub Pages** — static web application hosting.
- **CARTO and OpenStreetMap** — basemap services.

The application requires no dedicated backend, npm dependencies, or build process. It can be deployed through GitHub Pages, Netlify, Cloudflare Pages, or other static hosting services.

---

## Interpretation

SolarEV Cities does **not** imply that the displayed postcode areas already operate as integrated SolarEV systems.

Instead, the map provides a spatial overview of the existing technology stock that could support future integration:

- Rooftop solar PV generation infrastructure.
- Battery-electric vehicles as potential mobile energy storage.
- Household and other small-scale stationary battery installations.
- Distributed solar generation and energy storage capacity.
- Spatial concentration of technologies across Australian urban areas.

Realising the SolarEV Cities concept requires additional technological, regulatory, economic, and institutional conditions, including:

- V2H/V2G-compatible electric vehicles.
- Bidirectional charging infrastructure.
- Smart charging and energy management systems.
- Suitable electricity tariffs and market arrangements.
- Distribution network capacity and grid coordination.
- Policy coordination across energy, transport, housing, and urban planning.
- Equitable access for renters, apartment residents, and lower-income households.

The application provides an evidence base for exploring the spatial distribution of these technologies and informing further research, infrastructure planning, and policy development.

---

## Limitations

- Postcode-level aggregation does not capture household-level technology ownership, behaviour, or co-location.
- EV registrations do not indicate whether vehicles support bidirectional charging.
- Installation counts do not necessarily represent the number of currently operational systems.
- Installed PV and battery capacities do not indicate actual electricity generation, charging, discharging, or consumption.
- Battery data covers recorded installations from 1 July 2025 and excludes earlier installations.
- Small-scale PV data does not represent Australia's entire installed solar generation capacity.
- Absolute technology counts are influenced by postcode population, geographical size, and dwelling numbers.
- The map does not measure actual energy self-sufficiency, self-consumption, V2H operation, V2G export, or grid impacts.
- City markers use indicative city-centre locations and do not represent official urban boundaries.
- Differences in data availability, reporting periods, geographical coverage, and source methodologies may affect comparability.

This web map is a research communication and spatial visualisation tool, not a predictive or operational energy-system model.

---

## Architecture

- Postcode geometries and technology attributes are embedded as GeoJSON within `index.html`.
- Choropleth layers are controlled through MapLibre style expressions.
- One postcode choropleth is displayed at a time to maintain visual clarity.
- The Top 50 cities layer operates independently and can be combined with any postcode layer.
- Postcode and city information is displayed through interactive popups.
- Summary statistics are derived from the postcode-level datasets.
- All application logic and data processing required for map interaction are executed client-side.

### Repository structure

| File | Purpose |
|---|---|
| `index.html` | Complete web application, including HTML, CSS, JavaScript, and embedded geospatial data. |
| `README.md` | Project documentation, data sources, methodology, and limitations. |
| `poa_2021_aust_gda2020_solarel_story.geojson` | Original supporting postcode-level geospatial dataset. |

---

## Future development

Planned improvements include:

- Automated retrieval of monthly solar and battery datasets from the Clean Energy Regulator.
- Automated retrieval of updated EV registration datasets from AAA or BITRE, subject to data accessibility.
- Separation of application logic and geospatial datasets to improve maintainability.
- Scheduled data processing and deployment through GitHub Actions.
- Automated data validation, postcode matching, and reporting-date updates.
- Integration of V2H/V2G-compatible vehicle and bidirectional charging infrastructure data when available.
- Additional population-normalised and dwelling-normalised technology indicators.
- Improved mobile usability and application performance.

Data updates are currently performed manually. Automated data retrieval and scheduled deployment have not yet been implemented.

---

## Licence

Code released under the MIT licence unless otherwise specified. Data remains owned by its respective publishers. Consult each source dataset for applicable licensing, attribution, and reuse conditions.

---

## Acknowledgements

Built using publicly available data from the Australian Automobile Association, the Bureau of Infrastructure and Transport Research Economics, the Clean Energy Regulator, the Australian Bureau of Statistics, and .id.

Map rendering is provided by MapLibre GL JS. Basemap services are provided by CARTO and OpenStreetMap contributors.
