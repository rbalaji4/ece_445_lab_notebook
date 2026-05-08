# Week 4 (03-23-2026 - 03-29-2026)


## Date: 03-24-2026

**Objective:**
- Solder components onto the first PCB revision.

**Work Done:**
- Soldered MCU (ESP32), USB-C port, and USB-UART controller onto the PCB.
- Soldered buck-converters and other components to test MCU communication as well as the different voltage rails on our PCB.

**Results / Observations:**
- We did not see any voltage readings on our 6V and 3.3V rails.
- We were also unable to detect the MCU through Arduino IDE.

**Issues / Debugging:**
- We realized that the trace widths were too thin for our voltage rails.
	- This would have caused the traces to instantly burn out if we directly connected the servos without testing.

**Next Steps:**
- Need to increase trace widths for our buck converter rails.


## Date: 03-26-2026

**Objective:**
- Increase LDR count for advanced tracking algorithm.

**Work Done:**
- Increased LDR count from 4 to 8
	- 4 on the base, one on each corner: GPIO32, 33, 34, 35 on the MCU.
	- 4 on the panel, one on each corner: GPIO27, 39, 14, 36 on the MCU.

**Results / Observations:**
- ADC readings using the breadboard confirmed that all LDRs are functioning properly.

**Issues / Debugging:**
- Nothing notable.

**Next Steps:**
- Need to implement advanced tracking algorithm using enhanced sensor suite.
- Need to figure out how to make the panel stop moving instead of moving until hitting the frame's boundary.


## Date: 03-28-2026

**Objective:**
- Implement tracking algorithm to stop panel movement at optimal position.

**Work Done:**
- Used all 8 LDR ADC readings to track the panel to the optimum position and stop.

**Results / Observations:**
- The panel stops at a certain point instead of moving to the boundary of the frame.

**Issues / Debugging:**
- We are seeing that the panel does not accurately track the light source and is always pointing the wrong direction.

**Next Steps:**
- Need to track the panel in accordance to the readings from the base LDR ADC readings and calibrate the servos accordingly before beginning movement.