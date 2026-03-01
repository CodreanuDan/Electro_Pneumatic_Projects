# Electro_Pneumatic_Projects

## 1.Automated Pneumatic Welding & Transfer System
This project implements an automated industrial sequence for a two-stage welding process. The system manages two pneumatic cylinders (1A and 2A) representing welding stations and a DC motor (M1) used to transfer the workpiece between them.
The system is initiated via the `ON` button, triggering a precisely timed workflow:
* **Stage 1: First Weld (Piston 1A)**
    * Cylinder 1A extends and maintains pressure for **5 seconds**.
* **Stage 2: Piece Transfer (Motor M1)**
    * The **DC Motor (M1)** activates between the two welding sequences.
    * This transport mechanism moves the part from the first welding apparatus to the second.
* **Stage 3: Second Weld (Piston 2A)**
    * Cylinder 2A extends for its **5-second** welding cycle.
* **Status lamps for each stage:** 🟢🟡🔴
  
![Pneumatic and Electrical Schematic](Schematic.png)

### Safety & Pressure Monitoring
* **Pressure Sensor (STOPP):** The circuit includes a dedicated pressure monitoring unit.
* **Automatic Cut-off:** If the system pressure is exceeded or drops below safe operating parameters, the sensor interrupts the electrical circuit to protect the equipment.

### Bill of Materials (BOM)
| Designation | Component | Role |
| :--- | :--- | :--- |
| **1A, 2A** | Double Acting Cylinder | Welding Actuators |
| **1M, 2M** | 5/2-Way Solenoid Valve | Pneumatic Control |
| **M1** | DC Motor | Transfer Mechanism |
| **KT1, KT2, KT3**| Switch-off Delay Timers | Timing Logic (5s/10s/5s) |
| **STOPP** | Pressure Sensor | Safety Interlock |
| **Lamps** | Indicator Lights | Traffic Light Status (🟢🟡🔴) |
