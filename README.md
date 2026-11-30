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
Complete, Final Flowchart (Text Version)
Start: Wake up / Power On.

Hardware Setup: Initialize Relays, Motors, Ultrasonic, Serial.

Power-up Delays:

Wait 5 seconds.

Turn ON Sensor Relay.

Wait 40 seconds for sensors to stabilize.

Connectivity & Power: Connect to WiFi (STA) & Init ThingSpeak. Read Main Battery Voltage and calculate Sleep Duration.

Init Sensors: Initialize all sensors.

Read Sensors: Read all sensors. ESP32 calculates conditional average for CO2/TVOC (if one is 0, use the other; else average them).

Upload Normal Telemetry: Upload CH1 (wait 500ms), CH2 (wait 500ms), CH3 (wait 500ms), CH4.

Read Toggles: Read CH4 F6 (Manual Charging) and CH2 F8 (Deep Sleep Override).

Check Charging (CH4 F6):

If YES:

Turn ON Charging Relay & Init UART2.

Read Initial Drone Battery Voltage.

If Drone Voltage < 10.0V: Set DPS5005 target to 12.0V / 1.0A.

If Drone Voltage >= 10.0V: Set DPS5005 target to 12.0V / 1.5A.

Enable DPS5005 Output. Update CH3 F8 = 1 (Charging). (ESP32 only)

Enter DPS5005 Charging Loop (Read/Set Modbus).

Every 30s: Upload CH3 & CH4.

Check: Is Charging done/fault? OR CH4 F6 == 0?

If NO: Loop back to Charging Loop.

If YES: Shutdown DPS5005 & Relay. Update CH3 F8 = 0 (Idle), 2 (Full), or 3 (Error). Proceed to Check Manual.

If NO: Proceed to Check Manual.

Check Manual Override (CH2 F8):

If YES:

Set WiFi AP+STA Mode.

Start WebServer for Android App.

Enter Manual Override Loop: Handle Web Clients, Poll CH4 F4 (Motor), Poll CH4 F5 (Drone Fly/Pin 10).

Wait 2 seconds.

Check: Is CH2 F8 == 0?

If NO: Loop back to Manual Override Loop.

If YES: Proceed to Deep Sleep.

If NO: Proceed to Deep Sleep.

Deep Sleep: Disconnect WiFi, Turn OFF Sensor Relay.

Sleep: Enter Deep Sleep based on Battery V.

Wake Up: Timer wakes up the system. Go back to Start.

```mermaid
graph TD
    ...
    ReadToggles --> CheckCharge{"Is CH4 F6 == 1?<br/>(Manual Charging)"}
    
    %% CHARGING LOOP (UPDATED)
    CheckCharge -- Yes --> ChargeInit["Turn ON Charging Relay & Init UART2<br/>Read Initial Drone Voltage"]
    ChargeInit --> CheckBattV{"Is Drone Voltage < 10.0V?"}
    
    CheckBattV -- Yes --> SetLow["Set DPS5005: 12.0V / 1.0A"]
    CheckBattV -- No  --> SetHigh["Set DPS5005: 12.0V / 1.5A"]
    
    SetLow --> EnableOutput["Enable DPS5005 Output (ONOFF=1)<br/>Update CH3 F8 = 1 (Charging)"]
    SetHigh --> EnableOutput
    
    EnableOutput --> ChargeLoop["Enter Charging Loop:<br/>Monitor Modbus UART V/A/W"]
    ChargeLoop --> ChargeUpload["Every 30s: Upload CH3 & CH4"]
    ChargeUpload --> ChargeWait[Wait 30 Seconds]
    ChargeWait --> ChargeExit{"Done/Fault?<br/>OR CH4 F6 == 0?"}
    
    ChargeExit -- No --> ChargeLoop
    ChargeExit -- Yes --> ChargeShutdown["Shutdown DPS5005 & Relay<br/>Update CH3 F8 = 0, 2, or 3"]
    ...
