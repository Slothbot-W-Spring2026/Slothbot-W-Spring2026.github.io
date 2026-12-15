Slothbot-W
```mermaid
graph TD
    Start([Wake Up / Power On]) --> ReleaseHold["Release GPIO Hold<br/>(gpio_hold_dis on Pin 10)"]
    
    ReleaseHold --> SetupPins["Setup Pins:<br/>- R_SENSOR = OFF<br/>- CHARGING = OFF<br/>- IMAX_OPTO = OFF<br/>- DRONE_FLY = HIGH (OFF)"]
    SetupPins --> Delay2s["Delay 2s"]
    
    %% SENSOR BOOT
    Delay2s --> SensorRelayON["Turn ON R_SENSOR (Pin 18)"]
    SensorRelayON --> Wait40s["Wait 40s for Sensor Stabilization"]
    Wait40s --> InitHW["setupHardware():<br/>- Init I2C (100kHz)<br/>- ToF XSHUT (GPIO 44) -> 0x30<br/>- Init BME, SHT, CCS, SGP, SCD40, INAs, GPS, IMU"]
    
    %% WIFI & CALC
    InitHW --> ConnectWiFi["connectWiFi():<br/>AP+STA Mode<br/>Block until eduroam connected"]
    ConnectWiFi --> InitTS["ThingSpeak.begin()"]
    
    InitTS --> ReadBatt["Read Battery Voltage (INA260)"]
    
    %% BATTERY & CHARGING LOCKOUT
    ReadBatt --> CheckV1{"Batt < 9.0V?"}
    CheckV1 -- Yes --> SetSleep2h["Sleep = 2 Hours<br/>Allow Charging = NO"]
    CheckV1 -- No --> CheckV2{"Batt < 10.0V?"}
    CheckV2 -- Yes --> SetSleep1h["Sleep = 1 Hour<br/>Allow Charging = NO"]
    CheckV2 -- No --> CheckV3{"Batt >= 11.0V?"}
    CheckV3 -- Yes --> SetSleep30m["Sleep = 30 Mins<br/>Allow Charging = YES"]
    CheckV3 -- No --> SetSleepDefault["Sleep = 1 Hour<br/>Allow Charging = YES"]
    
    %% MAIN LOOP
    SetSleep2h --> MainLoop
    SetSleep1h --> MainLoop
    SetSleep30m --> MainLoop
    SetSleepDefault --> MainLoop
    
    MainLoop["=== MAIN LOOP ==="] --> ReadSensors["readAllSensors()<br/>computeDerivedValues()<br/>uploadAll() (CH1-CH4)"]
    ReadSensors --> ReadToggles["Read Toggles:<br/>F8 (Manual, CH2)<br/>F6 (Charging, CH4)"]
    
    ReadToggles --> CheckF8{"Is CH2 F8 == 1?"}
    
    %% MANUAL MODE
    CheckF8 -- Yes --> ManualMode["runManualOverrideLoop()"]
    
    %% CHARGING MODE
    CheckF8 -- No --> ReReadF6
    ManualMode --> ReReadF6["Re-read CH4 F6"]
    
    ReReadF6 --> CheckF6{"Is CH4 F6 == 1?"}
    
    CheckF6 -- Yes --> CheckAllow{"Is allowCharging == true?"}
    CheckAllow -- Yes --> ChargeMode["runDroneChargingLoop()"]
    CheckAllow -- No --> IgnoreCharge["Print: Ignored. Batt < 10V"]
    
    CheckF6 -- No --> DeepSleep
    IgnoreCharge --> DeepSleep
    
    %% DEEP SLEEP
    ChargeMode --> DeepSleep["goToDeepSleep()"]
    DeepSleep --> SleepNow([Enter Deep Sleep])
    SleepNow -.->|Timer Wake Up| Start

    %% ==========================================
    %% SUB-LOOPS
    %% ==========================================
    
    subgraph Manual Mode Loop
        ManualMode --> WebStart["server.begin()<br/>Register all routes"]
        WebStart --> MWhile["while(true)"]
        MWhile --> HandleClient["server.handleClient()"]
        HandleClient --> MCheckTime{"Every 5s:<br/>Is F8 == 0?"}
        MCheckTime -- No --> MCheckTimeout{"App Timeout?<br/>(10 Mins)"}
        MCheckTimeout -- No --> MWhile
        MCheckTimeout -- Yes --> MExit
        MCheckTime -- Yes --> MExit["Exit Manual Loop:<br/>Stop Web Server<br/>Motors OFF<br/>Relays OFF"]
    end

    subgraph Charging Loop
        ChargeMode --> StartCharge["startChargingSequence():<br/>1. CHARGING Pin 17 = ON<br/>2. Wait 5s<br/>3. IMAX Opto (Pin 15) 3.5s / 2.5s / 0.6s"]
        StartCharge --> CWhile["while(true)"]
        CWhile --> CReadINA["Read Drone INA260 & Batt V"]
        CReadINA --> CCheckF6{"Every 5s:<br/>Is F6 == 0?"}
        CCheckF6 -- Yes --> CExit
        CCheckF6 -- No --> CCheckBatt{"Is Batt < 9.5V?"}
        CCheckBatt -- Yes --> CExit
        CCheckBatt -- No --> CCheckPower{"30s Elapsed AND<br/>Power < 3.0W?"}
        CCheckPower -- Yes --> CExit["Exit Charging:<br/>stopChargingSequence()<br/>Relays OFF, Status = 2"]
        CCheckPower -- No --> CCheckUpload{"30s Elapsed?"}
        CCheckUpload -- Yes --> CUpload["readAllSensors()<br/>uploadAll()"]
        CUpload --> CWhile
        CCheckUpload -- No --> CWhile
    end

```

