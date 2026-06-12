# 8. Physical Implementation

## 8.1 Prototype Development Stages

The Smart Baby Monitoring and Safety Cradle was developed in multiple stages. The implementation involved fabrication of the acrylic frame, assembly of the Four-Bar Linkage Mechanism, integration of the DC motor, installation of sensors, and testing of the ESP32-based control system.

---

## Sprint 1 – Initial Frame Assembly

<img width="720" height="1280" alt="Sprint 1" src="https://github.com/user-attachments/assets/3efc001f-ff32-4137-a468-28cf52490e44" />

### Description

- Fabrication of the acrylic frame structure.
- Installation of side supports and base frame.
- Initial assembly of linkage mounting points.
- Verification of dimensions and stability.

---

## Sprint 2 – Four-Bar Linkage Integration

<img width="1200" height="1600" alt="Sprint 2" src="https://github.com/user-attachments/assets/cee2acdb-fd2e-47e2-b03b-91515e3c1605" />

### Description

- Assembly of the Four-Bar Linkage Mechanism.
- Installation of nylon rods and bearings.
- Alignment of moving links.
- Testing of rocking motion manually.

---

## Sprint 3 – Motor and Electronics Integration

<img width="1600" height="1200" alt="Sprint 3" src="https://github.com/user-attachments/assets/6267ec0f-fbb4-41b9-a591-3adc397decef" />

### Description

- Integration of DC motor and L298N motor driver.
- Mounting of ESP32 controller.
- Connection of IR sensor and DHT11 sensor.
- Preliminary testing of automated rocking operation.

---

## Final Prototype

<img width="1200" height="1600" alt="Final Project" src="https://github.com/user-attachments/assets/7db666ed-746f-47d5-bef2-a674fb53b70b" />

### Description

The final prototype consists of:

- ESP32 microcontroller for system control.
- IR sensor for baby presence detection.
- DHT11 sensor for temperature monitoring.
- DC motor with Four-Bar Linkage Mechanism for rocking motion.
- L298N motor driver for motor control.
- Telegram notification system for parent alerts.
- Acrylic frame structure for lightweight and portable design.

---

## Working of the Prototype

1. The IR sensor continuously detects baby presence.
2. The DHT11 sensor monitors surrounding temperature.
3. ESP32 processes sensor data.
4. If the baby is present and the temperature exceeds the threshold value:
   - DC motor starts.
   - Four-Bar Linkage Mechanism generates rocking motion.
   - Telegram notification is sent to parents.
5. If the temperature is below the threshold or baby is absent:
   - Cradle remains stationary.
6. The system continuously monitors conditions and updates the user.

---

## Advantages of the Developed Prototype

- Automatic baby monitoring.
- Smooth and controlled rocking motion.
- Real-time Telegram notifications.
- Low-cost implementation.
- Lightweight acrylic structure.
- Easy maintenance and operation.
- Improved infant comfort and safety.