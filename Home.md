# RobotGo2 Wiki

This wiki provides a structured and in-depth description of the **RobotGo2** project, focusing on system architecture, decision logic, and runtime behavior.

The project implements a behavior-based control system for the Unitree Go2 robot, combining **UWB-based following** with **vision-based target approach**. The documentation is organized to reflect the system’s design philosophy, from high-level architecture down to concrete behavioral logic.

## How to Navigate This Wiki

- **System Architecture** Describes the overall system structure, data flow, and separation between perception, decision-making, and execution.

- **Algorithm Design** Explains the core behavioral logic, including the finite state machine (FOLLOW / APPROACH / HOLD), control strategies, and stabilization mechanisms.

- **System Operation** Covers how the system runs in practice, including initialization, runtime execution, and shutdown behavior.

- **Execution Instructions** Covers the setup and execution process for the Unitree Go2 project, including remote control via Ethernet and onboard execution.

- **Limitations** Discusses known constraints and design trade-offs of the current implementation.

- **Future Work** Outlines potential extensions and improvements enabled by the existing architecture.

This wiki is intended to complement the project README by providing deeper technical insight into the system’s design and behavior.