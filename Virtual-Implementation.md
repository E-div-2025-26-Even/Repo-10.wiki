# Design and Development

This section presents the design and development process of the **Smart Baby Monitoring and Safety Cradle**, including 2D drawings, 3D CAD models developed in Onshape, assembly views, Bill of Materials (BOM), circuit design, system flowchart, and Telegram notification output.

---

## 1. 2D Design Drawing

The 2D design drawing was prepared to define the dimensions and fabrication details of the cradle frame, supports, linkage components, and assembly structure.

### Side View Drawing

<img width="3887" height="3045" alt="2D Design" src="https://github.com/user-attachments/assets/8b35e5ac-f7bd-460c-a6a5-3f1a29d52c53" />

**Description**

- Detailed dimensions of cradle structure.
- Acrylic sheet cutting specifications.
- Linkage mounting locations.
- Reference drawing for fabrication.
- Used during manufacturing and assembly.

---

## 2. 3D CAD Models (Onshape)

The 3D model of the Smart Baby Monitoring and Safety Cradle was designed using **Onshape CAD Software**. The CAD model was developed to visualize the complete assembly, verify dimensions, and evaluate the Four-Bar Linkage Mechanism before fabrication.

### 3D Model – View 1

<img width="924" height="1226" alt="3D Model 1" src="https://github.com/user-attachments/assets/e46d148d-a424-4ba0-b499-32050e934773" />

### 3D Model – View 2

<img width="852" height="1249" alt="3D Model 2" src="https://github.com/user-attachments/assets/fa3d3b92-50b9-4608-a96a-cb1e3f788ae9" />

**Description**

- Developed using Onshape CAD software.
- Complete 3D representation of the cradle assembly.
- Integration of Four-Bar Linkage Mechanism.
- Verification of component placement and dimensions.
- Motor mounting arrangement for rocking operation.
- Structural validation before fabrication.

---

## 3. Exploded Assembly View

The exploded view illustrates all components of the cradle and their assembly sequence.

<img width="1115" height="575" alt="Exploded View" src="https://github.com/user-attachments/assets/3cfcc707-fae0-4089-8778-78d4866f0782" />

**Description**

- Displays all individual components.
- Shows assembly sequence.
- Simplifies fabrication and maintenance.
- Identifies linkage and support members.
- Helps visualize component relationships.

---

## 4. Bill of Materials (BOM)

The Bill of Materials was prepared to estimate material requirements and manufacturing cost.

<img width="887" height="1028" alt="BOM" src="https://github.com/user-attachments/assets/29fb6361-cc65-4208-aa94-90994640eb1e" />

**Materials Included**

- Acrylic Sheets
- Aluminium C-Channel
- Nylon Rods
- Ball Bearings
- Screws and Washers
- Foam Sheet
- Linkage Components

---

## 5. Onshape CAD Design Development Stages

The cradle model was developed progressively in Onshape CAD software. Multiple iterations were created to optimize the frame structure, linkage arrangement, and component placement before fabrication.

### Stage 1

<img width="1877" height="801" alt="CAD Stage 1" src="https://github.com/user-attachments/assets/c830a080-c699-4790-9dc8-17758b37f3fd" />

### Stage 2

<img width="1870" height="799" alt="CAD Stage 2" src="https://github.com/user-attachments/assets/4b952520-1f37-4791-8468-dc3750fec733" />

### Stage 3

<img width="1907" height="836" alt="CAD Stage 3" src="https://github.com/user-attachments/assets/2c2287f2-20ff-4b52-a70e-e03046e5a781" />

### Stage 4

<img width="1909" height="828" alt="CAD Stage 4" src="https://github.com/user-attachments/assets/21df7ec1-a839-4dda-8a09-70d21f601aa8" />

### Stage 5

<img width="1910" height="787" alt="CAD Stage 5" src="https://github.com/user-attachments/assets/d9d1e0dc-105a-49cb-b22a-fe293b814f64" />

### Final CAD Assembly

<img width="1911" height="839" alt="Final CAD" src="https://github.com/user-attachments/assets/30855b6c-2bca-4021-805b-83c3c7c9cdd4" />

**Description**

- Progressive development of the cradle model.
- Integration of Four-Bar Linkage Mechanism.
- Structural optimization and refinement.
- Verification of component placement.
- Final assembly validation before fabrication.

**Outcome**

The final Onshape model accurately represents the fabricated prototype and was used as a reference during manufacturing and assembly.

---

## 6. Four-Bar Linkage Mechanism

The Four-Bar Linkage Mechanism converts the rotational motion of the DC motor into smooth oscillatory motion required for rocking the cradle.

<img width="853" height="748" alt="Four Bar Linkage" src="https://github.com/user-attachments/assets/5bbe3e08-637a-48c4-b28f-36f6845c21f4" />

**Advantages**

- Smooth rocking motion.
- Reduced vibration.
- Stable operation.
- Low maintenance.
- Simple mechanical construction.

---

## 7. System Flowchart

The flowchart represents the working logic of the Smart Baby Monitoring and Safety Cradle.

<img width="1024" height="1536" alt="Flow Chart" src="https://github.com/user-attachments/assets/b756bffd-7487-4bd2-9ed3-2c03ac0e7395" />

**Working Logic**

1. Initialize ESP32, sensors, and motor driver.
2. Detect baby presence using the IR sensor.
3. Measure ambient temperature using DHT11.
4. Compare temperature with the threshold value.
5. If baby is present and temperature exceeds the threshold:
   - Start the DC motor.
   - Rock the cradle using the Four-Bar Linkage Mechanism.
   - Send Telegram notification to parents.
6. Otherwise, keep the cradle stationary.
7. Continue monitoring continuously.

---

## 8. Circuit Diagram

The circuit diagram shows the interconnection of the ESP32, sensors, motor driver, and DC motor.

<img width="1408" height="768" alt="Circuit Diagram" src="https://github.com/user-attachments/assets/d3a2eb3d-9a1a-4aa3-a95a-2b17f1702537" />

**Components Used**

- ESP32 Development Board
- IR Sensor
- DHT11 Temperature Sensor
- L298N Motor Driver
- DC Geared Motor
- Power Supply
- Connecting Wires

**Circuit Function**

The ESP32 receives input from the IR sensor and DHT11 sensor. Based on sensor readings, the ESP32 controls the L298N motor driver, which drives the DC motor to rock the cradle. Telegram notifications are sent through the ESP32 Wi-Fi module.

---

## 9. Telegram Notification Output

The Telegram Bot provides real-time updates to parents regarding cradle operation.

<img width="757" height="424" alt="Telegram Output" src="https://github.com/user-attachments/assets/2a920e9c-2211-470f-b84c-d7b86f479029" />

**Features**

- Displays cradle status.
- Sends parent notifications.
- Indicates rocking condition.
- Provides temperature alerts.
- Enables remote monitoring and supervision.