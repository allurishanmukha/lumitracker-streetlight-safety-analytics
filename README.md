# LumiTracker — Enhancing Streetlight Performance & Public Safety

Capstone practicum project (BZAN 6361, University of Houston, Spring 2026) completed for the **City of Sugar Land**, evaluating whether streetlight performance relates to public safety outcomes and building a data-driven framework to prioritize maintenance.

## Team

Team 2: Lakshmi, Meghana, Nida, Shanmukha (me), and Sumanth.

**My contribution:** data cleaning and validation, exploratory and dashboard-focused analysis, and co-authoring the final report and stakeholder-ready dashboard. The spatial modeling framework (buffer analysis, risk ratio normalization, Poisson regression) was a team effort built collaboratively across all five members.

## Project Overview

The City of Sugar Land maintains 12,000+ streetlights at an annual operating cost exceeding $2M, historically managed reactively (complaint-driven, periodic manual inspection). This project builds on a prior phase that classified every fixture into a performance category (Dark / Dim / Normal / Bright) using LumiTracker mobile sensor data, and extends it by asking: **does lighting performance actually relate to safety outcomes, and how can that inform maintenance priorities?**

## Data & Methodology

Five datasets were unified into a single spatial system:
- LumiTracker brightness classifications (12,000+ fixtures)
- Geocoded crime incident records
- Fire-EMS emergency response records
- Tree canopy coverage (environmental obstruction)
- Crosswalk infrastructure data

Each streetlight was treated as the unit of analysis, with spatial buffers of 50/75/100 ft used to link nearby incidents to individual fixtures. The analytical framework included exploratory analysis, tree obstruction analysis, risk-ratio normalization (to correct for raw-count bias in high-activity areas), and Poisson regression modeling — validated for consistency across buffer distances, day/night time windows, and crime categories.

**Tools:** Power BI, ArcGIS Pro, GIS spatial joins, Excel.

## Key Findings

- Dimly lit corridors show elevated safety-incident exposure relative to their share of the network, particularly for vehicle and property crime — a candidate signal for maintenance prioritization.
- Bright corridors have the highest raw incident counts, but this reflects concentration in high-activity commercial zones rather than a direct effect of brightness.
- Roughly 45% of crimes occur at night, with violent offenses skewing more nighttime than other categories.
- Tree canopy obstruction is disproportionately associated with Dim and Dark lighting categories, suggesting vegetation trimming as a lighting-performance lever.
- Poorly lit pedestrian crossings show increased safety exposure.
- Overall: streetlight performance alone does not determine safety outcomes — incident patterns are shaped by broader urban activity, land use, and traffic volume — but integrating lighting with environmental and activity data still enables meaningfully better maintenance targeting than the status quo.

## Deliverable

An interactive Power BI dashboard that lets stakeholders filter by brightness category, distance/buffer, crime type, and day/night to identify underperforming fixtures, prioritize maintenance, and evaluate crosswalk safety — replacing the city's previous reactive, complaint-driven approach.

## Contents

- `LumiTracker_Final_Report.pdf` — full project report (methodology, findings, validation, limitations)
- `LumiTracker_Presentation.pptx` — stakeholder presentation deck
