# Temperature-Controlled Two-Level Fan System (`temperature-controlled-fan`)

An automated analog thermal-control circuit developed for the **Analog Circuits Lab** at the National Institute of Technology Calicut. The system monitors ambient temperature using a 10 kΩ NTC thermistor and sequentially activates two independent 12 V DC cooling fans across two adjustable voltage thresholds.

## Bill of Materials
* **Temperature Sensor:** 10 kΩ NTC Thermistor (×1)
* **Comparator IC:** LM358 Dual Operational Amplifier (×1)
* **Switching Stage:** IRF540N N-Channel Power MOSFETs (×2)
* **Threshold Adjustment:** 10 kΩ Potentiometers (×2)
* **Resistors:** 4.7 kΩ (voltage divider), 100 Ω (gate resistors), 10 kΩ (gate pull-down), 1 kΩ (LED current limiting)
* **Actuators & Indicators:** 12 V DC Cooling Fans (×2), Status LEDs (×2)
* **Power Supply:** 12 V DC

## Circuit Architecture & Working Principle
1. **Temperature Sensing Stage:** The 10 kΩ NTC thermistor is connected in series with a 4.7 kΩ resistor across a 12 V DC supply. As ambient temperature rises, the thermistor's resistance drops, increasing the voltage at the divider junction (`TEMP`).
2. **Dual-Threshold Comparison:** The `TEMP` voltage feeds the non-inverting inputs (`+`) of both op-amp sections inside the **LM358**, while two 10 kΩ potentiometers set separate reference voltages at the inverting inputs (`-`) for low and high temperature thresholds.
3. **Sequential MOSFET Switching:**
   * **Normal Temperature:** Both comparators output LOW; both fans stay OFF.
   * **Level 1 Threshold:** Comparator A switches HIGH, driving the first **IRF540N** MOSFET through a 100 Ω gate resistor to turn ON **Fan 1** (medium cooling).
   * **Level 2 Threshold:** Comparator B switches HIGH as temperature rises further, activating the second **IRF540N** MOSFET to turn ON **Fan 2** alongside Fan 1 for maximum airflow.

## Applications
* Automated thermal management for power supply units, computer cabinets, battery enclosures, and industrial control panels.

## Documentation
* See [`temparature controlled fan.docx`](./temparature%20controlled%20fan.docx) in this repository for the full lab report, schematic diagram, and LM358 / IRF540N pinout diagrams.
