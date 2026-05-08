# Week 5 (03-30-2026 - 04-05-2026)


## Date: 03-31-2026

**Objective:**
- Solder components onto the second PCB revision.

**Work Done:**
- Soldered MCU (ESP32), USB-C port, and USB-UART controller onto the PCB.
- Soldered buck-converters and other components to test MCU communication as well as the different voltage rails on our PCB.

**Results / Observations:**
- We did not see any voltage readings on our 6V and 3.3V rails.
- We were, however, able to detect the MCU through the Arduino IDE this time.

**Issues / Debugging:**
- We were using buck converters from a lesser known company with poor documentation. Hence, we were unable to debug with this component.

**Next Steps:**
- Need to replace those components with better components from TI that have better documentation.


## Date: 04-02-2026

**Objective:**
- Implement panel calibration at the beginning of the program.

**Work Done:**
- Set baseline (calibration) position of the panel that aligns with the base.

**Results / Observations:**
- We saw that every time the program started, the panel properly calibrated itself to correctly move to the midpoint of operation before proceeding to track the light. source

**Issues / Debugging:**
- Despite proper calibration, the panel was always offset from the light source.

**Next Steps:**
- Need to determine appropriate offset for panel movement for accurate tracking.


## Date: 04-04-2026

**Objective:**
- Fix tracking algorithm to track the light source accurately and precisely.

**Work Done:**
- Determined accurate offset for both pan and tilt servos for accurate tracking.

**Results / Observations:**
- We saw that the panel was able to succesfully track the light source.

**Issues / Debugging:**
- Tracking algorithm was not sensitive for smaller movements, which is critical.

**Next Steps:**
- Need to improve sensitivity of tracking algorithm to account for subtle changes throughout the course of a day.