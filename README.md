Slothbot-W
```mermaid
flowchart TD
    Start([Wake Up / Power On]) --> InitHardware[Setup Relays, Motors, Sensors]
    InitHardware --> Wait5s[Wait 5 Seconds]
    Wait5s --> SensorRelayOn[Turn ON Sensor Relay]
    
    %% 40-SECOND WAIT
    SensorRelayOn --> Wait40s[Wait 40 Seconds for Sensors to Stabilize]
    Wait40s --> ReadBatt[Read Bot Battery Voltage]
    
    %% DEEP SLEEP CALCULATION
    ReadBatt --> CalculateSleep{Calculate Sleep Duration}
    CalculateSleep -->|< 9.0V| Sleep3h[3 Hours]
    CalculateSleep -->|< 10.5V| Sleep2h[2 Hours]
    CalculateSleep -->|10.5V - 11.9V| Sleep1h[1 Hour]
    CalculateSleep -->|>= 12.0V| Sleep30m[30 Mins]
    CalculateSleep -->|No Battery| SleepDefault[1 Hour]
    
    Sleep3h --> ReadSensors
    Sleep2h --> ReadSensors
    Sleep1h --> ReadSensors
    Sleep30m --> ReadSensors
    SleepDefault --> ReadSensors
    
    %% SENSOR READING & INITIAL UPLOAD
    ReadSensors[Read All Sensors & Compute Values] --> InitialUpload[Upload Initial Telemetry to CH1-CH4]
    
    %% READ TOGGLES
    InitialUpload --> ReadToggles[Read CH2 F8: Deep Sleep Override<br/>Read CH4 F2: Drone Charging]
    
    %% 1. DRONE CHARGING LOOP
    ReadToggles --> CheckCharging{Is Drone Charging ON?<br/>CH4 F2 == 1}
    
    CheckCharging -->|Yes| ChargingLoopStart([Enter Drone Charging Loop])
    ChargingLoopStart --> UpdateF3_On[Set Charging Status CH4 F3 = 1]
    
    UpdateF3_On --> UploadTelemetry30s[Read Sensors & Upload Telemetry]
    UploadTelemetry30s --> Wait30s[Wait 30 Seconds]
    
    Wait30s --> ReadChargeToggle[Read CH4 F2 from Dashboard]
    ReadChargeToggle --> CheckChargingLoop{Is Drone Charging OFF?<br/>CH4 F2 == 0}
    
    CheckChargingLoop -->|No, Still ON| UploadTelemetry30s
    CheckChargingLoop -->|Yes, Turned OFF| UpdateF3_Off[Set Charging Status CH4 F3 = 0]
    
    %% 2. DEEP SLEEP OVERRIDE LOOP
    UpdateF3_Off --> CheckManual
    CheckCharging -->|No| CheckManual{Is Deep Sleep Override ON?<br/>CH2 F8 == 1}
    
    CheckManual -->|Yes| ManualLoopStart([Enter Deep Sleep Override Loop])
    ManualLoopStart --> PollControls[Check Dashboard Controls:<br/>• Motor: CH4 F4<br/>• Drone Power: CH4 F6<br/>• Surveillance: CH4 F5]
    
    PollControls --> Wait2s[Delay 2 Seconds]
    Wait2s --> ReadManualToggle[Read CH2 F8 from Dashboard]
    
    ReadManualToggle --> CheckManualLoop{Is Override OFF?<br/>CH2 F8 == 0}
    
    CheckManualLoop -->|No, Still ON| PollControls
    CheckManualLoop -->|Yes, Turned OFF| DeepSleepSequence
    
    %% DEEP SLEEP SEQUENCE
    CheckManual -->|No| DeepSleepSequence
    DeepSleepSequence[Disconnect WiFi<br/>Turn OFF Sensor Relay<br/>Delay 500ms] --> SleepNow([Enter Deep Sleep])
    
    SleepNow -->|Wake Up via Timer| Start

```
```mermaid
flowchart LR
    %% POWER SUBSYSTEM
    subgraph Power_System [Power Management Subsystem]
        direction TB
        Batt[Main Battery Pack] --> VoltSense[Voltage Sensor / Divider]
        Batt --> MainReg[Main Power Regulation]
        Batt --> RelayBoard[Relay Control Module]
    end

    %% CORE CONTROLLER
    subgraph Controller [Central Processing & Control]
        direction TB
        MCU[Microcontroller / MCU<br/>• Deep Sleep Timer<br/>• State Machine Logic]
        WiFi[Wi-Fi Transceiver]
        MCU <--> WiFi
    end

    %% SENSING SUBSYSTEM
    subgraph Sensors [Environmental & System Sensing]
        direction TB
        SensorRelay[Sensor Power Relay]
        SensorArray[Sensor Suite<br/>• Environmental Sensors<br/>• Telemetry Monitors]
        SensorRelay -->|Switched Power| SensorArray
    end

    %% ACTUATION & PAYLOADS
    subgraph Actuators [Actuation & Payload Subsystems]
        direction TB
        MotorCtrl[Locomotion / Motor Driver]
        DroneCharge[Drone Charging Interface]
        DronePwr[Drone Power Switch]
        SurvSys[Surveillance Payload]
    end

    %% CLOUD & DASHBOARD
    subgraph Cloud [Cloud Telemetry & Remote Dashboard]
        direction TB
        TS_Data[Telemetry Channels<br/>CH1 – CH4]
        TS_Ctrl[Control & Status Registers<br/>• CH2 F8: Deep Sleep Override<br/>• CH4 F2/F3: Drone Charge Ctrl/Status<br/>• CH4 F4: Motor Control<br/>• CH4 F5: Surveillance Control<br/>• CH4 F6: Drone Power Control]
    end

    %% INTER-SUBSYSTEM CONNECTIONS
    MainReg -->|3.3V / 5V Logic Power| MCU
    VoltSense -->|Battery Voltage| MCU
    
    MCU -->|Relay Trigger| SensorRelay
    SensorArray -->|Sensor Data| MCU
    
    RelayBoard -->|Switched Power| Actuators
    MCU -->|Control Signals| MotorCtrl
    MCU -->|Enable / Status| DroneCharge
    MCU -->|Power Toggle| DronePwr
    MCU -->|Enable Signal| SurvSys

    WiFi <-->|HTTP / API Telemetry Upload| TS_Data
    WiFi <-->|Poll Control Toggles & Update Status| TS_Ctrl
```


