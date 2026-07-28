# Weather Station

## Purpose
Planning page for physical weather station design, assembly, weatherproofing, and integration into Farm Monitor.

Status: MCU + ProtoWing + solar panel assembled and tested. Next: sensor integration (BME280, wind/rain), physical design, and Pi data integration.

## Electronics Diagram

> **Legend:** 🟢 In hand + assembled/tested · 🟡 In hand, not yet integrated · 🔵 Existing infrastructure · ⬜ Design decision pending / not yet sourced

```mermaid
graph LR
    classDef tested fill:#22c55e,color:#000,stroke:#16a34a
    classDef inhand fill:#f59e0b,color:#000,stroke:#d97706
    classDef tbd fill:#94a3b8,color:#000,stroke:#64748b
    classDef infra fill:#3b82f6,color:#fff,stroke:#2563eb

    SOLAR["☀️ Solar Panel\n10W · 12V MPP\nDC5521 connector\n🟢 tested"]:::tested
    LIPO["🔋 LiPo Battery\n40mAh · JST-SH\n🟢 tested"]:::tested
    USB["💻 USB-C\n5V · dev/flash only\n🔵 infra"]:::infra

    PW["ProtoWing\nBarrel jack breakout\n1×16 headers × 2\n🟢 tested"]:::tested

    MCU["PowerFeather\nESP32-S3\nMPPT firmware\n🟢 tested"]:::tested

    BME["BME280\nTemp · Pressure · Humidity\nI2C · 3.3V\n🟡 in hand"]:::inhand
    WSKIT["Anemometer + Rain Gauge\nWeatherStationSensorKit01\nRJ11 output\n🟡 in hand"]:::inhand

    WIRE_I2C["I2C wiring\nSTEMMA QT or bare wire?\nSCL=GPIO36 · SDA=GPIO35\n⬜ TBD"]:::tbd
    RJ11B["RJ11 breakout / adapter\nGPIO pins TBD\n⬜ TBD"]:::tbd

    PI["Raspberry Pi\nFarm Monitor host\n🔵 existing infra"]:::infra

    SOLAR -->|"DC5521 cable\n~30cm included"| PW
    PW -->|"header pins · VDC pin\nmax 18V · 2A"| MCU
    LIPO -->|"JST-SH\nBATP/BATN"| MCU
    USB -.->|"dev/flash only"| MCU
    MCU -->|WIRE_I2C| BME
    MCU --> RJ11B
    RJ11B -->|"RJ11"| WSKIT
    MCU -.->|"WiFi 2.4GHz\nJSON · protocol TBD"| PI
```

## Open Design Items

These are areas where decisions have not been made yet. Tracked here for planning; do not assume defaults.

### Electronics / Wiring
- **I2C connection to BME280** — STEMMA QT 4-pin cable (plug-and-play if BME280 has QT connector) vs bare wire to header pins. BME280 breakout connector type not confirmed.
- **RJ11 interface strategy** — Need a way to break out the RJ11 signal wires to GPIO header pins. Options: RJ11 breakout board, cut cable and terminate to Dupont, custom connector. Not decided.
- **GPIO pin assignments** — Wind pulse and rain pulse GPIO pins on PowerFeather not yet assigned. Depend on RJ11 wiring strategy and any shared-pin conflicts.
- **Outdoor cable routing** — Cable types, lengths, and weatherproofing for runs from enclosure to sensors. Unknown until post placement and sensor positions are decided.

### Physical Structure
- **Post placement** — Final location (South vs East of house) not decided. Affects sun exposure for solar, sensor exposure, and cable run lengths.
- **Main electronics enclosure** — Sealed weatherproof enclosure for PowerFeather + ProtoWing + battery. Part not selected. Connector gland count and sizes unknown until wiring is finalized.
- **BME280 housing** — Must be ventilated (Stevenson screen style) to allow accurate ambient readings while protecting from direct rain and sun. Will be 3D printed. STL files not selected.
- **Solar panel mounting** — Bracket or arm off the post. Angle and orientation not decided.
- **Anemometer mounting height and clearance** — Standard recommendation is 10m; practical height TBD based on post and site.
- **Rain gauge placement** — Needs clear sky above, away from drip edges and overhangs.

### 3D Printing
- BME280 Stevenson screen housing — STL source not selected (custom design vs. existing community file)
- 3D printer availability and filament — status not confirmed
- Material choice for outdoor UV/weather exposure (PETG or ASA typical for outdoor prints)

### Data Integration
- **JSON schema** for weather station payloads — not defined yet
- **Transport protocol** — WiFi direct to Pi (HTTP/MQTT/WebSocket)? BLE? Not decided.
- **Farm Monitor data pipeline** — Where weather station data enters the Rust/Axum backend. Not designed yet.

## MCU Setup Log

### PowerFeather SDK Setup — 2026-07-23

**Goal:** Set up the PowerFeather ESP32-S3 microcontroller with the ESP-IDF toolchain and flash a minimal firmware to verify the hardware and toolchain are working.

**Environment:** Windows 11, ESP-IDF v5.5, PowerFeather-SDK 2.x

#### Steps Completed

