Slothbot-W
```mermaid
graph TD
    Start([Wake Up / Power On]) --> Setup[Setup Hardware: Relays, Motors, Ultrasonic, Serial]
    Setup --> Wait5[Wait 5 Seconds]
    Wait5 --> SensorRelayON[Turn ON Sensor Relay]
    SensorRelayON --> Wait40[Wait 40 Seconds for Sensor Stabilization]
    
    Wait40 --> ConnectWiFi[Connect to WiFi STA & Init ThingSpeak]
    ConnectWiFi --> CalcSleep[Read Main Battery Voltage & Calculate Sleep Duration]
    CalcSleep --> InitSensors[Initialize All Sensors]
    
    InitSensors --> ReadSensors["Read All Sensors & Compute Values<br/>ESP32 Conditional Averaging:<br/>If CCS811=0 -> use SGP30<br/>If SGP30=0 -> use CCS811<br/>Else (A+B)/2"]
    ReadSensors --> UploadAll["Upload Normal Telemetry:<br/>1. Upload CH1<br/>2. Wait 500ms<br/>3. Upload CH2<br/>4. Wait 500ms<br/>5. Upload CH3<br/>6. Wait 500ms<br/>7. Upload CH4"]
    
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
    ChargeLoop --> ChargeWait[Wait 30 Seconds]
    ChargeWait --> ChargeUpload["Upload CH3 & CH4"]
    ChargeUpload --> ChargeExit{"Done / Fault / Full?<br/>OR CH4 F6 == 0?"}
    
    ChargeExit -- No --> ChargeLoop
    ChargeExit -- Yes --> ChargeShutdown["Shutdown DPS5005 & Relay<br/>Update CH3 F8 = 0 (Idle), 2 (Full), or 3 (Error)"]
    
    %% MANUAL OVERRIDE LOOP
    CheckCharge -- No --> CheckManual{"Is CH2 F8 == 1?<br/>(Deep Sleep Override)"}
    ChargeShutdown --> CheckManual
    
    CheckManual -- Yes --> ManualInit["Set WiFi AP+STA Mode<br/>Start WebServer for Android App"]
    ManualInit --> ManualLoop["Enter Manual Override Loop:<br/>- Handle Web Clients<br/>- Poll CH4 F4 (Motor Cmd)<br/>- Poll CH4 F5 (Drone Fly Relay)"]
    ManualLoop --> ManualWait[Wait 2 Seconds]
    ManualWait --> ManualExit{"Is CH2 F8 == 0?"}
    ManualExit -- No --> ManualLoop
    
    %% DEEP SLEEP
    CheckManual -- No --> DeepSleep["Deep Sleep Sequence:<br/>- Disconnect WiFi<br/>- Turn OFF Sensor Relay"]
    ManualExit -- Yes --> DeepSleep
    
    DeepSleep --> SleepNow([Enter Deep Sleep based on Battery V])
    SleepNow -- Wake Up via Timer --> Start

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
