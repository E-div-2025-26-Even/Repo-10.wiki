# Design and Development

This section presents the design evolution of the Smart Baby Monitoring and Safety Cradle, including 2D design drawings, 3D CAD models, Bill of Materials (BOM), circuit implementation, and system flowchart.

---

# 1. 2D Design Drawings

The 2D drawings were prepared to define the dimensions and fabrication details of the cradle frame, supports, linkage components, and assembly structure.

## Side View

<img width="3887" height="3045" alt="2D Design" src="https://github.com/user-attachments/assets/8b35e5ac-f7bd-460c-a6a5-3f1a29d52c53" />

### Description

- Detailed dimensions of cradle structure.
- Acrylic sheet cutting specifications.
- Linkage mounting positions.
- Assembly reference for fabrication.

---

# 2. 3D CAD Models

The 3D CAD model was developed to visualize the complete assembly before fabrication and to verify the mechanism operation.

## 3D Model – View 1

<img width="924" height="1226" alt="3D Model 1" src="https://github.com/user-attachments/assets/e46d148d-a424-4ba0-b499-32050e934773" />

## 3D Model – View 2

<img width="852" height="1249" alt="3D Model 2" src="https://github.com/user-attachments/assets/fa3d3b92-50b9-4608-a96a-cb1e3f788ae9" />

### Description

- Complete CAD representation of the cradle.
- Four-Bar Linkage Mechanism integration.
- Motor mounting arrangement.
- Structural verification before fabrication.

---

# 3. Exploded Assembly View

<img width="1115" height="575" alt="Exploded View" src="https://github.com/user-attachments/assets/3cfcc707-fae0-4089-8778-78d4866f0782" />

### Description

- Shows all individual parts.
- Illustrates assembly sequence.
- Helps in fabrication and maintenance.
- Identifies linkage and support components.

---

# 4. Bill of Materials (BOM)

<img width="887" height="1028" alt="BOM" src="https://github.com/user-attachments/assets/29fb6361-cc65-4208-aa94-90994640eb1e" />

### Description

The Bill of Materials includes:

- Acrylic sheets
- Aluminium C-channel
- Nylon rods
- Ball bearings
- Screws and washers
- Foam sheet
- Linkage components

The BOM was prepared to estimate material requirements and fabrication costs.

---

# 5. CAD Design Development Stages

## Design Stage 1

<img width="1877" height="801" alt="CAD Stage 1" src="https://github.com/user-attachments/assets/c830a080-c699-4790-9dc8-17758b37f3fd" />

## Design Stage 2

<img width="1870" height="799" alt="CAD Stage 2" src="https://github.com/user-attachments/assets/4b952520-1f37-4791-8468-dc3750fec733" />

## Design Stage 3

<img width="1907" height="836" alt="CAD Stage 3" src="https://github.com/user-attachments/assets/2c2287f2-20ff-4b52-a70e-e03046e5a781" />

## Design Stage 4

<img width="1909" height="828" alt="CAD Stage 4" src="https://github.com/user-attachments/assets/21df7ec1-a839-4dda-8a09-70d21f601aa8" />

## Design Stage 5

<img width="1910" height="787" alt="CAD Stage 5" src="https://github.com/user-attachments/assets/d9d1e0dc-105a-49cb-b22a-fe293b814f64" />

## Final CAD Assembly

<img width="1911" height="839" alt="Final CAD" src="https://github.com/user-attachments/assets/30855b6c-2bca-4021-805b-83c3c7c9cdd4" />

### Description

- Progressive development of the cradle design.
- Integration of Four-Bar Linkage Mechanism.
- Structural optimization.
- Final assembly verification before fabrication.

---

# 6. Four-Bar Linkage Mechanism

<img width="853" height="748" alt="Four Bar Linkage" src="https://github.com/user-attachments/assets/5bbe3e08-637a-48c4-b28f-36f6845c21f4" />

### Description

The Four-Bar Linkage Mechanism converts the rotational motion of the DC motor into smooth oscillatory rocking motion of the cradle.

Advantages:

- Smooth motion.
- Reduced vibration.
- Stable operation.
- Low maintenance.

---

# 7. System Flowchart

<img width="1024" height="1536" alt="Flow Chart" src="https://github.com/user-attachments/assets/b756bffd-7487-4bd2-9ed3-2c03ac0e7395" />

### Working Logic

1. Initialize ESP32, sensors, and motor driver.
2. Detect baby presence using IR sensor.
3. Measure temperature using DHT11.
4. Check temperature threshold.
5. If baby is present and temperature exceeds threshold:
   - Start DC motor.
   - Rock cradle using Four-Bar Linkage Mechanism.
   - Send Telegram notification.
6. Otherwise, keep cradle stationary.
7. Repeat monitoring continuously.

---

# 8. Circuit Diagram

<img width="1408" height="768" alt="Circuit Diagram" src="https://github.com/user-attachments/assets/d3a2eb3d-9a1a-4aa3-a95a-2b17f1702537" />

### Components Used

- ESP32 Development Board
- IR Sensor
- DHT11 Temperature Sensor
- L298N Motor Driver
- DC Motor
- Power Supply
- Connecting Wires

### Circuit Function

The ESP32 receives input from the IR sensor and DHT11 sensor. Based on the sensor data, the ESP32 controls the L298N motor driver, which operates the DC motor to rock the cradle. Telegram notifications are sent through the ESP32 Wi-Fi module.

---

# 9. Telegram Notification Output

<img width="757" height="424" alt="Telegram Output" src="https://github.com/user-attachments/assets/2a920e9c-2211-470f-b84c-d7b86f479029" />

### Description

- Displays cradle status.
- Sends parent notifications.
- Indicates rocking condition.
- Provides real-time monitoring updates.