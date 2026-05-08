# Week 2 (03-02-2026 - 03-08-2026)


## Date: 03-03-2026

**Objective:**
- Integrate all 4 LDRs.

**Work Done:**
- Connected LDRs to GPIO32, 33, 34, 35 on the MCU (ESP32).
- Verified independent ADC readings.

**Results / Observations:**
- All sensors are functional.
- We are seeing a slight variation in baseline values of the ADC readings.

**Issues / Debugging:**
- We are seeing a slight mismatch in the readings from the sensors, probably due to slight manufacturing variations.

**Next Steps:**
- Need to switch to using relative comparisons instead of absolute values from the sensors.


## Date: 03-05-2026

**Objective:**
- Implement directional logic for sensing direction of light source.

**Work Done:**
- Computed left\_mean = TL + BL, right\_mean = TR + BR
	- TL: Top Left
	- BL: Bottom Left
	- TR: Top Right
	- BR: Bottom Right
- Implemented an algorithm to compare differences to determine direction.

**Results / Observations:**
- We are seeing that the LDR system correctly identifies brighter side.
- This will be used for the breadboard demo.

**Issues / Debugging:**
- Large value swings could potentially lead to unstable movement of the panel, which could subsequently lead to a spike in current draw.

**Next Steps:**
- Need to add further filtering to prevent abrupt and erratic movement of the panel.


## Date: 03-07-2026

**Objective:**
- Reduce noise in sensor readings.

**Work Done:**
- Implemented averaging over multiple ADC samples.

**Results / Observations:**
- The noise levels were significantly reduced.
- The system responds slightly slower, but this is okay since we need to motor to move extremely slowly anyway for our application.

**Issues / Debugging:**
- There is a tradeoff between responsiveness and stability.

**Next Steps:**
- Need to tune averaging window size to find a balance between stability, responsiveness, and power-draw.