1. **Installed ESP-IDF v5.5**
   - PowerFeather-SDK 2.x requires ESP-IDF v5.2–v5.5. ESP-IDF v6.x is not compatible.
   - Downloaded and ran the ESP-IDF Windows installer for v5.5 from the Espressif website.
   - Ran `install.bat` to set up the Python virtual environment for v5.5.
   - **Important:** Use `cmd.exe` (not PowerShell) to run `export.bat` — `.bat` files do not carry environment variables into PowerShell sessions.
   - Launch sequence for future sessions: open `cmd.exe` → run `C:\esp-idf-v5.5\export.bat` → navigate to project directory.

2. **Created project**
   - Ran `idf.py create-project "powerfeather_project"` from the ESP-IDF terminal.
   - Project created at `C:\Users\Robin\OneDrive\Desktop\powerfeather_project`.

3. **Renamed main source file**
   - Renamed `main\powerfeather_project.c` → `main\powerfeather_project.cpp` (PowerFeather-SDK requires C++).

4. **Edited `main\CMakeLists.txt`**
   - Changed `powerfeather_project.c` to `powerfeather_project.cpp` to match the rename.

5. **Replaced `main\powerfeather_project.cpp` with minimal firmware**
   ```cpp
   #include <PowerFeather.h>

   using namespace PowerFeather;

   extern "C" void app_main()
   {
       Board.init();
   }
   ```

6. **Added PowerFeather-SDK dependency**
   ```
   idf.py add-dependency "powerfeather/powerfeather-sdk^2.0.0"
   ```

7. **Set ESP32-S3 target and configured board revision**
   ```
   idf.py set-target esp32s3
   idf.py menuconfig
   ```
   - In menuconfig: `Component config → PowerFeather-SDK → ESP32-S3 PowerFeather board revision → ESP32-S3 PowerFeather V2`

8. **Built and flashed**
   ```
   idf.py build
   idf.py flash
   ```
   - Build succeeded. Firmware flashed successfully via USB-C.
   - Board booted (brief green LED on first boot), then idle — expected for minimal firmware.

#### Hardware State After Setup
- PowerFeather MCU flashed with minimal firmware.
- LiPo battery connected; board runs from battery when USB-C unplugged.
- No sensors connected yet.

---

### Solar Panel Setup via ProtoWing — 2026-07-23

**Goal:** Connect the PowerFeather Solar Panel to the MCU via the ProtoWing's barrel connector and update firmware to enable MPPT (maximum power point tracking).

**References:**
- [Using a Solar Panel](https://docs.powerfeather.dev/guides/use_solar_panel)
- [PowerFeather ProtoWing](https://docs.powerfeather.dev/hardware/protowing)
- [PowerFeather Solar Panel specs](https://docs.powerfeather.dev/hardware/solar_panel)

#### Solar Panel Specs (PowerFeather Solar Panel)

| Spec | Value |
|------|-------|
| Power | 10 W |
| Vmp (MPP voltage) | 12 V / 12000 mV |
| Voc (open circuit) | 13.9 V |
| Connector | Center-positive DC5521 (5.5 mm OD / 2.1 mm ID) |
| Dimensions | 355 × 180 × 18 mm |

> **Selection note:** Avoid "12 V" panels from generic suppliers — many have Voc ~21 V which exceeds the 18 V `VDC` limit and can permanently damage the board.

#### Physical Connection

1. **Stack the ProtoWing** onto the PowerFeather (wing connector aligns to the header pins).
2. **Plug the solar panel's DC5521 barrel connector** into the ProtoWing's barrel jack.
   - Center-positive; the ProtoWing routes center (+) → `VDC` and sleeve (−) → `GND`.
   - **No reverse polarity protection** — double-check polarity before connecting.
3. Verify: barrel connector seated fully, no exposed contacts.

#### Firmware Update

Add `setSupplyMaintainVoltage` after `Board.init()` to enable MPPT for the solar panel.

Updated `main/powerfeather_project.cpp`:

```cpp
#include <PowerFeather.h>

using namespace PowerFeather;

extern "C" void app_main()
{
    Board.init(40);    // 40 mAh battery (SparkFun Polymer Lithium Ion, JST-SH)
    Board.setSupplyMaintainVoltage(12000);  // MPP voltage for PowerFeather Solar Panel
}
```

> `init(40)` sets the battery capacity in mAh — match this to your actual cell.
> `setSupplyMaintainVoltage(12000)` tells the PMIC to maintain 12 V on `VDC`, enabling maximum power extraction from the panel.

#### Build and Re-flash

```
idf.py build
idf.py flash
```

#### Hardware State After Solar Setup
- ProtoWing stacked on PowerFeather (friction-fit headers; solder before field deployment).
- Solar panel connected via DC5521 barrel jack.
- Firmware flashed with MPPT voltage (12000 mV) and correct battery capacity (40 mAh).
- Confirmed: red CHG LED flashes in direct sunlight — battery charging from solar panel. ✓

#### Next Steps
- Add environmental sensors: BME280 via I2C for temperature/pressure/humidity.
- Add wind/rain sensors: anemometer + rain gauge via RJ11.
- Connect weather station to Raspberry Pi host for Farm Monitor data pipeline integration.
- Solder headers before field deployment.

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