### 2. Exact Channel Mapping Table

Copy and paste the **Exact UI Field Name** directly into your ThingSpeak Channel Settings.

| Channel | Field | Exact UI Field Name (ThingSpeak) | Code Variable | Description / Logic | Direction |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CH1** | **Field 1** | `SHT Temp` | `sht_temp` | Temperature (°C) | ESP32 ➡️ |
| **CH1** | **Field 2** | `SHT Humidity` | `sht_hum` | Humidity (%) | ESP32 ➡️ |
| **CH1** | **Field 3** | `BME Temp` | `bme_temp` | Temperature (°C) | ESP32 ➡️ |
| **CH1** | **Field 4** | `BME Humidity` | `bme_hum` | Humidity (%) | ESP32 ➡️ |
| **CH1** | **Field 5** | `BME Pressure` | `bme_press` | Pressure (hPa) | ESP32 ➡️ |
| **CH1** | **Field 6** | `BME Gas` | `bme_gas` | Gas Resistance (kΩ) | ESP32 ➡️ |
| **CH1** | **Field 7** | `Avg eCO2` | `avg_co2` | **Conditional Average**: (CCS811+SGP30+SCD40)/n<br/>*Default: 400 if all 0* | ESP32 ➡️ |
| **CH1** | **Field 8** | `Avg TVOC` | `avg_tvoc` | **Conditional Average**: (CCS811+SGP30+SCD40)/n<br/>*Default: 0 if all 0* | ESP32 ➡️ |
| | | | | | |
| **CH2** | **Field 1** | `Solar Voltage` | `solar_v` | Solar Voltage (V) | ESP32 ➡️ |
| **CH2** | **Field 2** | `Solar Current` | `solar_a` | Solar Current (A) | ESP32 ➡️ |
| **CH2** | **Field 3** | `Solar Power` | `solar_w` | Solar Power (W) | ESP32 ➡️ |
| **CH2** | **Field 4** | `Battery Voltage` | `batt_v` | Main Battery Voltage (V) | ESP32 ➡️ |
| **CH2** | **Field 5** | `Battery Current` | `batt_a` | Main Battery Current (A) | ESP32 ➡️ |
| **CH2** | **Field 6** | `Battery Power` | `batt_w` | Main Battery Power (W) | ESP32 ➡️ |
| **CH2** | **Field 7** | `Sleep Duration` | `sleepSec` | Calculated Sleep Duration (s) | ESP32 ➡️ |
| **CH2** | **Field 8** | `Deep Sleep Override` | `override` | 0 = OFF, 1 = ON (Enables Mix Mode) | Web ➡️ ESP |
| | | | | | |
| **CH3** | **Field 1** | `Lux` | `lux` | Ambient Light (Lux) | ESP32 ➡️ |
| **CH3** | **Field 2** | `Drone Voltage` | `drone_v` | Drone Charging Voltage (V) | INA260 0x45 ➡️ |
| **CH3** | **Field 3** | `Drone Current` | `drone_a` | Drone Charging Current (A) | INA260 0x45 ➡️ |
| **CH3** | **Field 4** | `Drone Power` | `drone_w` | Drone Charging Power (W) | INA260 0x45 ➡️ |
| **CH3** | **Field 5** | `GPS Latitude` | `gps_lat` | Latitude (Degrees) | ESP32 ➡️ |
| **CH3** | **Field 6** | `GPS Longitude` | `gps_lon` | Longitude (Degrees) | ESP32 ➡️ |
| **CH3** | **Field 7** | `Accel XYZ` | `accXYZ` | Packed String: `"X,Y,Z"` | ESP32 ➡️ |
| **CH3** | **Field 8** | `Drone Status` | `droneStatus` | 0=Idle, 1=Charging, 2=Full | ESP32 ➡️ |
| | | | | | |
| **CH4** | **Field 1** | *(Leave Blank)* | *(Empty)* | *(Empty)* | |
| **CH4** | **Field 2** | *(Leave Blank)* | *(Empty)* | *(Empty)* | |
| **CH4** | **Field 3** | `Motion Status` | `manualMode` | 1 = Mix Mode ON, 0 = Auto | ESP32 ➡️ |
| **CH4** | **Field 4** | `ToF Landed` | `tof_drone_landed`| **1 = Drone Landed**, 0 = Off platform | ESP32 ➡️ |
| **CH4** | **Field 5** | `Drone Fly Status`| `dronefly_status` | 0 = OFF, 1 = ON (Relay Status) | ESP32 ➡️ |
| **CH4** | **Field 6** | `Drone Charging` | *(Read by ESP)* | 0 = OFF, 1 = ON (Triggers iMAX B6) | Web/App ➡️ ESP |
| **CH4** | **Field 7** | `Ultrasonic Left` | `ultra_left` | Distance in meters | ESP32 ➡️ |
| **CH4** | **Field 8** | `Ultrasonic Right`| `ultra_right` | Distance in meters | ESP32 ➡️ |

