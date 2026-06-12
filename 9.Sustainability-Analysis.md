# Sustainability Analysis

## 1. Embodied Energy Calculation

Embodied energy is the total energy required to manufacture and process materials used in the prototype. It is used to evaluate the environmental impact of the system.

### Material-wise Embodied Energy

| Sl. No | Material | Quantity | Volume (m³) | Unit Embodied Energy (MJ/m³) | Total Embodied Energy (MJ) |
|--------|----------|----------|-------------|------------------------------|---------------------------|
| 1 | Acrylic Sheet | 1 | 0.016753 | 117 | 1.9601 |
| 2 | Stud (8 mm) | 2 | 0.00003024 | 150 | 0.0045 |
| 3 | Foam Sheet | 1 | 0.002961 | 180 | 0.5324 |
| 4 | Nylon Rod | 1 | 0.00006072 | 200 | 0.0060 |
| 5 | Nut & Bolt Assembly | 30 | 4.254 × 10⁻⁵ | 240 | 0.0128 |

### Total Embodied Energy

| Parameter | Value |
|------------|--------|
| Total Embodied Energy | **2.5159 MJ** |

---

## 2. Alternative Material Analysis

To improve sustainability, alternative eco-friendly materials are considered.

| Existing Material | Alternative Material | Energy Reduction (%) |
|------------------|---------------------|----------------------|
| Acrylic Sheet | Recycled Plastic | 36% |
| Stud | Aluminum | 5% |
| Foam Sheet | Cork Board | 37.5% |
| Nylon Rod | Recycled Aluminum | 25% |
| Nut & Bolt | Stainless Steel | 66.6% |

### Average Reduction

| Parameter | Value |
|------------|--------|
| Overall Embodied Energy Reduction | **34%** |

---

## 3. Reduced Embodied Energy Calculation

| Parameter | Value |
|------------|--------|
| Original Embodied Energy | 2.5159 MJ |
| Reduction Factor | 34% |
| Energy Saved | 0.8553 MJ |
| Final Embodied Energy | **1.6606 MJ** |

---

## 4. Power Consumption Analysis

### Component-wise Power Consumption

| Component | Voltage (V) | Current (A) | Power (W) |
|------------|------------|-------------|-----------|
| ESP32 | 5 | 0.25 | 1.25 |
| IR Sensor | 5 | 0.02 | 0.10 |
| DHT11 Sensor | 5 | 0.0025 | 0.0125 |
| Wi-Fi Module | 5 | 0.30 | 1.50 |
| DC Motor (60 RPM) | 12 | 0.50 | 6.00 |

### Total Power Consumption

| Parameter | Value |
|------------|--------|
| Total Power | **8.86 W (~9 W)** |

---

## 5. Sustainability Summary

### Environmental Impact

| Parameter | Observation |
|------------|------------|
| Material Recyclability | High (Acrylic, Aluminum, Nylon) |
| Energy Consumption | Low (≈ 9 W) |
| Embodied Energy | 2.5159 MJ |
| Optimized Embodied Energy | 1.66 MJ |

---

### Economic Sustainability

| Factor | Benefit |
|--------|--------|
| Material Cost | Low-cost acrylic and nylon |
| Electronics Cost | ESP32 and sensors are affordable |
| Maintenance | Minimal |

---

### Social Sustainability

| Factor | Benefit |
|--------|--------|
| Baby Safety | Improved monitoring |
| Parental Assistance | Telegram notifications |
| Automation | Reduces manual effort |

---

## 6. Final Conclusion

| Parameter | Result |
|------------|--------|
| Original Embodied Energy | 2.5159 MJ |
| Optimized Embodied Energy | 1.6606 MJ |
| Reduction Achieved | 34% |
| Power Consumption | ~9 W |

---

### Final Statement

The Smart Baby Monitoring and Safety Cradle demonstrates an energy-efficient and environmentally responsible design. The system achieves a significant reduction in embodied energy (34%) through alternative material selection while maintaining functional performance and structural integrity.