```mermaid
flowchart TD
    %% LEVEL 1: INPUTS (Top)
    subgraph Inputs [1. INPUTS: Data & Commands]
        direction LR
        Batt[Battery Voltage]
        Sensors[Sensors]
        CloudIn[Dashboard Commands<br/>CH2 & CH4]
    end

    %% LEVEL 2: CONTROLLER (Middle)
    MCU([2. BRAIN: Microcontroller<br/>Processes Data & Controls Power])

    %% LEVEL 3: OUTPUTS (Bottom)
    subgraph Outputs [3. OUTPUTS: Actions & Uploads]
        direction LR
        CloudOut[Upload Telemetry<br/>CH1 – CH4]
        RelaySens[Sensor Power Relay]
        Motors[Motors]
        Drone[Drone Charger & Power]
        Cam[Surveillance]
    end

    %% CLEAN STRAIGHT CONNECTIONS
    Batt --> MCU
    Sensors --> MCU
    CloudIn --> MCU

    MCU --> CloudOut
    MCU --> RelaySens
    MCU --> Motors
    MCU --> Drone
    MCU --> Cam

```

```mermaid
flowchart TD
    %% NODE STYLES
    classDef startend fill:#4ade80,stroke:#22c55e,stroke-width:2px,color:#0b1120,font-weight:bold;
    classDef process fill:#1e293b,stroke:#334155,stroke-width:2px,color:#f1f5f9;
    classDef decision fill:#3b82f6,stroke:#2563eb,stroke-width:2px,color:#fff;
    classDef action fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#0b1120;
    classDef sleep fill:#6366f1,stroke:#4f46e5,stroke-width:2px,color:#fff;

    %% START & INITIALIZATION
    Start([Wake Up / Power On]) :::startend --> Setup[Setup Hardware: Relays, Motors, Ultrasonic, Serial] :::process
    Setup --> Wait5s[Wait 5 Seconds] :::process
    Wait5s --> SensorRelayOn[Turn ON Sensor Relay] :::process
    SensorRelayOn --> Wait40s[Wait 40 Seconds for Sensor Stabilization] :::process
    
    %% CONNECTIVITY & POWER CALCULATION
    Wait40s --> ConnectWiFi[Connect to WiFi (STA) & Init ThingSpeak] :::process
    ConnectWiFi --> CalcSleep[Read Main Battery Voltage & Calculate Sleep Duration] :::process
    CalcSleep --> InitSensors[Initialize All Sensors] :::process
    
    %% SENSOR READ & UPLOAD (NORMAL LOOP)
    InitSensors --> ReadSensors[Read All Sensors & Compute Derived Values\n(ESP32 calculates Average CO2/TVOC)] :::process
    ReadSensors --> UploadAll[Upload Telemetry:\n1. Upload CH1 (500ms delay)\n2. Upload CH2 (500ms delay)\n3. Upload CH3 (500ms delay)\n4. Upload CH4] :::action
    
    %% CHECK TOGGLES
    UploadAll --> ReadToggles[Read Toggles:\nCH4 F6 (Manual Charging)\nCH2 F8 (Deep Sleep Override)] :::process
    
    %% PRIORITY 1: DRONE CHARGING LOOP (DPS5005 UART)
    ReadToggles --> CheckCharge{Is CH4 F6 == 1?\n(Manual Charging)} :::decision
    CheckCharge -->|Yes| ChargeInit[Update CH3 F8 = 1 (Charging)\nTurn ON Charging Relay & Init UART2] :::process
    ChargeInit --> ChargeLoop[Enter DPS5005 Charging Loop:\n- Read/Set Modbus UART\n- Track V/A/W Telemetry] :::action
    ChargeLoop --> ChargeUpload[Every 30s: Upload CH3 & CH4 (Prioritized)] :::action
    ChargeUpload --> ChargeWait[Wait 30 Seconds] :::process
    ChargeWait --> ChargeExit{Charging Done/Fault?\nOR CH4 F6 == 0?} :::decision
    ChargeExit -->|No| ChargeLoop
    ChargeExit -->|Yes| ChargeShutdown[Shutdown DPS5005 & Relay\nUpdate CH3 F8 = 0, 2, or 3] :::process
    
    %% PRIORITY 2: MANUAL OVERRIDE LOOP (AP+STA)
    CheckCharge -->|No| CheckManual{Is CH2 F8 == 1?\n(Deep Sleep Override)} :::decision
    ChargeShutdown --> CheckManual
    CheckManual -->|Yes| ManualInit[Set WiFi AP+STA Mode\nStart WebServer for Android App] :::process
    ManualInit --> ManualLoop[Enter Manual Override Loop:\n- Handle Web Clients\n- Poll CH4 F4 (Motor: 20/40/60)\n- Poll CH4 F5 (Drone Fly Relay / Pin 10)] :::action
    ManualLoop --> ManualWait[Wait 2 Seconds] :::process
    ManualWait --> ManualExit{Is CH2 F8 == 0?} :::decision
    ManualExit -->|No| ManualLoop
    
    %% DEEP SLEEP SEQUENCE
    CheckManual -->|No| DeepSleep[Deep Sleep Sequence:\n- Disconnect WiFi\n- Turn OFF Sensor Relay] :::sleep
    ManualExit -->|Yes| DeepSleep
    DeepSleep --> SleepNow([Enter Deep Sleep based on Battery V]) :::startend
    SleepNow -->|Wake Up via Timer| Start

    %% STYLING CONNECTIONS
    linkStyle 1,2,3,4,5,6,7,8,9,10 stroke:#475569,stroke-width:2px;
    linkStyle 11,12,13 stroke:#f59e0b,stroke-width:2px;
    linkStyle 14,15,16,17 stroke:#3b82f6,stroke-width:2px;
    linkStyle 18,19,20,21,22 stroke:#6366f1,stroke-width:2px;
