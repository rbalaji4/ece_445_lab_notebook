# Week 8 (04-20-2026 - 04-26-2026)

## Date: 04-21-2026

**Objective:**
- Resolve PCB brownout issue caused by servo motor movement.

**Work Done:**
- Investigated the cause of MCU brownouts during tilt servo operation.
- Separated the 3.3V logic rail from the 6V servo rail so that motor current spikes would not directly affect the MCU supply.
- Verified that the MCU remained powered when the servos were connected and receiving PWM signals.

**Results / Observations:**
- The MCU became much more stable after reducing the dependency between the logic rail and servo power rail.
- Pan servo operation was reliable.
- Tilt servo operation improved, but still required careful movement due to the weight of the solar panel.

**Issues / Debugging:**
- The tilt servo still experienced higher mechanical load than the pan servo because it had to lift the panel against gravity.
- Sudden movements caused larger current spikes.

**Next Steps:**
- Continue modifying the control algorithm so that pan and tilt movements occur slowly and one at a time.


## Date: 04-23-2026

**Objective:**
- Improve actuation stability by changing servo movement logic.

**Work Done:**
- Modified the tracking code so that only one servo moves at a time.
- Added slower incremental movement to reduce current draw during repositioning.
- Tested pan and tilt movement separately before enabling full tracking behavior.

**Results / Observations:**
- Moving the servos one at a time reduced the chance of voltage dips.
- Slow movement made the system more stable and prevented sudden mechanical loading.
- The panel was still able to reposition accurately even with slower movement.

**Issues / Debugging:**
- The system responds more slowly, but this is acceptable because the sun moves slowly throughout the day.
- Tilt movement remains the limiting factor because it requires more torque than pan movement.

**Next Steps:**
- Run the full tracking algorithm using the updated movement logic.
- Prepare the system for final verification and demo testing.


## Date: 04-25-2026

**Objective:**
- Perform full-system pre-demo testing.

**Work Done:**
- Ran the complete SolarTrack system with the PCB, LDR array, servos, power system, and communication/debugging output.
- Verified that the eight LDR sensors were producing usable ADC readings.
- Verified that the panel could move toward the highest light intensity and stop near the optimal position.
- Checked wiring harnesses and secured loose connections before the final demo.

**Results / Observations:**
- The system successfully tracked the light source using the updated algorithm.
- The panel movement was smoother and more stable than previous versions.
- The PCB successfully supported the main system components during operation.
- Debugging output helped confirm sensor readings and servo commands.

**Issues / Debugging:**
- Some small sensor fluctuations were still observed, but the deadband and averaging prevented unnecessary movement.
- Mechanical loading on the tilt axis remained a concern, but the system was stable enough for demo conditions.

**Next Steps:**
- Finalize demo setup.
- Prepare explanation of sensing, actuation, power, and communication subsystems for the final demo.
