# TEAM NUMBER - 10

# Product Architecture

---

# Activity 2.1 : Functional Clustering

## SMART BABY MONITORING AND SAFETY CRADLE

### 1. Baby Monitoring System
- Detect baby presence using IR sensor
- Monitor surrounding temperature
- Check baby status continuously
- Send sensor data to ESP32
- Detect absence of baby

### 2. Control System (ESP32)
- Process sensor inputs
- Compare temperature with threshold value
- Control DC motor operation
- Execute rocking logic
- Manage notification system

### 3. Rocking Mechanism
- Start cradle rocking
- Drive DC motor
- Operate four-bar linkage mechanism
- Generate smooth rocking motion
- Stop rocking when conditions are not met

### 4. Comfort & Safety System
- Provide soothing rocking motion
- Auto-stop function
- Ensure baby comfort
- Prevent unnecessary operation
- Maintain cradle stability

### 5. Parent Notification System
- Send mobile notifications
- Notify cradle status (Rocking/Still)
- Alert high temperature condition
- Provide real-time monitoring updates
- Enable remote supervision

---

# Activity 2.2 : Subsystem List

| SL. No. | Subsystem |
|----------|-----------|
| 1 | Baby Monitoring & Control Subsystem |
| 2 | Rocking Mechanism Subsystem |
| 3 | Parent Notification Subsystem |

---

# Activity 3 : Interaction Details

## Subsystem 1 (Baby Monitoring & Control Subsystem)

| Interaction Type | Subsystem 2 | Subsystem 3 |
|------------------|-------------|-------------|
| Spatial | YES | YES |
| Data | YES | YES |
| Material | NO | NO |

### Explanation
- Spatial Interaction: Physical placement and connectivity with other subsystems.
- Data Interaction: Sensor readings and control signals exchanged.
- Material Interaction: No physical material transfer.

---

## Subsystem 2 (Rocking Mechanism Subsystem)

| Interaction Type | Subsystem 1 | Subsystem 3 |
|------------------|-------------|-------------|
| Spatial | YES | NO |
| Data | YES | NO |
| Material | YES | NO |

### Explanation
- Spatial Interaction: Mounted and connected to the control subsystem.
- Data Interaction: Receives motor control commands from ESP32.
- Material Interaction: Mechanical linkage transfers motion within the subsystem.

---

## Subsystem 3 (Parent Notification Subsystem)

| Interaction Type | Subsystem 1 | Subsystem 2 |
|------------------|-------------|-------------|
| Spatial | YES | NO |
| Data | YES | NO |
| Material | NO | NO |

### Explanation
- Spatial Interaction: Connected through ESP32 and communication module.
- Data Interaction: Receives status and alert information from monitoring subsystem.
- Material Interaction: No material transfer involved.

---

# Final Product Architecture Summary

## Subsystem 1: Baby Monitoring & Control
**Functions**
- Sense baby presence
- Monitor temperature
- Process sensor data
- Control cradle operation

## Subsystem 2: Rocking Mechanism
**Functions**
- Generate rocking motion
- Operate four-bar linkage
- Provide smooth cradle movement

## Subsystem 3: Parent Notification
**Functions**
- Send alerts
- Provide status updates
- Enable remote monitoring

### System Flow

Baby Monitoring Sensors
→ ESP32 Controller
→ Rocking Mechanism

ESP32 Controller
→ Parent Notification System
→ Mobile Application/User

This architecture ensures:
- Enhanced baby safety
- Automatic cradle operation
- Real-time parent monitoring
- Reliable subsystem interaction
- Easy implementation using standard components