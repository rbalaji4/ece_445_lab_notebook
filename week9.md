# Week 9 (04-27-2026 - 05-03-2026)

## Date: 04-27-2026

**Objective:**
- Final preparation for the project demo.

**Work Done:**
- Performed final checks on the PCB, LDR wiring, servo wiring, and power connections.
- Verified that the system starts correctly, calibrates to its midpoint, and begins tracking.
- Tested the web dashboard and telemetry output to confirm that system behavior could be monitored.
- Cleaned up wiring and ensured that the project was presentable for the final demonstration.

**Results / Observations:**
- The system was ready for the final demo.
- The tracking behavior was stable and repeatable.
- The system could demonstrate the main project objective: autonomous solar panel repositioning.

**Issues / Debugging:**
- No major issues remained before the demo.
- Minor concerns remained about long-term outdoor durability and tilt servo load, but these did not prevent demonstration.

**Next Steps:**
- Complete the final demo on 04-28-2026.
- Record final observations and results for the final report.


## Date: 04-28-2026

**Objective:**
- Complete the final demo of SolarTrack.

**Work Done:**
- Demonstrated the full SolarTrack system.
- Showed the integrated operation of the LDR sensing array, ESP32 control algorithm, servo-based actuation, power regulation, and monitoring system.
- Demonstrated that the panel could reposition itself based on light direction.
- Explained the design changes made throughout the project, including the move from four LDRs to eight LDRs and the improvements made to reduce brownouts.

**Results / Observations:**
- The final demo was successful.
- The system demonstrated autonomous tracking behavior.
- The panel moved toward the stronger light source and avoided unstable oscillations.
- The project successfully showed the major functionality expected from the final prototype.

**Issues / Debugging:**
- No major failures occurred during the demo.
- The system still has room for improvement in mechanical robustness and long-term outdoor reliability.

**Next Steps:**
- Use the final demo results and testing data to complete the final report.
- Summarize system performance, cost analysis, accomplishments, uncertainties, ethical considerations, and future work.


## Date: 04-30-2026

**Objective:**
- Analyze final system performance and prepare report figures.

**Work Done:**
- Organized outdoor testing data comparing the fixed solar panel and the tracking solar panel.
- Generated plots for fixed-panel energy output and tracking-panel net captured energy.
- Accounted for repositioning losses to determine the net benefit of the tracking system.
- Began writing the design verification section of the final report.

**Results / Observations:**
- The tracking system produced approximately 199 Wh of net energy, while the fixed-position panel produced approximately 146 Wh.
- This resulted in a net gain of about 53 Wh.
- The tracking system showed a 36.3% improvement in total harvested energy and a 17.6% improvement in peak power output.

**Issues / Debugging:**
- Needed to clearly explain that tracking consumes some energy, but the additional harvested energy is much larger than the actuation overhead.
- Needed to make sure figures and discussion matched the final measured data.

**Next Steps:**
- Complete the design verification section.
- Finish cost analysis and conclusion sections of the final report.


## Date: 05-02-2026

**Objective:**
- Finalize report sections and complete documentation.

**Work Done:**
- Completed final report writing for cost analysis and conclusion sections.
- Documented the parts cost, machine shop labor estimate, and student labor estimate.
- Wrote the conclusion sections covering accomplishments, uncertainties, ethical considerations, and future work.
- Reviewed the final report for consistency across the design, verification, costs, and conclusion sections.

**Results / Observations:**
- The final report now describes the full SolarTrack system from initial design through verification.
- The report clearly explains that SolarTrack achieved its main goal of improving energy harvesting through autonomous repositioning.
- Future work was identified, including improved mechanical design, better weatherproofing, larger-scale testing, and a more advanced control algorithm.

**Issues / Debugging:**
- Needed to ensure that the report used consistent figure numbers and terminology.
- Needed to make sure performance results were stated consistently throughout the report.

**Next Steps:**
- Perform a final proofreading pass.
- Submit the final report and update the lab notebook with final demo and reporting entries.