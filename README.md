Slothbot-W
```mermaid
graph TD
    Start([Wake Up / Power On]) --> Setup["Setup Hardware:<br/>Relays, Motors, Ultrasonic, Serial"]
    Setup --> Wait5["Wait 5 Seconds"]
    Wait5 --> SensorRelayON["Turn ON Sensor Relay"]
    SensorRelayON --> Wait40["Wait 40 Seconds for Sensor Stabilization"]
    
    Wait40 --> ConnectWiFi["Connect to WiFi STA & Init ThingSpeak"]
    ConnectWiFi --> CalcSleep["Read Main Battery Voltage & Calculate Sleep Duration"]
    CalcSleep --> InitSensors["Initialize All Sensors"]
    
    InitSensors --> ReadSensors["Read All Sensors & Compute Values<br/>ESP32 Conditional Averaging:<br/>If CCS811=0 -> use SGP30<br/>If SGP30=0 -> use CCS811<br/>Else (A+B)/2"]
    ReadSensors --> UploadAll["Upload Normal Telemetry:<br/>1. Upload CH1 -> Wait 500ms<br/>2. Upload CH2 -> Wait 500ms<br/>3. Upload CH3 -> Wait 500ms<br/>4. Upload CH4"]
    
    UploadAll --> ReadToggles["Read Toggles:<br/>CH4 F6 - Manual Charging<br/>CH2 F8 - Deep Sleep Override"]
    
    ReadToggles --> CheckCharge{"Is CH4 F6 == 1?<br/>(Manual Charging)"}
    
    %% CHARGING LOOP
    CheckCharge -- Yes --> ChargeInit["Turn ON Charging Relay & Init UART2<br/>Read Initial Drone Battery Voltage"]
    ChargeInit --> CheckBattV{"Is Drone Voltage < 10.0V?"}
    
    CheckBattV -- Yes --> SetLow["Set DPS5005: 12.0V / 1.0A"]
    CheckBattV -- No  --> SetHigh["Set DPS5005: 12.0V / 1.5A"]
    
    SetLow --> EnableOutput["Enable DPS5005 Output (ONOFF=1)<br/>Update CH3 F8 = 1 (Charging) - ESP32 Only"]
    SetHigh --> EnableOutput
    
    EnableOutput --> ChargeLoop["Enter DPS5005 Charging Loop:<br/>Read Modbus V/A/W Telemetry"]
    ChargeLoop --> ChargeWait["Wait 30 Seconds"]
    ChargeWait --> ChargeUpload["Upload CH3 & CH4"]
    ChargeUpload --> ChargeExit{"Done / Fault / Full?<br/>OR CH4 F6 == 0?"}
    
    ChargeExit -- No --> ChargeLoop
    ChargeExit -- Yes --> ChargeShutdown["Shutdown DPS5005 & Relay<br/>Update CH3 F8 = 0 (Idle), 2 (Full), or 3 (Error)"]
    
    %% MANUAL OVERRIDE LOOP
    CheckCharge -- No --> CheckManual{"Is CH2 F8 == 1?<br/>(Deep Sleep Override)"}
    ChargeShutdown --> CheckManual
    
    CheckManual -- Yes --> ManualInit["Set WiFi AP+STA Mode<br/>Start WebServer for Android App<br/>Set dronefly Relay to OFF (Default)"]
    ManualInit --> ManualLoop["Enter Manual Override Loop:<br/>- Handle Android App Web Requests<br/>- Receive 'dronefly' command from App<br/>- Turn ON/OFF Pin 10 Relay<br/>- Update CH4 F5 (Drone Fly Status)"]
    ManualLoop --> ManualWait["Wait 2 Seconds"]
    ManualWait --> ManualExit{"Is CH2 F8 == 0?"}
    ManualExit -- No --> ManualLoop
    
    %% DEEP SLEEP
    CheckManual -- No --> DeepSleep["Deep Sleep Sequence:<br/>- Disconnect WiFi<br/>- Turn OFF Sensor Relay"]
    ManualExit -- Yes --> DeepSleep
    
    DeepSleep --> SleepNow([Enter Deep Sleep based on Battery V])
    SleepNow -- Wake Up via Timer --> Start

```

2. Text-Based Flowchart (For clarity)
Wake Up / Power On

Setup: Initialize Relays, Motors, Ultrasonic, Serial.

Sensor Power-up: Wait 5s -> Turn ON Sensor Relay -> Wait 40s for stabilization.

Connectivity: Connect to WiFi (STA) & Init ThingSpeak.

Power Check: Read Main Battery Voltage -> Calculate Sleep Duration.

Init Sensors: Initialize all I2C/UART sensors.

Read Sensors: Read all sensors.

ESP32 Logic: Calculate CO2/TVOC average. If one is 0, use the other. If both > 0, use (A+B)/2.

Upload Telemetry (Normal):

Upload CH1 -> wait 500ms -> Upload CH2 -> wait 500ms -> Upload CH3 (Accel packed as "X,Y,Z") -> wait 500ms -> Upload CH4.

Read Toggles: Read CH4 F6 (Manual Charging) and CH2 F8 (Deep Sleep Override).

Check Charging (CH4 F6):

If YES:

Turn ON Charging Relay & Init UART2.

Read initial Drone Battery Voltage via Modbus.

If Voltage < 10.0V: Set DPS5005 to 12.0V / 1.0A.

If Voltage >= 10.0V: Set DPS5005 to 12.0V / 1.5A.

