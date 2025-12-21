## 1. High-Level Overview

The system is designed as a **modular real-time architecture** that separates perception, decision-making, and motion execution into distinct components operating concurrently. Rather than coupling sensing directly to actuation, the architecture introduces a centralized behavioral state that coordinates multiple asynchronous data sources.

Visual perception and UWB state updates are processed in parallel and feed into a lightweight decision layer responsible for updating the robot’s behavioral intent. Motion commands are executed in a dedicated control thread, ensuring stable and responsive actuation regardless of perception latency. Auxiliary feedback mechanisms, such as audio cues and gestures, are handled asynchronously to avoid blocking the main control flow.

This architectural separation enables clear responsibility boundaries, predictable real-time behavior, and extensibility, allowing additional sensing or behaviors to be integrated without impacting core motion control.

The following diagram illustrates the high-level separation between perception, decision-making, and execution.

```mermaid
flowchart LR
    subgraph Perception
        CAM[Camera]
        UWB[UWB State]
    end

    subgraph Decision
        VISION[Vision Pipeline]
        FSM[Behavior State]
    end

    subgraph Execution
        MOTION[Motion Controller]
        FEEDBACK[Audio / Gesture]
    end

    CAM --> VISION
    UWB --> FSM
    VISION --> FSM
    FSM --> MOTION
    FSM --> FEEDBACK
```

## 2. Core Components & Responsibilities

This section describes the main system components, their responsibilities, and how they map to the codebase. The components are presented according to the flow of data through the system.

### Perception

**Camera** (`camera.py`)  
Responsible for acquiring image frames from the Unitree camera and exposing them as OpenCV-compatible images. The camera module is limited strictly to data acquisition and does not perform any processing or decision-making.

**Vision Pipeline** (`YOLO + TargetLock`)  
Processes raw camera frames to detect relevant visual targets. This includes object detection using YOLO, spatial filtering (confidence, size, ROI), and temporal stabilization via the target-locking mechanism. The output is a stable target representation suitable for decision-making.

**UWB State Manager** (`uwb_state_manager.py`)  
Maintains the most recent UWB state received from the robot SDK, including distance, orientation, and controller button inputs. This component acts as a state holder and does not apply additional processing or filtering.

---

### Decision

**Behavior State / Decision Layer** (`main.py`)  
Central coordination logic that combines inputs from the vision pipeline and UWB state. It determines the robot’s current behavioral intent and updates the shared behavior state accordingly. This layer does not execute motion directly, but defines what the robot should do next.

---

### Execution

**Motion Controller** (`FollowController`)  
Consumes the shared behavior state and translates it into motion commands sent to the robot via the Unitree SDK. This component is responsible for all movement execution and ensures continuous, stable control.

**Audio and Gesture Feedback** (`WebRTCAudioHub`, `SportClient`)  
Provides non-critical feedback such as audio cues and gestures based on the current behavior state. These components do not influence motion control and are designed to operate independently from the main control logic.

