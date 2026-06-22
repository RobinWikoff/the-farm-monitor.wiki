# Weather Station

## Purpose
Planning page for physical weather station design, assembly, weatherproofing, and integration into Farm Monitor.

Status: Concept and planning stage.

## Weather Station Conceptual Model

### 1. What Do We Want?

1. On-site environmental data available in real time via a web browser app.
2. Data that is interpretable and useful for daily decisions, aligned to Farm Monitor concepts.

#### 1.1 Location / Experience
"On-site" means a sensor location that best represents lived experience around the house.

Current candidate placement:
- South of house
- East of house

Pending:
- Final placement decision after physical mounting and exposure checks.

#### 1.2 Target Environmental Data
Priority is data that we can measure reliably with available sensors and practical physical constraints.

Initial target set:
- Temperature
- Pressure
- Humidity
- Precipitation
- Wind speed
- Wind direction

### 2. How Do We Want It? (Physical Components + Constraints)

#### 2.1 Physical Sensors and Data Interfaces

| ID | Instrument | Data | Units | Notes | Source / Part | Physical Output |
|---|---|---|---|---|---|---|
| 2.102 | Thermometer | Temperature | °F (hourly + real-time) | Consider multiple locations later | BME280 | GPIO/I2C |
| 2.103 | Barometer | Pressure | hPa (preferred) or PSI | Confirm unit standard in UI | BME280 | GPIO/I2C |
| 2.104 | Humidity sensor | Relative humidity | % (hourly + real-time) | Pair with temp/pressure package | BME280 | GPIO/I2C |
| 2.105 | Rain gauge | Precipitation | inches/hour + daily total | Weather station external sensor | WeatherStationSensorKit01 | RJ11 |
| 2.106 | Anemometer + vane | Wind speed + direction | mph + 8-cardinal (or degrees) | Direction encoding to be confirmed | WeatherStationSensorKit01 | RJ11 |
| 2.107 | Microcontroller + power system | Sensor aggregation / transport | JSON payloads | Battery + solar support desired | PowerFeather MCU, ProtoWing, solar panel, LiPo | BLE / serial / JSON |
| 2.108 | Weather Dashboard UI | Metrics/charts | Farm Monitor units | Rust dashboard target integration | Farm Monitor | Web app |

#### 2.2 Physical Requirements

| ID | Requirement | Current Thinking | Open Questions |
|---|---|---|---|
| 2.202 | Waterproof casing for microcontroller/power components | Waterproof/sealed enclosure | Venting vs condensation control |
| 2.203 | Sensor exposure strategy | BME sensor needs airflow and radiation shielding | Stevenson-screen style shield design |
| 2.204 | Outdoor wiring and strain relief | Weather-resistant cable routing and fastening | Cable gland type and ingress protection target |
| 2.205 | Mounting and serviceability | Easy maintenance + battery access | Tooling and access intervals |

## Build and Test Workstreams

### A. Assembly
- Inventory all parts currently in hand.
- Build bench prototype with BME280 and MCU power stack.
- Integrate rain gauge and anemometer wiring.

### B. Electrical / Wiring
- Finalize wiring map for GPIO/I2C and RJ11 interfaces.
- Confirm voltage levels, pull-ups, and protection strategy.
- Define connector strategy for field service.

### C. Enclosure / Weatherproofing
- Select or design weatherproof enclosure for MCU + battery + regulator.
- Validate BME280 airflow exposure while protecting from direct rain/sun.
- Consider 3D printed components and collaboration for enclosure iteration.

### D. Data Integration
- Define JSON schema for weather-station outputs.
- Ingest into Farm Monitor data pipeline.
- Add chart/metric mappings for on-site data vs external forecast.

### E. Field Testing
- Dry-run bench test (24-48h).
- Outdoor pilot deployment.
- Validate drift, outages, battery behavior, and data quality.

## Decisions To Make Next
1. Pick exact installation location (South vs East of house).
2. Confirm unit standards (pressure hPa vs PSI, wind direction display style).
3. Choose enclosure strategy (off-the-shelf vs custom 3D print).
4. Finalize wiring standard for serviceability and weatherproofing.

## Related Tracking
- New planning issue in main repo for assembly/testing/weatherproofing execution.
- Existing infrastructure page: [[Hosting-Infrastructure]]
