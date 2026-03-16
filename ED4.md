# Product Architecture

Product architecture helps in dividing the complete system into smaller subsystems and understanding how these subsystems interact with each other.

For the **Smart Baby Cradle**, the system is divided into the following three subsystems.

---

## 1. Subsystem List

| Sl. No. | Subsystem |
|---|---|
| 1 | Rocking Mechanism Subsystem |
| 2 | Safety & Monitoring Subsystem |
| 3 | Frame & Support Subsystem |

---

## 2. Interaction Details

The interaction between subsystems is analyzed based on three criteria:

- **Spatial Interaction** – whether subsystems are physically connected
- **Data Interaction** – whether information/signals are exchanged
- **Material Interaction** – whether subsystems are materially or structurally related

### Subsystem 1 Interactions

| Interaction Type | Subsystem 2 | Subsystem 3 |
|---|---|---|
| Spatial | YES | YES |
| Data | YES | NO |
| Material | YES | YES |

### Subsystem 2 Interactions

| Interaction Type | Subsystem 1 | Subsystem 3 |
|---|---|---|
| Spatial | YES | YES |
| Data | YES | NO |
| Material | YES | YES |

### Subsystem 3 Interactions

| Interaction Type | Subsystem 1 | Subsystem 2 |
|---|---|---|
| Spatial | YES | YES |
| Data | NO | NO |
| Material | YES | YES |

---

## 3. Interpretation

From the interaction analysis:

- The **Rocking Mechanism Subsystem** interacts strongly with the **Safety & Monitoring Subsystem** because monitoring signals may influence the rocking action.
- The **Frame & Support Subsystem** provides structural support to both other subsystems.
- The frame subsystem does not directly exchange data, but it is spatially and materially connected to the full system.

This subsystem architecture helps in understanding how the cradle is organized into smaller functional units and how these units work together.

---

## 4. Learning Outcome

Through product architecture analysis, we learned:

- How to divide a product into meaningful subsystems
- How to identify interactions between subsystems
- The importance of spatial, data, and material interactions in engineering design
- How subsystem architecture improves system understanding and design planning