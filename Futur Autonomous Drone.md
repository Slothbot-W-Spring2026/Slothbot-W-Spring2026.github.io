Slothbot-W
```mermaid
graph TD
    Start([1. Wake Up]) --> InitPins["2. Setup Hardware & Initialize Pins<br/>- All Relays OFF<br/>- Drone Relay = HIGH (OFF)"]
    
    InitPins --> Wait2s["3. Wait 2 Seconds<br/>(Prevent Deep Sleep Bug)"]
    Wait2s --> SensorRelayON["4. Turn ON Sensor Relay<br/>(R_SENSOR = LOW)"]
    SensorRelayON --> Wait40s["5. Wait 40 Seconds<br/>(Sensor Stabilization)"]
    Wait40s --> InitSensors["6. Initialize All Sensors<br/>- ToF (0x30)<br/>- SCD40, BME, SHT, etc."]
    
    InitSensors --> ConnectWiFi["7. Connect WiFi<br/>Set AP+STA Mode<br/>Block until eduroam connected"]
    
    ConnectWiFi --> ReadBatt["8. Read Battery Voltage"]
    
    %% SLEEP CALCULATION & DRONE FC TARGET
    ReadBatt --> CheckV1{"Batt < 9.0V?"}
    CheckV1 -- Yes --> Sleep2h["Set Sleep = 2 Hours<br/>Disable Drone FC"]
    CheckV1 -- No --> CheckV2{"Batt < 10.0V?"}
    CheckV2 -- Yes --> Sleep1h_Low["Set Sleep = 1 Hour<br/>Disable Drone FC"]
    CheckV2 -- No --> CheckV3{"Batt >= 11.0V?"}
    CheckV3 -- Yes --> Sleep30m["Set Sleep = 30 Mins<br/>Drone FC Target = 4th Wake"]
    CheckV3 -- No --> Sleep1h["Set Sleep = 1 Hour<br/>Drone FC Target = 2nd Wake"]
    
    %% INITIAL UPLOAD
    Sleep2h --> InitialUpload
    Sleep1h_Low --> InitialUpload
    Sleep30m --> InitialUpload
    Sleep1h --> InitialUpload
    
    InitialUpload["9. Read All Sensors & Upload<br/>(CH1, CH2, CH3, CH4)"] --> ReadToggles
    
    %% TOGGLES & MODES
    ReadToggles["10. Read Cloud Toggles:<br/>CH2 F8 (Manual)<br/>CH4 F6 (Charging)<br/>CH4 F2 (Auto Drone FC)"] --> CheckF8{"10.1 Is CH2 F8 == 1?<br/>(Manual Mode)"}
    
    %% MANUAL MODE
    CheckF8 -- Yes --> StartWeb["Start WebServer<br/>Handle App Commands<br/>Stay Awake"]
    StartWeb --> WebLoop["WebServer Loop<br/>(/control, /speed, /relay, etc.)"]
    WebLoop --> CheckWebExit{"F8 == 0 OR<br/>App Timeout?"}
    CheckWebExit -- No --> WebLoop
    CheckWebExit -- Yes --> DeepSleep
    
    %% CHARGING MODE
    CheckF8 -- No --> CheckF6{"10.2 Is CH4 F6 == 1?<br/>(Charging)"}
    
    CheckF6 -- Yes --> ChargeSeq["Run Drone Charging Sequence()<br/>Upload All Channels every 30s<br/>Stay Awake"]
    ChargeSeq --> ChargeMonitor{"SlothBot Power < 3.0W?"}
    ChargeMonitor -- No --> ChargeSeq
    ChargeMonitor -- Yes --> StopCharge["Stop Charging"] --> DeepSleep
    
    %% AUTONOMOUS DRONE FC MODE
    CheckF6 -- No --> CheckF2{"10.3 Is CH4 F2 == 1?<br/>(Auto Drone FC)"}
    
    CheckF2 -- Yes --> CheckBattLow{"Is Batt < 10V?<br/>(From Step 8)"}
    CheckBattLow -- Yes --> SkipFC["Skip Drone FC<br/>(Low Battery)"] --> DeepSleep
    
    CheckBattLow -- No --> CheckWakeCount{"Is RTC Wake Counter<br/>>= Target?"}
    CheckWakeCount -- No --> SkipFC
    
    CheckWakeCount -- Yes --> FC_Step1["FC Step 1: Read ToF Distance<br/>10-37mm = Landed"]
    FC_Step1 --> FC_Step2["FC Step 2: Relay Drone_ON (LOW)<br/>Wait 3 Minutes"]
    FC_Step2 --> FC_Step3["FC Step 3: Loop Read ToF<br/>Wait for Landing (10-37mm)"]
    FC_Step3 --> FC_Step4["FC Step 4: Turn Drone_OFF (HIGH)<br/>Check Drone Voltage"]
    
    FC_Step4 --> FC_CheckV{"Drone V < 9.0V?"}
    FC_CheckV -- Yes --> FC_Charge["Start Drone Charging Sequence()<br/>Upload All every 30s<br/>Delay 5s"]
    FC_Charge --> FC_ChargeMonitor{"SlothBot Power < 3.0W?"}
    FC_ChargeMonitor -- No --> FC_Charge
    FC_ChargeMonitor -- Yes --> StopFCCharge["Stop FC Charging"] --> DeepSleep
    
    FC_CheckV -- No --> FC_Done["No Charging Needed"] --> DeepSleep
    
    %% DEEP SLEEP
    CheckF2 -- No --> DeepSleep
    DeepSleep["11. Deep Sleep Sequence:<br/>- WiFi Off<br/>- Sensor Relay = HIGH (OFF)<br/>- Increment RTC Wake Counter<br/>- Enter Deep Sleep"] --> SleepNow([esp_deep_sleep_start])
    SleepNow -.->|Timer Wake Up| Start
