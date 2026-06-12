# 8. Physical Implementation

## 8.1 Prototype Development Stages

The Smart Baby Monitoring and Safety Cradle was developed through multiple implementation stages. The development process included fabrication of the acrylic frame, assembly of the Four-Bar Linkage Mechanism, integration of electronic components, and testing of the complete automated monitoring and rocking system.

---

## Sprint 1 – Frame Fabrication and Initial Assembly

<img width="720" height="1280" alt="Sprint 1" src="https://github.com/user-attachments/assets/3efc001f-ff32-4137-a468-28cf52490e44" />

### Description

- Fabrication of the acrylic frame structure.
- Assembly of the side supports and base.
- Installation of mounting points for the linkage mechanism.
- Verification of overall dimensions and stability.
- Preparation of the cradle structure for further integration.

---

## Sprint 2 – Mechanical Assembly and Four-Bar Linkage Development

<img width="1200" height="1600" alt="Sprint 2" src="https://github.com/user-attachments/assets/cee2acdb-fd2e-47e2-b03b-91515e3c1605" />

### Description

- Fabrication and assembly of the Four-Bar Linkage Mechanism.
- Installation of acrylic links, nylon rods, and ball bearings.
- Connection of linkage components to the cradle frame.
- Verification of smooth rocking motion.
- Testing of linkage movement and structural stability.
- Preparation of the mechanism for motor integration.

---

## Sprint 3 – Electronics Integration and System Testing

<img width="1600" height="1200" alt="Sprint 3" src="https://github.com/user-attachments/assets/6267ec0f-fbb4-41b9-a591-3adc397decef" />

### Description

- Integration of ESP32 microcontroller.
- Installation of IR sensor for baby presence detection.
- Installation of DHT11 temperature sensor.
- Connection of L298N motor driver and DC motor.
- Wiring and testing of all electronic components.
- Verification of sensor readings and motor operation.

---

## Final Prototype – Smart Baby Monitoring and Safety Cradle

<img width="1200" height="1600" alt="Final Project" src="https://github.com/user-attachments/assets/7db666ed-746f-47e2-b03b-91515e3c1605" />

### Description

The final prototype consists of:

- ESP32 Microcontroller
- IR Sensor for baby presence detection
- DHT11 Temperature Sensor
- DC Motor for rocking operation
- L298N Motor Driver
- Four-Bar Linkage Mechanism
- Acrylic Frame Structure
- Telegram Notification System

The prototype automatically monitors the baby and surrounding temperature. When the baby is detected and the temperature exceeds the threshold value, the cradle starts rocking automatically and a Telegram notification is sent to the parents.

---

## Working of the Prototype

### Step 1: Baby Detection

The IR sensor continuously monitors the cradle and detects the presence of the baby.

### Step 2: Temperature Monitoring

The DHT11 sensor measures the surrounding temperature and sends data to the ESP32.

### Step 3: Decision Making

The ESP32 processes the sensor inputs and compares the temperature with the predefined threshold value.

### Step 4: Automatic Rocking

If:

- Baby is Present
- Temperature > Threshold

Then:

- DC Motor is activated.
- Four-Bar Linkage Mechanism generates smooth rocking motion.
- Telegram notification is sent to parents.

### Step 5: Idle Condition

If:

- Baby is not present

OR

- Temperature is below threshold

Then:

- Cradle remains stationary.
- System continues monitoring.

---

## Advantages of the Developed Prototype

- Automatic baby monitoring.
- Real-time temperature monitoring.
- Smooth rocking using Four-Bar Linkage Mechanism.
- Wireless parent notification through Telegram.
- Lightweight and portable acrylic structure.
- Low-cost and easy-to-fabricate design.
- Improved infant comfort and safety.
- Reduced parental intervention.