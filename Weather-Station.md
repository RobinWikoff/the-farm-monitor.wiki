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

    WIRE_I2C["I2C wiring\n4-pin: VCC·GND·SCL·SDA\nSCL=GPIO22 · SDA=GPIO21\n⬜ cable needed ~3m"]:::tbd
    RJ11B["2× SparkFun RJ11 Breakout · E6\nGPIO17/18 (wind) · GPIO19/20 (rain)\n🟡 1 in hand, need 2nd"]:::inhand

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

✅ = decided · ⬜ = TBD / not yet resolved

### Electronics / Wiring
- ✅ **RJ11 interface** — 2× SparkFun RJ11 Breakout boards (one per sensor: wind + rain). GPIO breakout through-holes connect to PowerFeather header pins. RJ11 sockets face out for sensor cables. **Note:** uxcell 6P6C jacks (E7) are not compatible with SparkFun PCB footprint — need to purchase SparkFun-compatible jacks for both boards. GPIO assignments: Wind=GPIO17(speed)/GPIO18(direction), Rain=GPIO19/GPIO20. VCC(3.3V) and GND shared between both boards.
- ✅ **I2C connection to BME280** — Module is GY-BME280 4-pin (VIN/GND/SCL/SDA). Plan: VIN→PowerFeather 3.3V, GND→GND, SCL→GPIO22, SDA→GPIO21. Wire with 4-wire I2C cable (E11, need to purchase — ~3m needed for pole run). Verify GPIO21/22 not in conflict with PowerFeather internal use before finalizing. Reference: [ESP32 + BME280 I2C example](https://zhillan-arf.medium.com/using-bme280-to-display-temperature-humidity-and-pressure-with-esp32-91333957c9e). In firmware: `Wire.begin(21, 22)` or `Wire1.begin(21, 22)`.
- ✅ **GPIO pin assignments** — Wind: GPIO17 (speed pulse, digital INPUT_PULLUP + interrupt), GPIO18 (direction, analog ADC or digital TBD). Rain: GPIO19 (reed switch pulse, INPUT_PULLUP + interrupt), GPIO20 (spare/ground). BME280 I2C: SDA=GPIO21, SCL=GPIO22. **Needs verification** against PowerFeather internal GPIO usage before wiring.
- ⬜ **Outdoor cable routing** — Cable types, lengths, conduit, and weatherproofing. Unknown until post placement is finalized and sensor heights decided.

### Physical Structure
- ✅ **Post placement** — South of house at **40.371800, -105.057964**. Decided 2026-07-27. Post not yet purchased or installed.
- ✅ **Solar panel orientation** — South-facing, **~40° tilt** (match latitude: 40.3718°N). Bracket/mount not yet sourced.
- ✅ **Main electronics enclosure selected** — [Adrinfly SA04-427H004 IP65 ABS Junction Box](https://www.homedepot.com/p/335201169) · 5.9"×3.9"×2.8" exterior, hinged cover, grid mounting plate included — components mount directly with standoffs. Picked up 2026-07-28; **measure actual plate dimensions before finalizing draw.io layout**.
- ⬜ **Enclosure internal layout** — draw.io layout file started at `docs/enclosure-layout.drawio`. Update plate boundary dimensions after measuring. Key decisions: component positions, cable gland sides, standoff hole locations. and cable management
- ⬜ **Enclosure internal layout** — Component positions and mounting not yet designed. All components have corner mounting holes. Likely 3D printed internal back plate. See Physical Layout diagram below.
- ✅ **BME280 housing STL** — Top candidate: [Thingiverse thing:3222082](https://www.thingiverse.com/thing:3222082/remixes) (Stevenson screen with arm bracket and cable management). Not yet printed.
- ⬜ **Anemometer mounting** — Height TBD (standard is ~10m; practical height depends on post). Must be clear of obstructions in all directions.
- ⬜ **Rain gauge placement** — Needs open sky directly above, clear of roof drip lines. Position TBD.
- ⬜ **Post and mounting hardware** — 4×4" post not yet purchased. Ground anchor/base, solar panel bracket, sensor arms not yet sourced.

### Data Integration
- ⬜ **JSON schema** for weather station payloads — not defined yet
- ⬜ **Transport protocol** — WiFi to Pi (HTTP/MQTT/WebSocket?) or BLE. Not decided.
- ⬜ **Farm Monitor data pipeline** — Entry point into Rust/Axum backend not designed.

## Physical Layout

Shows what lives inside the main enclosure and how external components connect to it. Internal component layout is not yet designed — positions shown are illustrative.

```mermaid
graph TB
    classDef tested fill:#22c55e,color:#000,stroke:#16a34a
    classDef inhand fill:#f59e0b,color:#000,stroke:#d97706
    classDef tbd fill:#94a3b8,color:#000,stroke:#64748b

    SOLAR_EXT["☀️ Solar Panel\n10W · 355×180mm\nSouth-facing · ~40° tilt\n🟢 in hand"]:::tested
    BME_EXT["🌡 BME280 in Stevenson Screen\n3D printed · ventilated\nThingiverse thing:3222082\n⬜ not yet printed"]:::tbd
    WIND_EXT["🌬 Anemometer\nWeatherStationSensorKit01\nRJ11 cable\n🟡 in hand"]:::inhand
    RAIN_EXT["🌧 Rain Gauge\nWeatherStationSensorKit01\nRJ11 cable\n🟡 in hand"]:::inhand

    subgraph ENCLOSURE ["Adrinfly SA04-427H004 (IP65 ABS)\n5.9×3.9×2.8in exterior · grid mounting plate\n⬜ not yet purchased · mounted on 4×4 post"]
        MCU_STACK["PowerFeather + ProtoWing\n(stacked · corner-mounted\nto internal back plate)\n🟢 tested"]:::tested
        LIPO_INT["LiPo Battery\n40mAh · JST-SH\n🟢 tested"]:::tested
        RJ11_INT["2× SparkFun RJ11 Breakout · E6\nGPIO17/18 (wind) · GPIO19/20 (rain)\n🟡 1 in hand, need 2nd"]:::inhand
        MCU_STACK --- LIPO_INT
    MCU_STACK -->|"GPIO17/18 (wind)\nGPIO19/20 (rain)"| RJ11_INT
    end

    SOLAR_EXT -->|"DC5521 cable\nvia cable gland → ProtoWing barrel jack"| MCU_STACK
    MCU_STACK -->|"I2C 4-wire\nSCL=GPIO22 · SDA=GPIO21\n⬜ cable ~3m needed"| BME_EXT
    RJ11_INT -->|"RJ11 · wind\n⬜ GPIO TBD"| WIND_EXT
    RJ11_INT -->|"RJ11 · rain\n⬜ GPIO TBD"| RAIN_EXT
```

## 3D Printing Setup

### Printer: Elegoo Centauri Carbon
- **Status:** At Storage office shop · belongs to Alex · not set up · Alex has used it previously
- **Build volume:** 256 × 256 × 256 mm
- **Max speed:** 500 mm/s (recommended 250 mm/s) · CoreXY
- **Supported filaments:** ABS, ASA, PETG, PLA, TPU, PC, PA, carbon/glass fiber reinforced
- **Filament diameter:** 1.75 mm
- **Enclosure:** Fully enclosed chamber — required for ABS/ASA warping prevention
- **Leveling:** 121-point auto-leveling

### Filament: Polymaker PolyLite ABS — White 1.75mm, 1kg
- **Status:** In hand · 1kg spool
- **Note:** ABS works for outdoor parts and prints well in an enclosed printer, but has some UV degradation over years. ASA would be the better long-term outdoor choice. ABS is what's available now — fine for initial prints.

### Setup Prerequisites (before first print)
- [ ] **Location confirmed:** Storage office shop
- [ ] **Environment:** AC / temperature-controlled space (ABS needs stable ~25°C+ ambient), stable non-vibrating table/surface, active ventilation exhausting ABS fumes to outside
- [ ] **Laptop:** User's Windows laptop with [Elegoo slicer software](https://www.elegoo.com/pages/download) downloaded and installed
- [ ] **Coordinate with Alex:** Setup walkthrough, printer configuration check

### Parts to Print

| Part | STL Source | Material | Status |
|------|------------|----------|--------|
| BME280 Stevenson screen housing | [Thingiverse thing:3222082](https://www.thingiverse.com/thing:3222082/remixes) (top candidate) | ABS (or ASA if sourced) | Not printed |
| Enclosure internal back plate / component mounts | Custom design — not yet started | ABS | Not designed |
| Additional parts | TBD as design progresses | — | — |

## Parts Inventory

Tracking all parts for the weather station build. Fill in prices as purchased.

> **Price Used** = prorated cost for partial packs. e.g. if you bought 10 jacks and need 2, Price Used = (2/10) × Price Paid.

### Electronics

| ID | Component | Source | Qty Bought | Qty Needed | Status | Unit Price Paid | Shipping Paid | Price Used | Notes |
|----|-----------|--------|:----------:|:----------:|--------|:--------------:|:------------:|:----------:|-------|
| E1 | PowerFeather ESP32-S3 | [powerfeather.dev](https://powerfeather.dev) | 1 | 1 | 🟢 tested | — | — | full price | |
| E2 | ProtoWing | [powerfeather.dev](https://powerfeather.dev) | 1 | 1 | 🟢 tested | — | — | full price | |
| E3 | PowerFeather Solar Panel 10W | [elecrow.com](https://www.elecrow.com/powerfeather-solar-panel.html) | 1 | 1 | 🟢 tested | — | — | full price | DC5521 center-pos, 12V MPP, 13.9V Voc |
| E4 | SparkFun LiPo 40mAh JST-SH | [sparkfun.com](https://www.sparkfun.com/polymer-lithium-ion-battery-40mah-jst-sh.html) | 1 | 1 | 🟢 tested | — | — | full price | JST-SH 2-pin |
| E5 | GY-BME280 4-pin I2C module | [Walmart (uxcell)](https://www.walmart.com/ip/19501971065) | 2 | 1 | 🟡 in hand | — | — | Price Paid ÷ 2 | 13×10.6mm, 5V input, 4P header pins incl. |
| E6 | SparkFun RJ11 Breakout | [sparkfun.com](https://www.sparkfun.com/sparkfun-rj11-breakout.html) | 1 | 2 | 🟡 in hand (1); need 2nd | — | — | full price ×2 | Need 2 boards — one per sensor (wind + rain). Must also purchase SparkFun-compatible 6P6C jacks (uxcell jacks not compatible with PCB footprint). |
| E7 | uxcell 6P6C RJ11 PCB jacks | [Amazon](https://www.amazon.com/dp/B01MAWM53V) | 10 | 0 | 🟡 in hand / not used | — | — | — | **Not compatible** with SparkFun RJ11 Breakout PCB footprint. Kept in inventory. Need to purchase SparkFun-compatible jacks instead. |
| E8 | WeatherStationSensorKit01 | — | 1 | 1 | 🟡 in hand | — | — | full price | Anemometer + rain gauge, RJ11 output |
| E9 | Male pin headers 2.54mm | — | — | 32 pins (2×16) | 🟡 in hand | — | — | prorated | For PowerFeather |
| E10 | Female socket headers 2.54mm | — | — | 32 pins (2×16) | 🟡 in hand | — | — | prorated | For ProtoWing |
| E11 | I2C cable 4-wire (VCC·GND·SCL·SDA) | TBD | 0 | 1 | ⬜ shopping list | — | — | — | ~3m / ~10ft needed — runs from PowerFeather inside enclosure → out bottom gland → up post → to BME280 arm. Standard STEMMA QT cables (100–500mm) too short. Options: 4-wire stranded wire cut to length + bare/Dupont ends, or Adafruit STEMMA QT pigtail extended. Length TBD — estimate after physical structure built. Jumper wires workable as temp solution. |

### 3D Printing

| ID | Component | Source | Qty Bought | Qty Needed | Status | Price Paid | Shipping Paid | Price Used | Notes |
|----|-----------|--------|:----------:|:----------:|--------|:----------:|:------------:|:----------:|-------|
| P1 | Elegoo Centauri Carbon printer | [us.elegoo.com](https://us.elegoo.com/products/centauri-carbon) | 1 | 1 | 🔵 Alex's | — | — | — | At Storage office, not set up |
| P2 | Polymaker PolyLite ABS White 1.75mm 1kg | [polymaker.com](https://shop.polymaker.com/products/polylite-abs) | 1 kg | TBD g | 🟡 in hand | — | — | (grams used ÷ 1000) × Price Paid | 1 full spool |

### Physical / Structural

| ID | Component | Source | Qty Bought | Qty Needed | Status | Price Paid | Shipping Paid | Price Used | Notes |
|----|-----------|--------|:----------:|:----------:|--------|:----------:|:------------:|:----------:|-------|
| S1 | Adrinfly SA04-427H004 IP65 ABS Junction Box | [Home Depot](https://www.homedepot.com/p/335201169) | 1 | 1 | ⬜ not purchased | — | — | full price | 5.9×3.9×2.8" exterior, hinged, grid mounting plate |
| S2 | 4×4" post | TBD | — | 1 | ⬜ not purchased | — | — | — | Mounting structure for all components |
| S3 | Solar panel tilt bracket (~40°) | TBD | — | 1 | ⬜ not sourced | — | — | — | South-facing, 40° tilt |
| S4 | Cable glands | TBD | — | TBD | ⬜ not sourced | — | — | prorated | Count + size TBD once wiring finalized |
| S5 | Post anchor / base hardware | TBD | — | 1 set | ⬜ not sourced | — | — | — | Ground mount for 4×4 post |

### Tools

| ID | Tool | Source | Qty Bought | Qty Needed | Status | Price Paid | Shipping Paid | Price Used | Notes |
|----|------|--------|:----------:|:----------:|--------|:----------:|:------------:|:----------:|-------|
| T1 | Soldering iron (fine-tip) | TBD | — | 1 | ⬜ shopping list | — | — | full price | For soldering 2.54mm through-hole headers onto PowerFeather (E1) and ProtoWing (E2). Fine tip / pencil tip recommended for small pitch. |
| T2 | Solder (rosin-core, thin gauge) | TBD | — | 1 spool | ⬜ shopping list | — | — | prorated | 63/37 or 60/40 rosin-core, ~0.6–0.8mm gauge. For through-hole header pins. Thin gauge gives better control on small pads. |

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
