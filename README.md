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
| Battery capacity | Clean Energy Regulator (CER), small-scale usable battery capacity postcode data | 1 July 
