Slothbot-W
```mermaid
graph TD
    Start([Wake Up / Power On]) --> Setup["Setup Hardware:<br/>- Relays OFF<br/>- Init I2C, Motors, Ultrasonic"]
    Setup --> Wait5["Wait 5 Seconds"]
    Wait5 --> SensorRelayON["Turn ON Sensor Relay<br/>(R_ON = LOW)"]
    SensorRelayON --> Wait40["Wait 40 Seconds for Sensor Stabilization"]
    Wait40 --> InitSensors["Initialize All Sensors<br/>(ToF XSHUT 44 -> Assign 0x30)"]
    
    %% STRICT SENSOR CHECK
    InitSensors --> CheckSensors{"Are ALL sensors<br/>initialized?"}
    CheckSensors -- No --> NoSensors["Print [ERROR]<br/>DO NOT SLEEP<br/>Halt for Debugging"] 
    NoSensors --> Halt([Wait Forever])
    
    %% WIFI
    CheckSensors -- Yes --> ConnectWiFi["Connect WiFi & Init ThingSpeak"]
    ConnectWiFi --> ReadBatt["Read Battery Voltage"]
    
    %% NEW SLEEP CALCULATION LOGIC
    ReadBatt --> CheckV1{"Batt < 9.0V?"}
    CheckV1 -- Yes --> SetSleep2h["Set Sleep Duration = 2 Hours"]
    CheckV1 -- No --> CheckV2{"Batt < 10.0V?"}
    CheckV2 -- Yes --> SetSleep1h["Set Sleep Duration = 1 Hour"]
    CheckV2 -- No --> CheckV3{"Batt > 11.0V?"}
    CheckV3 -- Yes --> SetSleep30m["Set Sleep Duration = 30 Mins"]
    CheckV3 -- No --> SetSleepDefault["Set Sleep Duration = 1 Hour"]
    
    %% CONVERGE TO INITIAL UPLOAD
    SetSleep2h --> InitialUpload
    SetSleep1h --> InitialUpload
    SetSleep30m --> InitialUpload
    SetSleepDefault --> InitialUpload
    
    %% INITIAL UPLOAD (Happens every wake cycle)
    InitialUpload["📡 Read All Sensors & Upload<br/>(CH1, CH2, CH3, CH4)<br/>NO PRE-FILLING WITH 0s"] --> ReadToggles
    
    %% MAIN LOOP TOGGLES
    ReadToggles["Read Cloud Toggles:<br/>CH2 F8 (Manual)<br/>CH4 F6 (Charging)"] --> CheckF8{"Is CH2 F8 == 1?"}
    
    %% MANUAL MODE
    CheckF8 -- Yes --> ManInit["Set WiFi AP+STA Mode<br/>Start WebServer"]
    ManInit --> ManLoop["Continuous Loop (No Delay):<br/>Handle App Commands"]
    
    ManLoop --> AppCommands["App Routes:<br/>- /control (Motors)<br/>- /speed (0-10)<br/>- /relay (Drone_ON=HIGH, Drone_OFF=LOW)<br/>- /charging (Charging_R_ON=LOW, Charging_R_OFF=HIGH)<br/>- /manual (1 or 0)<br/>- /tof, /status"]
    
    %% AP CHARGING SEQUENCE
    AppCommands --> AppChargeCheck{"App sent<br/>Charging_R_ON?"}
    AppChargeCheck -- Yes --> AppChargeSeq["1. Charging Relay = LOW (ON)<br/>2. Wait 2s<br/>3. Opto Sequence (Pin 19)<br/>4. Update CH3 F8 = 1"]
    AppChargeSeq --> ManLoop
    
    AppChargeCheck -- No --> ManExit{"Is F8 == 0 (Dashboard) OR<br/>(App OFF AND 10 Mins Passed)?"}
    ManExit -- No --> ManLoop
    ManExit -- Yes --> DeepSleep
    
    %% CHARGING MODE (Dashboard Trigger)
    CheckF8 -- No --> CheckF6{"Is CH4 F6 == 1?"}
    
    CheckF6 -- Yes --> ChargeInit["Charging Relay = LOW (ON)<br/>Wait 2s"]
    ChargeInit --> OptoSeq["Opto Sequence (Pin 19):<br/>Hold 3s -> Wait 2.5s -> Press 0.5s"]
    OptoSeq --> ChargeLoop["Charging Loop:<br/>Read INA260 (0x45)"]
    
    ChargeLoop --> CheckStop{"Power < 3.0W?<br/>OR F6 == 0?"}
    CheckStop -- Yes --> ChargeShutdown["Relays = HIGH (OFF)<br/>Update CH3 F8 = 2 (Full)"]
    ChargeShutdown --> DeepSleep
    
    CheckStop -- No --> UploadCharge["📡 Every 30s:<br/>Upload CH3 & CH4"]
    UploadCharge --> ChargeLoop
    
    %% NORMAL OPERATION
    CheckF6 -- No --> DeepSleep
    
    %% DEEP SLEEP
    DeepSleep["Deep Sleep Sequence:<br/>- WiFi Off<br/>- Sensor Relay = HIGH (OFF)<br/>- Enter Deep Sleep for Calculated Duration"] --> SleepNow([esp_deep_sleep_start])
    SleepNow -.->|Timer Wake Up| Start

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
The Complete Sequence of Flow Of Code 

1. Wake 
2. Set up hardware and initialize pins (Set all relays OFF)
3. Wait 2 seconds (To prevent the deep sleep Bug)
4. Turn On Sensor Relay
5. Wait 40 Seconds for Sensor Stabilization
6. Initialize All Sensors: <br/>- ToF (0x30)<br/>- SCD40, BME, SHT, etc.
7. Connect WiFi (Set AP+STA Mode<br/>Block until eduroam connected)
8. Read Battery Voltage 
    If Batt < 9 V, then sleep for 2 Hours && No Drone Charging
    If Batt < 10V, then Sleep for 1 Hour && No Drone Charging
    If Batt >= 11V, Then Sleep for 30 Minutes
    Else, sleep for 1 hour
9. Read All Sensors & Upload (CH1, CH2, CH3, CH4)
10. Read Cloud Toggles: CH2 F8 (Manual Mode), CH4 F6 (Charging), CH4 F2 (Autonomous Drone Flying and Charfing)
    10.1 If CH2 F8 (Manual Mode) is 1, 
       Then start the web server, Handle App Commands (/control (Motors), /speed (0-10), /relay   
                (Drone_ON=HIGH, Drone_OFF=LOW). Stay Awake, No Deep Sleep.
   10.2  If CH4 F6 (Charging) is 1, then run the Drone Charging Sequence() Function.
       and upload all channels every 30s. Stay Awake, No Deep Sleep. AND if SlothBot power is less 
       than 3W, then Stop Charging and go to sleep
    10.3 If CH4 F2 (Autonomous Drone FC) is 1 from the Dashboard,
        Then, Step 1) start by reading the ToF distance. 
                           If Tof_Dist is in the range of 10 mm to 37 mm, then The Drone is on the platform;
                           else, it's flying
                  Step 2) Relay Turn Drone_ON; wait for a 3-minute delay only.
                  Step 3) After the delay, in a loop, continuously read ToF data. 
                               If ToF data is continuously in the range of 10mm to 37 mm, the Drone has 
                               landed; turn off the drone relay (Drone_OFF)
                  Step 4) Check Drone Voltage. If lower than 9V, then start drone charging 
                               Sequence() Function, and upload all channels every 30s. delay 5s
                  Step 5) If SlothBot power is less than 3W, then Stop Charging and go to sleep
   NOTE: In Autonomous Drone FC mode, thedrone fliess and checks for charging if needed every 2 hours. or every if Sleep = 30 minutes Drone FC Sequence Every 4th Wake, if sleep = 1 hour every 2nd Wake, and else Don't Fly Battery is low.
 BOTH Slothbot and Drone Deep Sleep.
10.4 Update all Channels Accordingly.
11. Deep Sleep Sequence:
- WiFi Off
- Sensor Relay = HIGH (OFF)
- Enter Deep Sleep for Calculated Duration


first Draw the Flow chart for this
