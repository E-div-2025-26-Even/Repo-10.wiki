# Smart Baby Monitoring Cradle System

## Activity 1: Functions from User Perspective and Designer Perspective

| S.No | Functions from User Perspective | Functions from Designer Perspective |
|-------|--------------------------------|------------------------------------|
| 1 | Cradle should rock smoothly | Design safe rocking mechanism with controlled amplitude and frequency |
| 2 | Baby comfort and safety | Use sturdy frame, soft cushioning, and safety locks |
| 3 | Automatic rocking when baby cries | Integrate microphone sensor and motor control logic |
| 4 | Easy operation | Provide simple user interface or mobile app |
| 5 | Affordable product | Optimize components for cost-effectiveness |
| 6 | Portable and lightweight | Use lightweight materials and detachable frame |
| 7 | Monitor baby environment | Add temperature and humidity sensors |
| 8 | Receive notifications remotely | Integrate GSM/IoT module for alerts |
| 9 | Quiet operation | Select low-noise motors and damping materials |
| 10 | Backup during power failure | Include battery backup and safe power supply |
| 11 | Adjustable rocking speed | Motor control with user settings |
| 12 | Easy maintenance | Modular design for component replacement |
| 13 | Reliable operation | Use high-quality mechanical and electronic parts |
| 14 | Safe operation | Thermal protection and fail-safe logic |
| 15 | Attractive design | Ergonomic cradle aesthetics |
| 16 | Smart connectivity | IoT integration with mobile application |
| 17 | Baby entertainment | Lullaby music and soft lighting |
| 18 | Easy assembly | Simple joints and clear instructions |
| 19 | Long service life | Robust design and quality materials |

---

# Activity 3: Morphological Chart

| S.No | Sub Function | Mean 1 | Mean 2 | Mean 3 | Mean 4 |
|-------|-------------|--------|--------|--------|--------|
| 1 | Automated Rocking Motion | Motorized Rocking Mechanism | Manual Rocking | Pendulum Mechanism | Gear Linkage Rocking |
| 2 | Safety Features | Safety Harness | Safety Side Rails | Auto Stop Function | Lock Mechanism |
| 3 | Soothing Feature | Automatic Rocking Cradle | Vibration Mechanism | Sound + Vibration Combination | Nature Sound Generator |
| 4 | Framework | Acrylic Frame | Metal Frame | Plastic Frame | Aluminium Frame |
| 5 | Rocking Mechanism | Four-Bar Linkage Mechanism | Swing Gear Mechanism | Pendulum System | Slider-Crank Mechanism |
| 6 | Baby Monitoring | Temperature Sensor + IR Sensor Monitoring | Microphone Sound Monitoring | Motion Sensor Monitoring | Camera Monitoring |
| 7 | Control Unit | ESP32 Controller | Arduino Uno | Raspberry Pi | NodeMCU |

---

# Concept Design

| Concept 1 | Concept 2 | Concept 3 | Concept 4 |
|------------|------------|------------|------------|
| Motorized Rocking Mechanism | Manual Rocking | Pendulum Rocking | Gear Linkage Rocking |
| Safety Harness | Safety Side Rails | Auto Stop Function | Lock Mechanism |
| Automatic Rocking Motion | Vibration Mechanism | Sound + Vibration | Nature Sound Generator |
| Acrylic Frame | Metal Frame | Aluminium Frame | Plastic Frame |
| Four-Bar Linkage Mechanism | Swing Gear Mechanism | Pendulum Mechanism | Slider-Crank Mechanism |
| IR Sensor + Temperature Sensor Monitoring | Camera Monitoring | Motion Sensor Monitoring | Sound Monitoring |
| ESP32 | Arduino Uno | NodeMCU | Raspberry Pi |

---

# Selected Concept: Concept 1

### Features
- Motorized rocking mechanism
- Safety harness
- Automatic rocking motion
- Acrylic frame
- Four-bar linkage mechanism
- IR sensor and temperature monitoring
- ESP32 controller

### Advantages
- Fully automatic operation
- Real-time baby monitoring
- IoT-enabled system
- Adjustable rocking speed
- Safe and comfortable design
- Low power consumption
- Easy integration of sensors and actuators

---

# Functional Block Diagram

```text
                    SMART BABY MONITORING CRADLE SYSTEM

┌─────────────────────┐
│     USER INPUT      │
├─────────────────────┤
│ • Start/Stop System │
│ • Set Rocking Speed │
│ • Mobile App Input  │
│ • Monitor Status    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   CONTROL SYSTEM    │
├─────────────────────┤
│ • ESP32 Controller  │
│ • Process Commands  │
│ • Control Motor     │
│ • Read Sensors      │
│ • Safety Checks     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ ROCKING MECHANISM   │
├─────────────────────┤
│ • DC Geared Motor   │
│ • Four-Bar Linkage  │
│ • Automatic Rocking │
│ • Speed Control     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ BABY MONITORING     │
├─────────────────────┤
│ • IR Sensor         │
│ • Temperature Sensor│
│ • Cry Detection     │
│ • Motion Detection  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ ALERT & SAFETY UNIT │
├─────────────────────┤
│ • Mobile Alerts     │
│ • Auto Rocking      │
│ • Safety Lock       │
│ • Battery Backup    │
└─────────────────────┘
```

---

# Final System Configuration

## Hardware Components
- ESP32 Microcontroller
- L298N Motor Driver
- DC Geared Motor
- IR Sensor
- DHT11/DHT22 Temperature Sensor
- Microphone Sensor
- Battery Backup Unit
- Wi-Fi/IoT Module
- Four-Bar Linkage Mechanism
- Safety Harness

## Key Features
- Automatic rocking when baby cries
- Temperature monitoring
- Motion detection
- Mobile notification system
- Adjustable rocking speed
- IoT-based remote monitoring
- Safe and comfortable cradle design
- Battery backup support
- Low power consumption
- Emergency safety protection

## Project Outcome
The Smart Baby Monitoring Cradle System provides automatic soothing, environmental monitoring, and remote notifications to assist parents in ensuring the comfort and safety of their baby. The integration of ESP32, sensors, and an automated rocking mechanism makes the system reliable, efficient, and user-friendly.
