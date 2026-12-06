Slothbot-W
```mermaid
graph TD
    Start([Wake Up / Power On]) --> Setup["Setup Hardware:<br/>Relays, Motors, I2C, Serial"]
    Setup --> Wait5["Wait 5 Seconds"]
    Wait5 --> SensorRelayON["Turn ON Sensor Relay (GPIO 18)"]
    SensorRelayON --> Wait40["Wait 40 Seconds for Sensor Stabilization"]
    
    Wait40 --> ConnectWiFi["Connect to WiFi STA & Init ThingSpeak"]
    
    %% SLEEP DURATION CALCULATION
    ConnectWiFi --> ReadBatt["Read Main Battery Voltage"]
    ReadBatt --> CheckV1{"Is Batt < 9.0V?"}
    CheckV1 -- Yes --> Sleep3h["Set Sleep = 3 Hours"]
    CheckV1 -- No --> CheckV2{"Is Batt < 10.5V?"}
    CheckV2 -- Yes --> Sleep2h["Set Sleep = 2 Hours"]
    CheckV2 -- No --> CheckV3{"Is Batt >= 12.0V?"}
    CheckV3 -- Yes --> Sleep30m["Set Sleep = 30 Mins"]
    CheckV3 -- No --> Sleep1h["Set Sleep = 1 Hour"]
    
    Sleep3h --> InitSensors
    Sleep2h --> InitSensors
    Sleep30m --> InitSensors
    Sleep1h --> InitSensors
    
    %% SENSOR INIT & ADDRESSING
    InitSensors["Initialize All Sensors<br/>ToF XSHUT (GPIO 44) Sequence"] --> ReadSensors["Read All Sensors & Compute Values<br/>ESP32 Conditional Averaging:<br/>Include CCS811 + SGP30 + SCD-40"]
    
    %% TOF CHECK
    ReadSensors --> CheckToF{"ToF Sensor Check:<br/>Is Drone Landed?"}
    CheckToF -- Yes --> ToF1["Set CH4 F4 = 1"]
    CheckToF -- No  --> ToF0["Set CH4 F4 = 0"]
    
    %% UPLOAD
    ToF1 --> UploadAll
    ToF0 --> UploadAll
    
    UploadAll["Upload Normal Telemetry:<br/>1. Upload CH1 -> Wait 500ms<br/>2. Upload CH2 -> Wait 500ms<br/>3. Upload CH3 -> Wait 500ms<br/>4. Upload CH4"] --> ReadToggles
    
    %% CHECK TOGGLES
    ReadToggles["Read Toggles:<br/>CH4 F6 - Manual Charging<br/>CH2 F8 - Deep Sleep Override"] --> CheckCharge{"Is CH4 F6 == 1?<br/>(Manual Charging)"}
    
    %% CHARGING LOOP (iMAX B6)
    CheckCharge -- Yes --> ChargeInit["Turn ON Charging Relay (GPIO 17)<br/>Power iMAX B6"]
    ChargeInit --> WaitBoot["Wait 2 Seconds"]
    WaitBoot --> OptoSeq["Mimic Start Button:<br/>1. Hold 3s<br/>2. Wait 2.5s<br/>3. Press 0.5s"]
    OptoSeq --> UpdateStatus1["Update CH3 F8 = 1 (Charging)"]
    
    UpdateStatus1 --> ChargeLoop["Enter Charging Loop:<br/>Read INA260 Drone (0x45) for V/A/W"]
    
    ChargeLoop --> CheckStop{"Is Drone Current < 0.1A?<br/>OR Power < 0.5W?<br/>OR CH4 F6 == 0?"}
    CheckStop -- Yes --> ChargeShutdown["Shutdown Sequence:<br/>Turn OFF Relay (GPIO 17)<br/>Turn OFF Opto (GPIO 19)<br/>Update CH3 F8 = 2 (Full) or 0"]
    CheckStop -- No --> UploadCharge["Every 30s:<br/>Upload CH3 & CH4"]
    UploadCharge --> ChargeLoop
    
    %% MANUAL OVERRIDE LOOP
    CheckCharge -- No --> CheckManual{"Is CH2 F8 == 1?<br/>(Deep Sleep Override)"}
    ChargeShutdown --> CheckManual
    
    CheckManual -- Yes --> ManualInit["Set WiFi AP+STA Mode (Mix Mode)<br/>Start WebServer<br/>Default Drone Fly Relay (OFF)"]
    ManualInit --> ManualLoop["Continuous Manual Loop:<br/>- Call server.handleClient()<br/>- Control Motors<br/>- Control Drone Fly Relay<br/>- Control iMAX Charging"]
    
    ManualLoop --> CheckTimeout{"App turned OFF Manual Mode?<br/>(10 Min Timeout Started)"}
    CheckTimeout -- Yes, Timeout > 10 Mins --> ManualExit["Break Loop"]
    CheckTimeout -- No --> CheckF8{"Is CH2 F8 == 0?<br/>(Dashboard OFF)"}
    CheckF8 -- Yes --> ManualExit
    CheckF8 -- No --> ManualLoop
    
    %% DEEP SLEEP
    CheckManual -- No --> DeepSleep["Deep Sleep Sequence:<br/>- Disconnect WiFi<br/>- Turn OFF Sensor Relay"]
    ManualExit --> DeepSleep
    
    DeepSleep --> SleepNow([Enter Deep Sleep based on calculated time])
    SleepNow -- Wake Up via Timer --> Start