Enable Output (ONOFF=1). Update CH3 F8 = 1 (Charging). (ESP32 only)

Enter Charging Loop: Read V/A/W via Modbus. Every 30s, Upload CH3 & CH4.

Check: Is charging done/fault/full? OR CH4 F6 == 0?

If NO: Loop back to read telemetry.

If YES: Shutdown DPS5005, Turn OFF Relay. Update CH3 F8 = 0, 2, or 3. Proceed to Check Manual.

If NO: Proceed to Check Manual.

Check Manual Override (CH2 F8):

If YES:

Set WiFi to AP+STA Mode.

Start WebServer for Android App.

Default dronefly relay (Pin 10) to OFF.

Enter Manual Loop:

Handle Web Clients (Android App).

If App sends /dronefly?State=1, turn ON Pin 10. Update CH4 F5 = 1.

If App sends /dronefly?State=0, turn OFF Pin 10. Update CH4 F5 = 0.

Check: Is CH2 F8 == 0?

If NO: Loop.

If YES: Proceed to Deep Sleep.

If NO: Proceed to Deep Sleep.

Deep Sleep:

Disconnect WiFi.

Turn OFF Sensor Relay.

Enter Deep Sleep based on calculated duration.

Wake Up: Timer triggers -> Go to Step 1.

```
```
Complete ThingSpeak Channel Settings Table
Channel	Field	Exact UI Field Name (Type this in ThingSpeak)	Variable Name (in Code)	Description / Format	Source / Direction
CH1	Field 1	SHT Temp	sht_temp	Temperature (°C)	SHT31 ➡️ ESP32
CH1	Field 2	SHT Humidity	sht_hum	Humidity (%)	SHT31 ➡️ ESP32
CH1	Field 3	BME Temp	bme_temp	Temperature (°C)	BME680 ➡️ ESP32
CH1	Field 4	BME Humidity	bme_hum	Humidity (%)	BME680 ➡️ ESP32
CH1	Field 5	BME Pressure	bme_press	Pressure (hPa)	BME680 ➡️ ESP32
CH1	Field 6	BME Gas	bme_gas	Gas Resistance (kΩ)	BME680 ➡️ ESP32
CH1	Field 7	Avg eCO2	avg_co2	eCO₂ (ppm). ESP32 Logic: (A+B)/2*	Averaged ➡️ ESP32
CH1	Field 8	Avg TVOC	avg_tvoc	TVOC (ppb). ESP32 Logic: (A+B)/2*	Averaged ➡️ ESP32
CH2	Field 1	Solar Voltage	solar_v	Solar Voltage (V)	INA260 #1 ➡️ ESP32
CH2	Field 2	Solar Current	solar_a	Solar Current (A)	INA260 #1 ➡️ ESP32
CH2	Field 3	Solar Power	solar_w	Solar Power (W)	INA260 #1 ➡️ ESP32
CH2	Field 4	Battery Voltage	batt_v	Main Battery Voltage (V)	INA260 #2 ➡️ ESP32
CH2	Field 5	Battery Current	batt_a	Main Battery Current (A)	INA260 #2 ➡️ ESP32
CH2	Field 6	Battery Power	batt_w	Main Battery Power (W)	INA260 #2 ➡️ ESP32
CH2	Field 7	Sleep Duration	sleepSec	Calculated Sleep Duration (s)	ESP32 ➡️ Web
CH2	Field 8	Deep Sleep Override	override	0 = OFF, 1 = ON (Enables AP+STA Mode)	Web ➡️ ESP32
CH3	Field 1	Lux	lux	Ambient Light (Lux)	TSL2591 ➡️ ESP32
CH3	Field 2	Drone Voltage	drone_v	Drone Battery Voltage (V)	DPS5005 ➡️ ESP32
CH3	Field 3	Drone Current	drone_a	Drone Charging Current (A)	DPS5005 ➡️ ESP32
CH3	Field 4	Drone Power	drone_w	Drone Charging Power (W)	DPS5005 ➡️ ESP32
CH3	Field 5	GPS Latitude	gps_lat	Latitude (Degrees)	PA1010D GPS ➡️ ESP32
CH3	Field 6	GPS Longitude	gps_lon	Longitude (Degrees)	PA1010D GPS ➡️ ESP32
CH3	Field 7	Accel XYZ	accXYZ	Packed String: "X,Y,Z" (m/s²)	ICM-20948 ➡️ ESP32
CH3	Field 8	Drone Status	droneStatus	0=Idle, 1=Charging, 2=Full, 3=Error	ESP32 Only ➡️ Web
CH4	Field 1	(Leave Blank)	(Empty)	(Empty)	
CH4	Field 2	(Leave Blank)	(Empty)	(Empty)	
CH4	Field 3	Motion Status	manualMode	Shows if in AP+STA Mode (1=ON, 0=OFF)	ESP32 ➡️ Web
CH4	Field 4	(Leave Blank)	(Removed)	(Motor Control is now App-Only)	
CH4	Field 5	Drone Fly Status	dronefly	0 = OFF, 1 = ON (Relay Status)	ESP32 ➡️ Web
CH4	Field 6	Drone Charging	droneMcharging	0 = OFF, 1 = ON (Triggers DPS5005)	Web ➡️ ESP32
CH4	Field 7	Ultrasonic Left	ultra_left	Distance in meters (e.g., 1.25)	ESP32 ➡️ Web
CH4	Field 8	Ultrasonic Right	ultra_right	Distance in meters (e.g., 0.85)	ESP32 ➡️ Web
