# 3. Problem Definition

## 3.1 Question and Answer

| Sl.No | Question | Answer | Objective | Function | Constraint |
|--------|----------|---------|-----------|----------|------------|
| 1 | Should the cradle operate automatically? | Yes, automatic rocking when baby cries | ✅ | ✅ | |
| 2 | What is the decided budget? | ₹5000 | | | ✅ |
| 3 | Should parents receive alerts remotely? | Yes | ✅ | ✅ | |
| 4 | What source of power should it consume? | Electricity | | ✅ | |
| 5 | Should environmental conditions be monitored? | Yes | ✅ | ✅ | |
| 6 | What should be the dimensions of the cradle? | Compact and portable | ✅ | | ✅ |
| 7 | What should the approximate weight be? | As light as possible | ✅ | | |
| 8 | How should the look of the cradle be? | Safe and aesthetically pleasing | ✅ | | |
| 9 | What is the time limit to prepare the project? | 3 Months | | | ✅ |
| 10 | Should the cradle be easy to use? | Yes | ✅ | | |
| 11 | Should baby comfort be ensured? | Yes | ✅ | ✅ | |
| 12 | Should the cradle be eco-friendly? | Yes | ✅ | | |
| 13 | Should continuous baby monitoring be provided? | Yes | ✅ | ✅ | |

## 3.2 Basic Survey and Requirements

A survey was conducted among parents and guardians to identify the common challenges faced while monitoring infants. The survey indicated a need for a cradle capable of automatically soothing babies, monitoring environmental conditions, ensuring safety, and notifying parents when intervention is required. The product should be economical, lightweight, portable, safe, and easy to operate.

## 3.3 Identifying Client's Objectives

| Sl.No | Objectives |
|---------|------------|
| 1 | Automatic rocking mechanism |
| 2 | Baby comfort |
| 3 | Baby safety |
| 4 | Environmental monitoring |
| 5 | Parent notification system |
| 6 | Lightweight design |
| 7 | Portable structure |
| 8 | Economical |
| 9 | Easy to use |
| 10 | Eco-friendly |

### Problem Definition Version 1.1

Design an automatic, lightweight, safe, comfortable, economical, eco-friendly, portable and easy-to-use smart baby cradle capable of soothing the baby, monitoring environmental conditions and notifying parents whenever necessary.

## 3.4 Identifying Constraints

| Sl.No | Constraints |
|---------|------------|
| 1 | Budget limited to ₹5000 |
| 2 | Project completion within 3 months |
| 3 | Compact dimensions |
| 4 | Low power consumption |

### Problem Definition Version 1.2

Design an automatic, lightweight, safe, comfortable, economical, eco-friendly, portable and easy-to-use smart baby cradle within a budget of ₹5000 and a development period of 3 months while maintaining compact dimensions and low power consumption.

## 3.5 Establishing the Functions

| Sl.No | Functions |
|---------|-----------|
| 1 | Detect baby crying using sensors |
| 2 | Automatically rock the cradle |
| 3 | Monitor temperature and humidity |
| 4 | Send notifications to parents |
| 5 | Ensure baby safety and comfort |
| 6 | Operate using electrical power |
| 7 | Continuously monitor baby conditions |

### Problem Definition Version 1.3

Design an automatic, lightweight, safe, comfortable, economical, eco-friendly, portable and easy-to-use smart baby cradle that operates on electrical power, detects baby cries, automatically rocks the cradle, monitors environmental conditions and sends notifications to parents while remaining within a budget of ₹5000 and a development period of 3 months.

## 3.6 Objectives Tree

### Primary Objective

Develop a Smart Baby Cradle that provides comfort and safety to infants while reducing parental effort.

### Secondary Objectives

#### Comfort
- Automatic rocking mechanism
- Smooth cradle motion
- Noise-free operation

#### Safety
- Stable structure
- Secure baby support
- Continuous monitoring

#### Monitoring
- Cry detection
- Temperature monitoring
- Humidity monitoring

#### Communication
- Parent notification system
- Remote monitoring capability

#### Sustainability
- Low power consumption
- Eco-friendly operation

#### Usability
- Lightweight design
- Portable structure
- Easy operation

## 3.7 Function Structure

### Input
- Electrical Power
- Baby Cry
- Environmental Data

### Functions
- Detect Cry
- Process Sensor Signals
- Activate Rocking Mechanism
- Monitor Temperature
- Monitor Humidity
- Generate Alerts
- Notify Parents

### Output
- Rocking Motion
- Environmental Status
- Parent Alerts
- Comfortable Environment

## 3.8 Morphological Chart

| Function | Concept 1 | Concept 2 | Concept 3 |
|-----------|------------|------------|------------|
| Cry Detection | Sound Sensor | Microphone Module | Vibration Sensor |
| Controller | Arduino Uno | ESP32 | NodeMCU |
| Rocking Mechanism | DC Motor | Servo Motor | Stepper Motor |
| Temperature Monitoring | DHT11 | DHT22 | LM35 |
| Notification | GSM Module | Wi-Fi Module | Bluetooth Module |
| Power Supply | Adapter | Battery | Solar Assisted Supply |
| Frame Material | Wood | PVC | Aluminium |

### Selected Concepts

| Function | Selected Concept |
|-----------|------------------|
| Cry Detection | Sound Sensor |
| Controller | Arduino Uno |
| Rocking Mechanism | DC Motor |
| Temperature Monitoring | DHT11 |
| Notification | GSM Module |
| Power Supply | Adapter |
| Frame Material | Wood |

### Problem Definition Version 1.6 (Final)

Design and develop a smart baby cradle that is automatic, lightweight, safe, comfortable, economical, eco-friendly, portable and easy to use, operating within a budget of ₹5000 and a development period of 3 months. The cradle shall detect baby cries, monitor temperature and humidity, automatically rock the cradle using a motorized mechanism and notify parents through a communication module to ensure continuous infant comfort and safety.