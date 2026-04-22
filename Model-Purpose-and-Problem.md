# Model Purpose and Problem

## Core Question 1: What problem is the model solving?
I want weather information that is specific to my location, includes the day's history, and tells me if my preset thresholds are met like "is it warm enough to wear shorts?". We want to make data-driven decisions about farm management, like "is the weather nice enough for the cats to be outside?"

To answer these questions, we are using weather data from APIs as well as local sensor and locally collected data. We are also curious about The Farm and have some general "what is going on" data interests, like incorporating iNaturalist data in the future to see the biodiversity on The Farm, as Stewards of The Farm.

## Context
This section captures the operating context for the model, including the farm environment, stakeholders, data sources, and decision-making setting.

### The Farm Environment

The Farm is a section of land nearly 12 acres in size, with dimensions of zzz feet deep by zzz feet wide. The land is located at 3300 feet elevation, in Colorado, USA, in the bioregion High Plains. The neighboring lands are mostly agricultural, the road in front is an unpaved dirt road. The Farm residents include 4 or so humans and 4 cats living in a large house (CasAzul), a few travel trailer RVs with 1 or 2 humans, and 3 or so cows raised for meat. There are lots of land management goals and ongoing projects.

### Stakeholders

The human farm residents are the stakeholders and stewards for decision making about the land in general. For this project, Robin is the developer, along with Alex's technical guidance. The end users include Robin and Alex and the other human residents. Feedback from end users are incorporated if possible into the next iteration of the end user application/interface, for example a resident wanted Actual temperature not just Feels Like so we added a toggle in the sidebar to switch between Feels Like and Actual temperature on all the charts and banners on the app. After a new version release, the developer often seeks feedback about the new interface, or just wants to tell people about it.

### Data Sources

Data sources include both external data streams such as Weather APIs and Landsat data, internal data streams like local weather station data and other local sensors, and data collection projects like flora and fauna cataloging. The easiest data to get is the Weather API data; it combines well and updates frequently. Local sensors require physical infrastructure installation and management that have thus far been too big of barriers/costs to get started on.

These are the current data sources being used:

| Source | Type | Current Use in App | Update Pattern |
|---|---|---|---|
| Visual Crossing Timeline API | External API | Live current conditions, hourly forecast, precipitation/humidity/snow fields, AQI/pollutants, and 5-year historical band | Live/current + hourly refresh every ~5 minutes; historical band refreshes daily |
| Open-Meteo Forecast API | External API | Wind source override (hourly/current wind speed, gust, direction) | Refreshed with app data fetch cycle; guarded by dev API budgets/cooldowns |
| Local sample weather payload | Internal/local fallback | Development sample mode and emergency fallback when live API data is unavailable | Static/local; used when explicitly requested or during outage fallback |

These are the planned/future data sources:

| Source | Type | Planned Use in App | Update Pattern |
|---|---|---|---|
| Local Weather Station | External API | Live current conditions that are accurate for The Farm's microclimate | Live/current + hourly refresh every ~5 minutes |
| Indoor Temperature Sensors | External API via Bridge | Live current indoor conditions compared to outdoor conditions: should user open or close windows or use a heater or air conditioner or fan? Or wear a sweater? | Live/current or updated every 5 minutes |
| iNaturalist | External API or ? | Flora and Fauna GIS and time catalog with information about trends or surprises and pest management | Daily or weekly? it depends on the data collection process and plan and need or use for data. |
| Kitty Cam | External API with bridge? | Which kitties are currently in the pen, how long have they been out? Are they wanting to come in? | Motion or event triggered recording so as needed or as triggered |
| Land Satalite Data | External API? not easy to set up | Soil Moisture and lots of other data not sure what would be useful and for why | Data timing is in 3 hour averages I think look back at notes too |

Maintenance note: keep this table synced with the app's active data-source logic and the in-app "About the Data Sources" section. Update this table only when providers, fields, or source roles change.

## Scope
- **Primary users:** farm operators and maintainers
- **Business goal:** improve consistency, timeliness, and quality of operational decisions
- **In-scope outputs:** model predictions, confidence indicators, and recommended follow-up actions

## Out of Scope
- Fully autonomous decision-making without human review
- Use cases not represented in approved requirements

## Traceability
- Link each requirement to a GitHub issue (e.g., `#REQ-xxx`)
- Link implementation milestones to pull requests and commits
