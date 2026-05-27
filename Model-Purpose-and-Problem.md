# Model Purpose and Problem

Archive status: Academic Archive (reference-only for current Rust parity work).

## Core Question 1: What problem is the model solving?
We at The Farm want to have information that is accurate and specific to our location and microclimate. We want to use this information to make decisions about farm management like "is the weather nice enough for the cats to be outdoor in their pen?"
Standard weather data solutions like weather.com do not show historical data, they are not for my precise location, and don't include options for custom thresholds, inferences, or alerts.
Without custom thresholds and inferences in this Farm Monitor, I cannot quickly determine if the weather outside is nice for the cats: if it is warm enough for the cats, the wind is not blowing too hard, and there is no rain or snow soon.

To answer these questions, we are using weather data from APIs as well as local sensor and locally collected data. We are also curious about The Farm and have some general "what is going on" data interests, like incorporating iNaturalist data in the future to see the biodiversity on The Farm, as Stewards of The Farm.

## Context
This section captures the operating context for the model, including the farm environment, stakeholders, data sources, and decision-making setting.

### The Farm Environment

 The Farm is a section of land over 12 acres in size, with dimensions of 1300 feet deep by 430 feet wide. The land is located at 3300 feet elevation, in Colorado, USA, in the bioregion High Plains. The neighboring lands are mostly agricultural, the road in front is an unpaved dirt road. The Farm residents include 4 or so humans and 4 cats living in a large house (CasAzul), a few travel trailer RVs with 1 or 2 humans, and 3 or so cows raised for meat. There are lots of land management goals and ongoing projects.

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

Maintenance note: keep this table synced with the app's active data-source logic and the in-app "About the Data Sources" section. Update this table only when providers, fields, or source roles change.

These are the planned/future data sources:

| Source | Type | Planned Use in App | Update Pattern |
|---|---|---|---|
| Local Weather Station | External API | Live current conditions that are accurate for The Farm's microclimate | Live/current + hourly refresh every ~5 minutes |
| Indoor Temperature Sensors | External API via Bridge | Live current indoor conditions compared to outdoor conditions: should user open or close windows or use a heater or air conditioner or fan? Or wear a sweater? | Live/current or updated every 5 minutes |
| iNaturalist | External API or ? | Flora and Fauna GIS and time catalog with information about trends or surprises and pest management | Daily or weekly? it depends on the data collection process and plan and need or use for data. |
| Kitty Cam | External API with bridge? | Which kitties are currently in the pen, how long have they been out? Are they wanting to come in? | Motion or event triggered recording so as needed or as triggered |
| Land Satalite Data | External API? not easy to set up | Soil Moisture and lots of other data not sure what would be useful and for why | Data timing is in 3 hour averages I think look back at notes too |

## Scope
This section defines who the model is for, what decisions it is meant to support, and what kinds of outputs are currently in scope for this project.

### Primary Users

The primary users are the human residents and stewards of The Farm, especially the people making day-to-day decisions about comfort, animal care, land management, and observation of changing conditions on the property. The main users at this stage are Robin and Alex, with the wider household as additional end users when the app provides useful information for shared decision making.

### Business Goal

The business goal of this project is to improve the consistency, timeliness, and usefulness of operational decisions on The Farm by turning scattered environmental data into a simple, readable, location-specific interface. The model should help users answer practical questions quickly, reduce guesswork, and support better choices about farm conditions and activities.

### In-Scope Outputs

The outputs currently in scope are weather-informed summaries, thresholds, comparisons, indicators, and other interface features that help users interpret conditions on The Farm. This includes outputs that support immediate decisions, provide context from recent or historical conditions, and suggest what is going on in a way that is useful for human judgment rather than replacing it.

## Out of Scope
This section defines what this project is not intended to do at the current stage, so expectations stay realistic and the model remains aligned with human oversight and approved requirements.

### Human Review Boundaries

This project is not intended to make fully autonomous decisions without human review. The model and app are meant to support human judgment by organizing information and surfacing useful patterns, not by replacing the people responsible for interpreting conditions and deciding what actions to take.

### Excluded Use Cases

Use cases that are not represented in approved requirements, documented project goals, or agreed future planning are out of scope for the current version of this work. New ideas may be explored later, but they should be evaluated and documented before they are treated as part of the model's intended purpose.

## Traceability
This section describes how requirements, implementation work, and documentation updates should stay connected so the project history remains understandable over time.

### Requirement Tracking

Each requirement should be linked to a GitHub issue so that the purpose, discussion, and acceptance of that requirement can be traced over time. Where possible, requirements should use a consistent naming or numbering approach so they can be referenced clearly across documentation and implementation discussions.

### Implementation Links

Implementation milestones should be linked to pull requests and commits so changes in the app or supporting documents can be traced back to the requirement or decision that motivated them. This helps show how the model evolved, what changed when, and what evidence supports the current state of the project.
