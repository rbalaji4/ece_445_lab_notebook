# Week 7 (04-13-2026 - 04-19-2026)


## Date: 04-14-2026

**Objective:**
- Solder components onto the third PCB revision.

**Work Done:**
- Soldered MCU (ESP32), USB-C port, and USB-UART controller onto the PCB.
- Soldered buck-converters and other components to test MCU communication as well as the different voltage rails on our PCB.

**Results / Observations:**
- We are seeing correct voltage readings on our 6V and 3.3V rails.
- We are also able to detect the MCU through the Arduino IDE.

**Issues / Debugging:**
- Nothing notable.

**Next Steps:**
- Need to connect the servos and LDRs for testing and check functionality with the PCB.


## Date: 04-16-2026

**Objective:**
- Validate LDR and servo functionality on PCB.

**Work Done:**
- Connected LDRs and Servos to the PCB.
- Ran the program through the PCB.

**Results / Observations:**
- We are seeing that the program,at its current state, causes too much fluctuation in the voltage to the MCU, causing it to brown-out when the motors are being moved.

**Issues / Debugging:**
- The spikes in power when the motors move cause the MCU to brown-out.

**Next Steps:**
- Need to make changes to the code to move the motors slowly to avoid sudden spikes in power.


## Date: 04-18-2026

**Objective:**
- Change the code to move the motors very slowly.

**Work Done:**
- Made changes to make the panel move at a rate no more than 1 degree per second.

**Results / Observations:**
- Pan motor works as expected, not causing the MCU to brown-out.
- The tilt motor, when moved, causes the MCU to brown-out.

**Issues / Debugging:**
- The weight of the panel, which is working against the motor, causes the tilt motor to still brown-out the MCU.

**Next Steps:**
- Need to make changes to the code to move the motors one at a time.
- Need to separate the 3.3V and 6V rails from the source 12V rail to avoid 3.3V dependency on 6V rail.