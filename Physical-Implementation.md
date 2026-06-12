# 8. Physical Implementation

## 8.1 Prototype Development Stages

The Smart Baby Monitoring and Safety Cradle was developed through multiple stages including frame fabrication, circuit implementation, system integration, and final testing.

---

## Sprint 1 – Frame Fabrication and Initial Assembly

<img width="720" height="1280" alt="Sprint 1" src="https://github.com/user-attachments/assets/3efc001f-ff32-4137-a468-28cf52490e44" />

### Description

- Fabrication of the acrylic frame.
- Construction of the cradle base structure.
- Installation of support members.
- Preparation for mechanism integration.
- Verification of dimensions and stability.

---

## Sprint 2 – Circuit Design and Hardware Connections

<img width="1200" height="1600" alt="Sprint 2" src="https://github.com/user-attachments/assets/cee2acdb-fd2e-47e2-b03b-91515e3c1605" />

### Description

- Implementation of ESP32-based control circuit.
- Interfacing of IR sensor for baby presence detection.
- Integration of DHT11 temperature sensor.
- Connection of L298N motor driver.
- Wiring and testing of DC motor control.
- Verification of sensor readings and communication.

---

## Sprint 3 – Assembly and Integration of Mechanical and Electronic Components

<img width="1600" height="1200" alt="Sprint 3" src="https://github.com/user-attachments/assets/6267ec0f-fbb4-41b9-a591-3adc397decef" />

### Description

- Integration of electronic components with the cradle structure.
- Mounting of DC motor onto the Four-Bar Linkage Mechanism.
- Installation of ESP32, sensors, and motor driver.
- System-level testing of rocking motion.
- Verification of complete functionality.

---

## Final Prototype – Smart Baby Monitoring and Safety Cradle

<img width="1200" height="1600" alt="Final Project" src="https://github.com/user-attachments/assets/7db666ed-746f-47d5-bef2-a674fb53b70b" />

### Description

The final prototype consists of:

- ESP32 Microcontroller
- IR Sensor
- DHT11 Temperature Sensor
- L298N Motor Driver
- DC Motor
- Four-Bar Linkage Mechanism
- Acrylic Frame Structure
- Telegram Notification System

The system automatically detects baby presence and monitors surrounding temperature. When the baby is present and the temperature exceeds the predefined threshold value, the cradle starts rocking automatically and a Telegram notification is sent to parents.

---

## Working of the Prototype

1. IR sensor detects the presence of the baby.
2. DHT11 sensor measures ambient temperature.
3. ESP32 processes sensor inputs.
4. If baby is present and temperature exceeds the threshold value:
   - DC motor starts.
   - Four-Bar Linkage Mechanism rocks the cradle.
   - Telegram notification is sent to parents.
5. If the baby is absent or temperature is below threshold:
   - Cradle remains stationary.
6. The system continuously monitors the conditions and updates the user.

---

## Advantages of the Developed Prototype

- Automatic baby monitoring.
- Real-time temperature sensing.
- Smooth rocking using Four-Bar Linkage Mechanism.
- Telegram-based parent notifications.
- Low-cost implementation.
- Lightweight and portable design.
- Improved infant comfort and safety.
