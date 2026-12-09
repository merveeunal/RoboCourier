# RoboCourier Project Progress

## Timeline

The week numbers below follow the academic calendar. The current week is Academic Week 11, and the target for project completion is Academic Week 14.

| Academic Week | Planned Work | Status |
| --- | --- | --- |
| 11 | Finalize the proposal, block diagram, and pin assignments. Organize the GitHub repository. Set up the STM32 project with CMSIS in Keil and start testing the Bluetooth UART connection. | In progress |
| 12 | Assemble the drivetrain. Test motor PWM, wheel encoders, distance sensing over I²C, ADC readings from the optical sensor, and the STOP button interrupt. Verify that the robot can drive and stop when it detects an obstacle. | Planned |
| 13 | Use distance readings to update a small grid map. Test A* route planning and check that the robot can replan when an obstacle blocks its route. Test the four reflective station markers separately. | Planned |
| 14 | Combine navigation with station recognition and return to HOME. Test a complete delivery and check the final approach with a station shifted by 5 cm. Finish the circuit schematic, final report, slides, and GitHub documentation. | Planned |

## Weekly Log

### Academic Week 11

- Contributors — Nazan Kılıç
- Work completed — Prepared the project proposal and system architecture. Created the GitHub repository and started adding the project documentation.
- Test status — The first hardware tests are planned.
- Next step — Program the STM32 with ST-Link and check that it receives a station command from the phone through the HC-05 over UART.
