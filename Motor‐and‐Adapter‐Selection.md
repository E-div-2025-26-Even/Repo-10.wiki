# 7. Motor Selection and Adapter Calculations

## 7.1 Motor Selection

### Assumptions

Weight of cradle assembly = 1.5 kg

Distance from linkage pivot to center of load = 0.08 m

Gravitational acceleration = 9.81 m/s²

### Torque Calculation

F = m × g

F = 1.5 × 9.81

F = 14.715 N

T = F × d

T = 14.715 × 0.08

T = 1.177 Nm

Required Torque ≈ 1.2 Nm

### Selected Motor

12V DC Geared Motor

Typical Torque = 2 Nm

Since,

2 Nm > 1.2 Nm

Therefore, the selected motor can safely drive the Four-Bar Linkage Mechanism and provide smooth rocking motion for the cradle.

---

## 7.2 Motor Driver Selection

### Selected Driver

L298N Motor Driver

### Reasons for Selection

- Compatible with ESP32.
- Supports bidirectional motor control.
- Easy PWM speed control.
- Low-cost and readily available.
- Suitable for DC motor applications.

---

## 7.3 Adapter Selection Calculation

### Component Power Requirements

| Component | Voltage | Current |
|------------|----------|----------|
| DC Geared Motor | 12 V | 1.0 A |
| ESP32 | 5 V | 0.25 A |
| IR Sensor | 5 V | 0.02 A |
| DHT11 Sensor | 5 V | 0.01 A |
| L298N Driver | 5 V | 0.10 A |

### Total Current Requirement

I = 1.0 + 0.25 + 0.02 + 0.01 + 0.10

I = 1.38 A

### Adding 25% Safety Margin

Required Current

= 1.38 × 1.25

= 1.73 A

### Selected Adapter

12V, 2A DC Adapter

Since,

2A > 1.73A

The selected adapter is sufficient to power the complete Smart Baby Monitoring and Safety Cradle system safely and reliably.

---

## Conclusion

A 12V DC Geared Motor with a torque rating of 2 Nm and an L298N Motor Driver were selected for the rocking mechanism. A 12V, 2A adapter is sufficient to power the ESP32, sensors, motor driver, and DC motor while maintaining a safe operating margin.