```
```
Here is the complete list of Android App commands in a clean table format. 

*(Note: Ensure your Android phone is connected to the ESP32's Wi-Fi network (`Slothbot_W`). The base IP address is **`192.168.4.1`**)*

| Function | Action | HTTP GET Command | Expected Response |
| :--- | :--- | :--- | :--- |
| **Motor Control** | Move Forward | `http://192.168.4.1/control?State=F` | `OK` |
| | Move Backward | `http://192.168.4.1/control?State=B` | `OK` |
| | Stop Motors | `http://192.168.4.1/control?State=S` | `OK` |
| **Speed Control** | Set Speed (0 to 10) | `http://192.168.4.1/speed?State=5` *(Replace 5 with desired speed)* | `Speed set to 127` *(PWM value)* |
| **Drone Fly Relay** | Turn Drone ON (Pin 10) | `http://192.168.4.1/relay?State=Drone_ON` | `OK` |
| | Turn Drone OFF (Pin 10) | `http://192.168.4.1/relay?State=Drone_OFF` | `OK` |
| **Charging System** | Start Charging Sequence | `http://192.168.4.1/charging?State=Charging_R_ON` | `OK` |
| | Stop Charging | `http://192.168.4.1/charging?State=Charging_R_OFF` | `OK` |
| **Manual Mode** | Cancel 10-Min Timeout | `http://192.168.4.1/manual?State=1` | `OK` |
| | Start 10-Min Timeout | `http://192.168.4.1/manual?State=0` | `OK` |
| **Telemetry** | Get ToF Distance | `http://192.168.4.1/tof` | `{"distance": 125, "landed": 1}` |
| | Get System Status | `http://192.168.4.1/status` | `{"manual": 1, "charging": 1, "dronefly": 0, "tof": 125}` |


```
```
Manual Flow 
# SlothBot V4.2 — Complete Code Execution Flow

This document outlines the exact operational flow of `Slothbot_W_V4.2.ino`, from power-on wake-up to deep sleep, including the Manual App Override and iMAX B6 Charging sub-loops.

---

## 1. Boot & Hardware Initialization (`setup()`)

1. **Wake Up & Serial Init:**
   * Starts Serial at `115200` baud and waits `2 seconds`.
   * **GPIO Hold Release:** Calls `gpio_hold_dis(DRONE_FLY_PIN)` to release Pin 10 from its sleep state.
2. **Safe Pin Initialization (All Relays OFF):**
   * `R_SENSOR` (GPIO 18) = `LOW` (OFF)
   * `CHARGING_RELAY_PIN` (GPIO 17) = `LOW` (OFF)
   * `IMAX_BUTTON_PIN` (GPIO 15) = `LOW` (OFF)
   * `DRONE_FLY_PIN` (GPIO 10) = `HIGH` (OFF — active-low relay logic)
3. **Sensor Power-Up Sequence:**
   * Waits `2 seconds`.
   * Turns ON `R_SENSOR` (GPIO 18 = `HIGH`).
   * Waits **40 seconds** (prints `.` every second) for I2C sensors to stabilize.
4. **Hardware & Sensor Setup (`setupHardware()`):**
   * Initializes Motor Driver (`STBY = HIGH`, `PWMA/PWMB = 0`) and Ultrasonic pins.
   * Starts I2C bus on SDA=8, SCL=9 at `100 kHz`.
   * **ToF Address Reassignment (GPIO 44 XSHUT):**
     * Pulls `TOF_XSHUT` LOW, initializes TSL2591 Light sensor at `0x29`.
     * Pulls `TOF_XSHUT` HIGH, initializes VL53L4CD and reassigns it to `0x30` (`0x60` 8-bit). Sets `tofReady = true`.
   * Initializes remaining sensors: BME680 (`0x77`), SHT31 (`0x44`), CCS811, SGP30, INA260s (`0x40` Solar, `0x41` Battery, `0x45` Drone), GPS (`0x10`), ICM20948 (`0x69`), and SCD-40 (`0x62`) with periodic measurement.
5. **WiFi & ThingSpeak Connection (`connectWiFi()`):**
   * Sets WiFi mode to `AP+STA`.
   * Starts SoftAP `Slothbot_W` (Password: `12345678`).
   * Configures WPA2 Enterprise (`eduroam`) and blocks until STA connection succeeds.
   * Initializes ThingSpeak client.
6. **Battery Read & Sleep/Charging Lockout Calculation:**
   * Reads main battery voltage via INA260 (`0x41`):
     * `NaN` (error): Sleep `1 Hour`, Charging **Allowed**.
     * `< 9.0V`: Sleep `2 Hours`, Charging **Blocked**.
     * `< 10.0V`: Sleep `1 Hour`, Charging **Blocked**.
     * `>= 11.0V`: Sleep `30 Minutes`, Charging **Allowed**.
     * `10.0V – 10.9V`: Sleep `1 Hour`, Charging **Allowed**.

---

## 2. Main Loop (`loop()`)

1. **Initial Telemetry Cycle:**
   * Calls `readAllSensors()` (reads all sensors, ToF, Ultrasonic, GPS, IMU, INAs; skips drone INA if `isCharging`).
   * Calls `computeDerivedValues()` (conditional averaging for CO2/TVOC ignoring `0` values; defaults CO2 to `400`).
   * Calls `uploadAll()` to push data to **CH1, CH2, CH3, CH4** with `500ms` delays between channels.
2. **Read Dashboard Toggles:**
   * Reads `CH2 F8` (Manual Mode) and `CH4 F6` (Charging).
3. **Priority 1 — Manual Override Mode (`CH2 F8 == 1`):**
   * Calls `runManualOverrideLoop()`.
4. **Priority 2 — Charging Mode (`CH4 F6 == 1`):**
   * Re-reads `CH4 F6` after Manual Mode exits (or if it was never entered).
   * If `F6 == 1` and `allowCharging == true`, calls `runDroneChargingLoop()`.
   * If `allowCharging == false`, prints an ignore message and skips charging.
5. **Deep Sleep:**
   * Calls `goToDeepSleep(sleepDuration)`.

---

## 3. Manual Override Sub-Loop (`runManualOverrideLoop()`)

Triggered when **CH2 F8 == 1**:

1. Sets `manualMode = true`, `appManualState = true`.
2. Starts the WebServer and registers app endpoints:
   * `/control` (Motors: `F`, `B`, `S`)
   * `/speed` (PWM speed: `0–10`)
   * `/relay` (Drone Fly: `Drone_ON`, `Drone_OFF`)
   * `/charging` (iMAX: `Charging_R_ON`, `Charging_R_OFF`)
   * `/manual` (Timeout control: `1`, `0`)
   * `/tof` & `/status` (JSON telemetry)
3. **Continuous Loop:**
   * Calls `server.handleClient()` continuously for zero-latency app control.
   * **Every 5 seconds:** Reads `CH2 F8`. If `F8 == 0`, breaks out of Manual Mode.
   * **10-Minute App Timeout:** If the app sent `/manual?State=0`, a 10-minute countdown starts. If 10 minutes pass without `/manual?State=1`, breaks out.
4. **Exit Cleanup:**
   * Stops WebServer, stops motors (`PWMA/PWMB = 0`), sets `DRONE_FLY_PIN = HIGH`, turns OFF Charging Relay and Optocoupler, resets `isCharging = false`, `manualMode = false`.

---

## 4. Drone Charging Sub-Loop (`runDroneChargingLoop()`)

Triggered when **CH4 F6 == 1** and **`allowCharging == true`**:

1. **Start Sequence (`startChargingSequence()`):**
   * Turns ON Charging Relay (`GPIO 17 = HIGH`) and waits **5 seconds** for iMAX B6 boot.
   * Triggers PC817 Optocoupler (`GPIO 15`):
     * `HIGH` for `3.5s` (Hold Start/Enter)
     * `LOW` for `2.5s` (Battery check screen)
     * `HIGH` for `0.6s` (Confirm)
     * `LOW`
   * Sets `droneStatus = 1` and uploads **CH3 F8 = 1**.
2. **Monitoring Loop (`while(true)`):**
   * Polls every `500ms`:
     * Reads Drone V/A/W (INA260 `0x45`) and Main Battery V (INA260 `0x41`).
     * **Every 5 seconds:** Reads `CH4 F6`. If `0`, sets `droneStatus = 0` and breaks.
     * **Host Low-Battery Protection:** If `batt_v < 9.5V`, sets `droneStatus = 0` and breaks.
     * **Full Charge Detection:** After a `30-second` ramp-up grace period, if `drone_w < 3.0W`, sets `droneStatus = 2` (Full) and breaks.
     * **Every 30 seconds:** Calls `readAllSensors()`, `computeDerivedValues()`, `uploadAll()`.
3. **Stop Sequence (`stopChargingSequence()`):**
   * Turns OFF Charging Relay (`GPIO 17 = LOW`) and Optocoupler (`GPIO 15 = LOW`).
   * Sets `isCharging = false` and uploads final `droneStatus` to **CH3 F8**.

---

## 5. Deep Sleep Sequence (`goToDeepSleep()`)

1. Stops WebServer.
2. Disconnects WiFi and SoftAP.
3. Sets all outputs to safe OFF states:
   * `CHARGING_RELAY_PIN = LOW`
   * `IMAX_BUTTON_PIN = LOW`
   * `TOF_XSHUT = LOW`
   * `R_SENSOR = LOW` (cuts power to sensors)
4. **GPIO Hold on Drone Relay:**
   * Sets `DRONE_FLY_PIN = HIGH` (OFF) and calls `gpio_hold_en(DRONE_FLY_PIN)` so the drone does not accidentally power on during sleep.
5. Enables timer wake-up (`sleepDuration * 1,000,000 µs`) and enters Deep Sleep.
6. Upon timer expiry, wakes up and restarts from **Step 1**.
