# Week 1 (02-24-2026 - 03-01-2026)


## Date: 02-25-2026

**Objective:**
- Interface LDR with ESP32 ADC and verify readings.

**Work Done:**
- Wired the LDR in a voltage divider configuration.
- Connected it to GPIO34 (ADC pin).
- Implemented serial output for analog readings via the Serial monitor of the Arduino IDE.

**Results / Observations:**
- ADC values change with light intensity.
- Baseline readings are stable but we are observing some small fluctuations.

**Issues / Debugging:**
- We are seeing some noise in the ADC readings (~±20 units).

**Next Steps:**
- Need to implement averaging/filtering to resolve issues with noise.


## Date: 02-27-2026

**Objective:**
- Validate ADC readings under different lighting conditions.

**Work Done:**
- Tested LDR using ambient light and flashlight.
- Logged continuous ADC values.

**Results / Observations:**
- We are seeing a clear distinction between different lighting conditions conditions.
- We are still seeing a minor jitter in the values logged.

**Issues / Debugging:**  
- Sensor noise could impact control logic.

**Next Steps:**
- Need to explore smoothing techniques to further reduce noise and jitter.


## Date: 02-29-2026

**Objective:**
- Design approach for multi-LDR directional sensing.

**Work Done:**
- Defined quadrant-based LDR layout.
- Planned mean differential comparison method.

**Results / Observations:**
- The direction to move the panel can be inferred using left-right and top-bottom differences and means.

**Issues / Debugging:**
- LDR calibration differences may affect accuracy.

**Next Steps:**
- Need to implement multi-sensor reading for more robust and accurate sensing stack.