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

