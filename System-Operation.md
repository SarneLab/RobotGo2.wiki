## 4. System Operation

This section describes how the system operates as a whole during runtime, from initialization to continuous execution.

### Initialization Phase

Upon startup, the system initializes all hardware and software components, including:
- Communication channels with the Unitree SDK
- UWB state subscriptions
- Motion and obstacle-avoidance clients
- Camera input and vision pipeline
- Shared behavior state and control threads
- Initialization of a WebRTC server supporting voice-based gesture activation

Once initialization is complete, the system enters the default FOLLOW state.

### Runtime Execution

During runtime, the system operates continuously as a closed-loop process:
- Sensor inputs (UWB and vision) are updated asynchronously.
- The decision layer evaluates state transitions based on the current FSM state.
- Motion commands are generated and sent to the robot at a fixed control rate.
- Feedback actions are triggered based on behavioral state changes.

Each subsystem operates independently but is coordinated through the shared behavior state.

### Shutdown and Safety

The system supports controlled shutdown via UWB button input or external termination signals.  
Upon shutdown, motion commands are halted and active resources are released to ensure a safe stop.
