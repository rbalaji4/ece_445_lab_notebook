# Week 3 (03-09-2026 - 03-15-2026)


## Date: 03-09-2026

**Objective:**
- Integrate sensing with control loop with the motor for the Breadboard Demo.

**Work Done:**
- Combined ADC reading with servo control logic.
- Implemented basic 1-axis movement response as proof of concept.

**Results / Observations:**
- The system responds to light direction.
	- This can be verified by using a flashlight or covering one or more of the LDRs.
- The movement of the servo is jerky.

**Issues / Debugging:**
- Currently, we don't have any damping or stabilization for the movement of the panel.

**Next Steps:**
- Need to implement a deadband to smooth the movement of the panel.


## Date: 03-10-2026

**Objective:**
- Reduce oscillations to stabilize servo movement.

**Work Done:**
- Added deadband threshold for movement for smoothing.

**Results / Observations:**
- The oscillations reduced significantly, which led to a smoother movement.

**Issues / Debugging:**
- There is a slight delay in response from the servo.

**Next Steps:**
- Need to tune the threshold value to find a balance between smoothness and responsiveness.


## Date: 03-12-2026

**Objective:**
- Test continuous operation

**Work Done:**
- Ran the system over an extended period of time

**Results / Observations:**
- The system was mostly stable but we still observed the occasional jitter

**Issues / Debugging:**
- This jitter is probably coming from sensor noise or small fluctuations

**Next Steps:**
- Need to further refine control logic to smooth out this behavior